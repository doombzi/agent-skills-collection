<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Docker and Docker Compose — full examples

Full Dockerfile and Docker Compose examples and detection patterns for the audit rules in `iac-security.md`. Examples are illustrative: pin image tags/digests even where a secure example shows `:latest`, and treat line regexes as leads — multiline YAML and absence checks need whole-file reading.

### Running as Root

By default, Docker containers run as `root` (UID 0). If an attacker escapes the application but remains inside the container, they have full root privileges, making further exploitation and container escape significantly easier.

```dockerfile
# VULNERABLE: No USER directive — container runs as root
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
EXPOSE 8000
CMD ["python", "app.py"]
```

```dockerfile
# VULNERABLE: Explicit USER root
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
USER root
EXPOSE 8000
CMD ["python", "app.py"]
```

```dockerfile
# SECURE: Create a non-root user and switch to it
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Create non-root user with specific UID/GID
RUN groupadd --gid 1001 appgroup && \
    useradd --uid 1001 --gid appgroup --shell /bin/false --create-home appuser

COPY --chown=appuser:appgroup . .
USER appuser
EXPOSE 8000
CMD ["python", "app.py"]
```

### Detection Patterns

A pure line-based regex cannot reliably detect "no USER directive anywhere in the file" because that is a whole-file property. Prefer whole-file checks:

```bash
# Dockerfiles missing USER directive — flag any Dockerfile that never declares USER.
# Run per file; exit status 1 (no match) means USER is missing.
for f in $(find . -name 'Dockerfile*' -type f); do
  grep -qE '^\s*USER\b' "$f" || echo "MISSING USER: $f"
done

# Explicit root user
grep -rnE '^\s*USER[[:space:]]+root\b' --include='Dockerfile*' .

# The effective user is the last USER in the final stage; its order against
# CMD/ENTRYPOINT does not matter, and a USER in a builder stage does not count.
# List stages and USER lines together, then read the final stage:
grep -nE '^\s*(FROM|USER)\b' Dockerfile
```

If you use a PCRE-capable scanner (`grep -P`, ripgrep, Semgrep), an equivalent whole-file negative-lookahead is:

```
(?ms)\A(?!.*^\s*USER\b).*^\s*FROM\b.*\z
```

### Secrets in Image Layers

`COPY`, `ADD`, and `RUN` create layers that persist in the image, and `ARG` values persist in its history. Secrets placed in layers can be extracted even if a later layer deletes them.

```dockerfile
# VULNERABLE: Copying .env file into the image
FROM node:20-alpine
WORKDIR /app
COPY . .
# .env with DB_PASSWORD, API_KEY, etc. is now baked into a layer
RUN npm install
CMD ["node", "server.js"]
```

```dockerfile
# VULNERABLE: Build argument containing a secret
FROM node:20-alpine
ARG DATABASE_PASSWORD
# ARG values are visible in `docker history`
ENV DB_PASS=${DATABASE_PASSWORD}
WORKDIR /app
COPY . .
RUN npm install
CMD ["node", "server.js"]
```

```dockerfile
# VULNERABLE: Secret in RUN command
FROM alpine:3.19
RUN curl -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.secret-token" \
    https://api.example.com/config > /app/config.json
```

```dockerfile
# SECURE: Use BuildKit secret mounts (secrets never persist in layers)
# syntax=docker/dockerfile:1
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .

# Mount secret at build time — it is available only during this RUN step
# and is never written to any image layer
RUN --mount=type=secret,id=db_password \
    DB_PASS=$(cat /run/secrets/db_password) && \
    node setup-db.js

CMD ["node", "server.js"]
# Build with: docker buildx build --secret id=db_password,src=./db_password.txt .
```

```dockerfile
# SECURE: Use .dockerignore to prevent secrets from entering the build context
# .dockerignore
.env
.env.*
*.pem
*.key
credentials.json
secrets/
```

### Detection Patterns

```
# .env file copied into image
COPY\s+.*\.env
ADD\s+.*\.env

# Secrets in ARG instructions
ARG\s+(PASSWORD|SECRET|TOKEN|API_KEY|PRIVATE_KEY|CREDENTIALS)

# Secrets in RUN commands
RUN\s.*curl\s.*(-H\s+["']Authorization:|--header\s.*Bearer)
RUN\s.*(PASSWORD|SECRET|TOKEN|API_KEY)=
```

### Unsigned and Unversioned Base Images

Using a bare image name without a tag or digest means Docker pulls `latest`, which is mutable. An attacker who compromises the registry can push a malicious `latest` tag, or a legitimate update may introduce breaking changes or new vulnerabilities.

```dockerfile
# VULNERABLE: No tag — implicitly pulls :latest, which is mutable
FROM ubuntu
FROM python
FROM node
```

```dockerfile
# BETTER: Pinned to a specific version tag
FROM ubuntu:24.04
FROM python:3.12-slim
FROM node:20-alpine
```

```dockerfile
# SECURE: Pinned to an immutable content-addressable digest
FROM python:3.12-slim@sha256:1a2b3c4d5e6f7890abcdef1234567890abcdef1234567890abcdef1234567890
```

### Detection Patterns

```
# Base image without tag or digest
^FROM\s+[a-z][a-z0-9._-]+(/[a-z][a-z0-9._-]+)?\s*$

# Base image using :latest explicitly
^FROM\s+\S+:latest
```

### ADD vs COPY Security Implications

`ADD` has two capabilities beyond `COPY`: it can fetch remote URLs and auto-extract compressed archives (tar, gzip, bzip2, xz). These features expand the attack surface.

- **Remote URL fetching**: `ADD` downloads files without checksum verification unless BuildKit's `ADD --checksum=sha256:…` is used, enabling man-in-the-middle attacks.
- **Auto-extraction**: Maliciously crafted tar archives can exploit path traversal (e.g., `../../etc/passwd`) or zip bombs.

```dockerfile
# VULNERABLE: ADD fetches a remote URL with no integrity verification
FROM alpine:3.19
ADD https://example.com/app.tar.gz /app/
RUN cd /app && tar -xzf app.tar.gz
```

```dockerfile
# SECURE: Use COPY for local files (no auto-extraction, no remote fetch)
FROM alpine:3.19
COPY app/ /app/
```

```dockerfile
# SECURE: If you need to download a remote file, use RUN with checksum verification (SHA-256)
FROM alpine:3.19
RUN wget -O /tmp/app.tar.gz https://example.com/app.tar.gz && \
    echo "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855  /tmp/app.tar.gz" | sha256sum -c - && \
    tar -xzf /tmp/app.tar.gz -C /app/ && \
    rm /tmp/app.tar.gz
```

### Detection Patterns

```
# ADD instruction (flag for review, prefer COPY)
^ADD\s

# ADD fetching remote URL
^ADD\s+https?://
```

### Multi-Stage Build Best Practices

Multi-stage builds allow you to use full build toolchains in earlier stages, then copy only the compiled artifacts into a minimal final image. This reduces the attack surface by excluding compilers, package managers, source code, and build-time secrets from the production image.

```dockerfile
# VULNERABLE: Single-stage build includes build tools, source, and dev dependencies
FROM node:20
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build
EXPOSE 3000
CMD ["node", "dist/server.js"]
# Final image contains: npm, node_modules (dev+prod), source code, build tools
```

```dockerfile
# SECURE: Multi-stage build — final image contains only production artifacts
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS production
WORKDIR /app
# Copy only production dependencies and compiled output
COPY --from=builder /app/package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --from=builder /app/dist ./dist

RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
EXPOSE 3000
CMD ["node", "dist/server.js"]
# Final image contains: node runtime, production node_modules, compiled dist/ only
```

---

## Docker Compose Security

### Privileged Containers

The `privileged: true` flag disables almost all container isolation. A privileged container has full access to the host's devices, can load kernel modules, and can trivially escape to the host.

```yaml
# VULNERABLE: privileged grants near-full host access
version: "3.9"
services:
  app:
    image: myapp:latest
    privileged: true
    ports:
      - "8080:8080"
```

```yaml
# SECURE: Drop all capabilities and add back only what is needed
version: "3.9"
services:
  app:
    image: myapp:latest
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE  # Only if binding to ports < 1024
    security_opt:
      - no-new-privileges:true
    read_only: true
    ports:
      - "8080:8080"
```

### Detection Patterns

```
# Privileged flag
privileged:\s*true

# Dangerous capabilities
cap_add:.*SYS_ADMIN
cap_add:.*SYS_PTRACE
cap_add:.*ALL
```

### Sensitive Host Mounts

Mounting the Docker socket or sensitive host directories into a container allows full host compromise from within the container.

```yaml
# VULNERABLE: Docker socket mount — container can control the Docker daemon
version: "3.9"
services:
  monitoring:
    image: monitoring-tool:latest
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock

  # VULNERABLE: Host root filesystem mounted
  backup:
    image: backup-tool:latest
    volumes:
      - /:/host-root

  # VULNERABLE: Host /etc mounted — container can modify host config
  config-editor:
    image: config-tool:latest
    volumes:
      - /etc:/host-etc
```

```yaml
# SECURE: Mount only the specific directories needed, read-only where possible
version: "3.9"
services:
  app:
    image: myapp:latest
    volumes:
      - app-data:/app/data              # Named volume (managed by Docker)
      - ./config/app.conf:/app/app.conf:ro  # Single config file, read-only
    read_only: true
    tmpfs:
      - /tmp
      - /var/run

volumes:
  app-data:
```

### Detection Patterns

```
# Docker socket mount
/var/run/docker\.sock

# Root filesystem mount
volumes:.*[:-]\s*/:/

# Sensitive directory mounts
volumes:.*[:-]\s*/etc[:/]
volumes:.*[:-]\s*/proc[:/]
volumes:.*[:-]\s*/sys[:/]
volumes:.*[:-]\s*/dev[:/]
```

### Unnecessary Port Exposure

`ports:` publishes a port on the host interface, making it reachable from the network. `expose:` only makes a port available to linked services within the Docker network.

```yaml
# VULNERABLE: Database port published to host — accessible from network
version: "3.9"
services:
  app:
    image: myapp:latest
    ports:
      - "8080:8080"  # Intended: public-facing app

  db:
    image: postgres:16
    ports:
      - "5432:5432"  # VULNERABLE: Database directly reachable from network

  redis:
    image: redis:7
    ports:
      - "6379:6379"  # VULNERABLE: Cache reachable from network (no auth by default)
```

```yaml
# SECURE: Only expose what must be publicly reachable
version: "3.9"
services:
  app:
    image: myapp:latest
    ports:
      - "127.0.0.1:8080:8080"  # Bind to localhost only if behind reverse proxy
    networks:
      - frontend
      - backend

  db:
    image: postgres:16
    expose:
      - "5432"  # Only reachable within Docker network
    networks:
      - backend

  redis:
    image: redis:7
    expose:
      - "6379"  # Only reachable within Docker network
    networks:
      - backend

networks:
  frontend:
  backend:
    internal: true  # No external access at all
```

### Detection Patterns

```
# Database ports published to host
ports:.*5432
ports:.*3306
ports:.*27017
ports:.*6379

# Port bound to all interfaces (0.0.0.0, or missing host binding)
ports:\s*-\s*"?\d+:\d+"?
# vs safe: ports: - "127.0.0.1:8080:8080"
```

### Missing Resource Limits

Without resource limits, a compromised or misbehaving container can consume all host CPU and memory, causing denial of service to other containers and the host itself.

```yaml
# VULNERABLE: No resource limits
version: "3.9"
services:
  app:
    image: myapp:latest
```

```yaml
# SECURE: Resource limits configured
version: "3.9"
services:
  app:
    image: myapp:latest
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
        reservations:
          cpus: "0.25"
          memory: 128M
    # For docker-compose v2 compatibility:
    mem_limit: 512m
    cpus: 1.0
```

### Environment Variable Secrets in Plaintext

Secrets defined directly in `docker-compose.yml` or `.env` files checked into version control are visible to anyone with repository access.

```yaml
# VULNERABLE: Plaintext secrets in compose file
version: "3.9"
services:
  app:
    image: myapp:latest
    environment:
      - DATABASE_PASSWORD=SuperSecret123!
      - API_KEY=sk-live-abc123def456
      - JWT_SECRET=my-jwt-signing-key
```

```yaml
# SECURE: Use Docker secrets (Swarm mode) or external secret management
version: "3.9"
services:
  app:
    image: myapp:latest
    environment:
      - DATABASE_HOST=db
      - DATABASE_NAME=myapp
    secrets:
      - db_password
      - api_key

secrets:
  db_password:
    external: true   # Managed outside of compose, e.g., via `docker secret create`
  api_key:
    external: true
```

### Detection Patterns

```
# Plaintext secrets in environment
environment:.*PASSWORD=
environment:.*SECRET=
environment:.*API_KEY=
environment:.*TOKEN=
environment:.*PRIVATE_KEY=

# Inline secret values
environment:\s*-\s*(PASSWORD|SECRET|API_KEY|TOKEN)\s*=\s*\S+
```
