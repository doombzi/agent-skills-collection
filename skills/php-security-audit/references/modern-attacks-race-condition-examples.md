<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Modern Attacks — Race Condition Code Examples

Full code for the race-condition section of `modern-attacks.md`: wallet TOCTOU with atomic update, inventory pessimistic (`SELECT … FOR UPDATE`) and optimistic (version column) locking, Doctrine locking, filesystem races, `FileMutex`, and Redis distributed lock.

## TOCTOU (Time of Check to Time of Use)

```php
<?php
declare(strict_types=1);

// VULNERABLE: Time gap between checking balance and deducting
final class WalletServiceUnsafe
{
    public function withdraw(int $userId, float $amount): void
    {
        $balance = $this->getBalance($userId);  // CHECK

        // Another request might withdraw between check and update
        if ($balance < $amount) {
            throw new InsufficientFundsException();
        }

        // TIME GAP: balance could have changed
        $this->updateBalance($userId, $balance - $amount);  // USE
    }
}

// SECURE: Atomic operation with database-level check
final class WalletServiceSafe
{
    public function withdraw(int $userId, float $amount, \PDO $pdo): void
    {
        $pdo->beginTransaction();

        try {
            // Atomic update with condition - single SQL statement
            $stmt = $pdo->prepare(
                'UPDATE wallets SET balance = balance - :amount
                 WHERE user_id = :userId AND balance >= :amount'
            );
            $stmt->execute(['amount' => $amount, 'userId' => $userId]);

            if ($stmt->rowCount() === 0) {
                throw new InsufficientFundsException();
            }

            $pdo->commit();
        } catch (\Throwable $e) {
            $pdo->rollBack();
            throw $e;
        }
    }
}
```

## Database Race Conditions with SELECT FOR UPDATE

```php
<?php
declare(strict_types=1);

// VULNERABLE: Read-then-write without locking
final class InventoryServiceUnsafe
{
    public function reserveItem(int $productId, int $quantity, \PDO $pdo): void
    {
        $stmt = $pdo->prepare('SELECT stock FROM products WHERE id = ?');
        $stmt->execute([$productId]);
        $stock = (int) $stmt->fetchColumn();

        // Concurrent request could read same stock value
        if ($stock < $quantity) {
            throw new OutOfStockException();
        }

        $pdo->prepare('UPDATE products SET stock = stock - ? WHERE id = ?')
            ->execute([$quantity, $productId]);
    }
}

// SECURE: Pessimistic locking with SELECT FOR UPDATE
final class InventoryServiceSafe
{
    public function reserveItem(int $productId, int $quantity, \PDO $pdo): void
    {
        $pdo->beginTransaction();

        try {
            // FOR UPDATE acquires a row-level exclusive lock
            $stmt = $pdo->prepare(
                'SELECT stock FROM products WHERE id = ? FOR UPDATE'
            );
            $stmt->execute([$productId]);
            $stock = (int) $stmt->fetchColumn();

            if ($stock < $quantity) {
                $pdo->rollBack();
                throw new OutOfStockException();
            }

            $pdo->prepare('UPDATE products SET stock = stock - ? WHERE id = ?')
                ->execute([$quantity, $productId]);

            $pdo->commit();
        } catch (\Throwable $e) {
            if ($pdo->inTransaction()) {
                $pdo->rollBack();
            }
            throw $e;
        }
    }
}

// SECURE: Optimistic locking with version column
final class InventoryServiceOptimistic
{
    public function reserveItem(int $productId, int $quantity, \PDO $pdo): void
    {
        $maxRetries = 3;

        for ($attempt = 0; $attempt < $maxRetries; $attempt++) {
            $stmt = $pdo->prepare(
                'SELECT stock, version FROM products WHERE id = ?'
            );
            $stmt->execute([$productId]);
            $row = $stmt->fetch(\PDO::FETCH_ASSOC);

            if ((int) $row['stock'] < $quantity) {
                throw new OutOfStockException();
            }

            // Update only if version has not changed (no concurrent modification)
            $update = $pdo->prepare(
                'UPDATE products SET stock = stock - ?, version = version + 1
                 WHERE id = ? AND version = ?'
            );
            $update->execute([$quantity, $productId, $row['version']]);

            if ($update->rowCount() > 0) {
                return;  // Success
            }

            // Version mismatch - retry with fresh data
            usleep(random_int(1000, 10000));
        }

        throw new ConcurrencyException('Too many concurrent modifications');
    }
}
```

## Doctrine ORM Locking

```php
<?php
declare(strict_types=1);

use Doctrine\DBAL\LockMode;
use Doctrine\ORM\Mapping as ORM;

// Pessimistic locking with Doctrine
#[ORM\Entity]
class Product
{
    #[ORM\Id, ORM\GeneratedValue, ORM\Column]
    private int $id;

    #[ORM\Column]
    private int $stock;

    #[ORM\Version, ORM\Column]
    private int $version;  // For optimistic locking
}

final class ProductService
{
    public function reserveStock(int $productId, int $quantity): void
    {
        $this->entityManager->beginTransaction();

        try {
            // PESSIMISTIC_WRITE = SELECT ... FOR UPDATE
            $product = $this->entityManager->find(
                Product::class,
                $productId,
                LockMode::PESSIMISTIC_WRITE
            );

            if ($product->getStock() < $quantity) {
                throw new OutOfStockException();
            }

            $product->decreaseStock($quantity);
            $this->entityManager->flush();
            $this->entityManager->commit();
        } catch (\Throwable $e) {
            $this->entityManager->rollBack();
            throw $e;
        }
    }
}
```

## File System Race Conditions

```php
<?php
declare(strict_types=1);

// VULNERABLE: TOCTOU in file operations
function writeIfNotExists(string $path, string $content): void
{
    if (!file_exists($path)) {   // CHECK
        // Another process could create the file here
        file_put_contents($path, $content);  // USE - may overwrite
    }
}

// SECURE: Atomic file creation with exclusive lock
function writeIfNotExistsSafe(string $path, string $content): bool
{
    // O_EXCL flag: fail if file already exists (atomic check-and-create)
    $fp = @fopen($path, 'x');
    if ($fp === false) {
        return false;  // File already exists
    }

    fwrite($fp, $content);
    fclose($fp);
    return true;
}

// SECURE: File locking for concurrent access
function updateFileWithLock(string $path, callable $transform): void
{
    $fp = fopen($path, 'c+');
    if ($fp === false) {
        throw new \RuntimeException('Cannot open file: ' . $path);
    }

    try {
        // LOCK_EX: Exclusive lock - blocks other writers and readers
        if (!flock($fp, LOCK_EX)) {
            throw new \RuntimeException('Cannot acquire lock');
        }

        $content = stream_get_contents($fp);
        $newContent = $transform($content);

        ftruncate($fp, 0);
        rewind($fp);
        fwrite($fp, $newContent);
        fflush($fp);

        // Lock released on close, but explicit unlock is clearer
        flock($fp, LOCK_UN);
    } finally {
        fclose($fp);
    }
}
```

## PHP Mutex / Flock Patterns

```php
<?php
declare(strict_types=1);

/**
 * File-based mutex for PHP processes.
 * Suitable for single-server deployments.
 */
final class FileMutex
{
    /** @var resource|false */
    private $lockHandle = false;

    public function __construct(
        private readonly string $lockDir = '/tmp',
    ) {}

    /**
     * Acquire a named lock.
     *
     * @param string $name Lock identifier
     * @param int $timeoutSeconds Maximum time to wait for lock
     * @return bool True if lock was acquired
     */
    public function acquire(string $name, int $timeoutSeconds = 10): bool
    {
        $lockFile = $this->lockDir . '/mutex_' . md5($name) . '.lock';
        $this->lockHandle = fopen($lockFile, 'c');

        if ($this->lockHandle === false) {
            return false;
        }

        $deadline = time() + $timeoutSeconds;

        while (time() < $deadline) {
            if (flock($this->lockHandle, LOCK_EX | LOCK_NB)) {
                return true;
            }
            usleep(50000);  // 50ms between attempts
        }

        fclose($this->lockHandle);
        $this->lockHandle = false;
        return false;
    }

    public function release(): void
    {
        if ($this->lockHandle !== false) {
            flock($this->lockHandle, LOCK_UN);
            fclose($this->lockHandle);
            $this->lockHandle = false;
        }
    }
}

// Usage:
// $mutex = new FileMutex();
// if ($mutex->acquire('payment_' . $orderId)) {
//     try {
//         processPayment($orderId);
//     } finally {
//         $mutex->release();
//     }
// }
```

## Redis-Based Distributed Locking

```php
<?php
declare(strict_types=1);

/**
 * Redis-based distributed lock (Redlock simplified).
 * Suitable for multi-server deployments.
 */
final class RedisLock
{
    public function __construct(
        private readonly \Redis $redis,
    ) {}

    /**
     * Acquire a distributed lock.
     *
     * @param string $resource Lock key
     * @param int $ttlMs Lock time-to-live in milliseconds
     * @return string|null Lock token on success, null on failure
     */
    public function acquire(string $resource, int $ttlMs = 5000): ?string
    {
        $token = bin2hex(random_bytes(16));
        $key = 'lock:' . $resource;

        // SET NX (only if not exists) with TTL - atomic operation
        $acquired = $this->redis->set($key, $token, ['NX', 'PX' => $ttlMs]);

        return $acquired ? $token : null;
    }

    /**
     * Release a lock. Only the holder (matching token) can release it.
     * Uses Lua script for atomic compare-and-delete.
     */
    public function release(string $resource, string $token): bool
    {
        $key = 'lock:' . $resource;

        // Atomic: only delete if the value matches our token
        $script = <<<'LUA'
            if redis.call("get", KEYS[1]) == ARGV[1] then
                return redis.call("del", KEYS[1])
            else
                return 0
            end
        LUA;

        return (bool) $this->redis->eval($script, [$key, $token], 1);
    }
}
```

## Detection Patterns

```php
// Grep patterns for potential race condition vulnerabilities:
$raceConditionPatterns = [
    'if.*file_exists.*file_put_contents',  // TOCTOU in file operations
    'SELECT.*FROM.*(?!FOR UPDATE)',         // SELECT without locking in write flow
    'getBalance.*updateBalance',            // Read-then-write pattern
    'findBy.*->set.*->flush',              // Doctrine read-modify-write
    'unlink\(\$.*\)',                       // File deletion race
    'rename\(\$.*,.*\$',                   // File rename race
    'mkdir\(\$.*\)',                        // Directory creation race
];
```
