<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Modern Attacks — Mass Assignment Code Examples

Full code for the mass-assignment section of `modern-attacks.md`: PHP hydration/`array_merge`, Laravel fillable/guarded/validated, Symfony forms, TYPO3 trusted properties, and the TYPO3 `__identity` IDOR with its ownership check.

## PHP Array Merge / Hydration Dangers

```php
<?php
declare(strict_types=1);

// VULNERABLE: Direct property assignment from request data
final class User
{
    public string $name = '';
    public string $email = '';
    public string $role = 'user';        // Should not be user-settable
    public bool $isAdmin = false;         // Should not be user-settable
    public float $accountBalance = 0.0;   // Should not be user-settable
}

// Attacker sends: {"name":"Evil","email":"x@x.com","isAdmin":true,"role":"admin"}
function createUser(array $data): User
{
    $user = new User();
    foreach ($data as $key => $value) {
        if (property_exists($user, $key)) {
            $user->$key = $value;  // Mass assignment vulnerability
        }
    }
    return $user;
}

// VULNERABLE: array_merge overwrites defaults with attacker-controlled values
$defaults = ['role' => 'user', 'isAdmin' => false];
$userData = array_merge($defaults, $_POST);  // POST data overrides role/isAdmin

// SECURE: Explicit field allowlist
function createUserSafe(array $data): User
{
    $user = new User();
    $allowed = ['name', 'email'];  // Only these fields from user input

    foreach ($allowed as $field) {
        if (isset($data[$field])) {
            $user->$field = $data[$field];
        }
    }

    return $user;
}
```

## Laravel: Fillable and Guarded

```php
<?php
declare(strict_types=1);

use Illuminate\Database\Eloquent\Model;

// VULNERABLE: No mass assignment protection
class UserUnsafe extends Model
{
    protected $guarded = [];  // Everything is fillable - dangerous
}

// SECURE: Explicit fillable fields (allowlist approach, recommended)
class User extends Model
{
    protected $fillable = ['name', 'email', 'password'];
    // role, is_admin, etc. are NOT fillable and cannot be mass-assigned
}

// SECURE: Guarded fields (blocklist approach, less safe but valid)
class UserGuarded extends Model
{
    protected $guarded = ['id', 'is_admin', 'role'];
    // All other fields are fillable
}

// SECURE: Using validated data only
final class UserController
{
    public function store(Request $request): JsonResponse
    {
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:8',
        ]);

        // Only validated fields are passed - no mass assignment risk
        $user = User::create($validated);

        return response()->json($user, 201);
    }
}
```

## Symfony: Form Handling with Allowed Fields

```php
<?php
declare(strict_types=1);

use Symfony\Component\Form\AbstractType;
use Symfony\Component\Form\FormBuilderInterface;
use Symfony\Component\Form\Extension\Core\Type\TextType;
use Symfony\Component\Form\Extension\Core\Type\EmailType;

// SECURE: Symfony forms define exactly which fields are accepted
class UserType extends AbstractType
{
    public function buildForm(FormBuilderInterface $builder, array $options): void
    {
        $builder
            ->add('name', TextType::class)
            ->add('email', EmailType::class);
        // Fields not added here (role, isAdmin) cannot be submitted
    }
}

// SECURE: Handle form submission
final class UserController
{
    public function create(Request $request): Response
    {
        $user = new User();
        $form = $this->createForm(UserType::class, $user);
        $form->handleRequest($request);

        if ($form->isSubmitted() && $form->isValid()) {
            // Only name and email can be set via the form
            $this->entityManager->persist($user);
            $this->entityManager->flush();
        }

        return $this->render('user/create.html.twig', ['form' => $form]);
    }
}
```

## TYPO3: Trusted Properties

TYPO3 Extbase uses an HMAC-signed list of trusted properties to prevent mass assignment.

```php
<?php
declare(strict_types=1);

// TYPO3 Fluid template generates a hidden __trustedProperties field
// containing an HMAC-signed list of allowed form fields.
// The HMAC is verified server-side before property mapping.

// In Fluid template:
// <f:form action="create" object="{user}">
//   <f:form.textfield property="name" />
//   <f:form.textfield property="email" />
//   <!-- __trustedProperties hidden field is auto-generated with HMAC -->
// </f:form>

// VULNERABLE: Disabling trusted properties validation
// In controller, do NOT do this:
// $this->arguments['user']->getPropertyMappingConfiguration()
//     ->allowAllProperties()         // Disables protection
//     ->skipProperties()             // Skips validation
//     ->setTypeConverterOption(...)   // Can weaken type safety

// SECURE: Only allow specific properties when dynamic mapping is needed
use TYPO3\CMS\Extbase\Mvc\Controller\ActionController;
use TYPO3\CMS\Extbase\Property\TypeConverter\PersistentObjectConverter;

final class UserController extends ActionController
{
    public function initializeCreateAction(): void
    {
        $propertyMapping = $this->arguments['user']->getPropertyMappingConfiguration();

        // Only explicitly allow the fields you expect
        $propertyMapping->allowProperties('name', 'email');

        // Explicitly deny sensitive fields
        $propertyMapping->skipProperties('role', 'isAdmin', 'deleted');
    }

    public function createAction(User $user): void
    {
        // Only name and email can be set from form data
        $this->userRepository->add($user);
    }
}
```

## TYPO3: The HMAC Does Not Sign the `__identity` Value (IDOR)

`__trustedProperties` signs the *names* of the form fields, not their values.
A form bound to a persisted object renders a hidden
`tx_<plugin>[booking][__identity]` field holding its uid; the property mapper
loads whatever object that uid names and applies the allowed properties to it.
Changing the value in the browser passes the HMAC check untouched, so the
trusted properties decide *which* fields may change, never *whose* object
changes. Ownership must be checked in the action, against the logged-in user:

```php
<?php
declare(strict_types=1);

use Psr\Http\Message\ResponseInterface;
use TYPO3\CMS\Core\Context\Context;
use TYPO3\CMS\Extbase\Mvc\Controller\ActionController;

final class BookingController extends ActionController
{
    public function __construct(
        private readonly BookingRepository $bookingRepository,
        private readonly Context $context,
    ) {}

    // VULNERABLE: any logged-in user can submit their own edit form with the
    // uid of someone else's booking in booking[__identity].
    public function updateAction(Booking $booking): ResponseInterface
    {
        $this->bookingRepository->update($booking);
        return $this->redirect('list');
    }

    // SECURE: the check runs on the mapped object and its refusal is returned
    // (since TYPO3 v12 a redirect() that is not returned does not stop the action).
    public function updateSecureAction(Booking $booking): ResponseInterface
    {
        $userId = (int)$this->context->getPropertyFromAspect('frontend.user', 'id');
        if ($userId === 0 || $booking->getCustomerUid() !== $userId) {
            return $this->redirect('list');
        }
        $this->bookingRepository->update($booking);
        return $this->redirect('list');
    }
}
```

A check in the *edit* action, which renders the form only for the owner, does
not protect the *update* action: the attacker submits their own, validly
signed form with a different uid.

## Detection Patterns

```php
// Grep patterns for potential mass assignment vulnerabilities:
$massAssignmentPatterns = [
    'protected \$guarded = \[\]',          // Laravel: empty guarded (everything fillable)
    '->allowAllProperties()',               // TYPO3: disabling trusted properties
    'array_merge.*\$_POST',                 // Direct merge with POST data
    'array_merge.*\$_REQUEST',              // Direct merge with REQUEST data
    'foreach.*\$_POST.*property_exists',    // Loop assignment from POST
    'extract\(\$',                          // extract() creates variables from array
    '->fill\(\$request->all\(\)\)',         // Laravel: filling with all request data
    'fromArray\(\$_',                       // Custom hydration from superglobals
];

// TYPO3 IDOR via __identity (see above): list the actions that write a
// mapped object, then check each for an ownership check on that object.
$identityReviewPatterns = [
    'function (update|delete|save)\w*Action\(',
];
```
