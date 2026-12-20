<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Kubernetes — full examples

Full Kubernetes examples and detection patterns for the audit rules in `iac-security.md`. Examples are illustrative: pin image tags/digests even where a secure example shows `:latest`, and treat line regexes as leads — multiline YAML and absence checks (NetworkPolicy, `runAsNonRoot`) need whole-manifest reading.

### Overly Permissive RBAC

Kubernetes Role-Based Access Control (RBAC) restricts what users and service accounts can do. Overly broad roles, especially `cluster-admin` bindings and wildcard permissions, allow any compromised workload to take over the entire cluster.

```yaml
# VULNERABLE: Binding a service account to cluster-admin
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: app-admin-binding
subjects:
  - kind: ServiceAccount
    name: app-sa
    namespace: default
roleRef:
  kind: ClusterRole
  name: cluster-admin    # Full unrestricted cluster access
  apiGroup: rbac.authorization.k8s.io
```

```yaml
# VULNERABLE: Wildcard verbs and resources
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: overly-permissive
rules:
  - apiGroups: ["*"]
    resources: ["*"]
    verbs: ["*"]         # Can do anything to any resource in any API group
```

```yaml
# SECURE: Least-privilege Role scoped to a specific namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: app-role
  namespace: myapp
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list"]
    resourceNames: ["app-config"]   # Restrict to specific named resources
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: app-rolebinding
  namespace: myapp
subjects:
  - kind: ServiceAccount
    name: app-sa
    namespace: myapp
roleRef:
  kind: Role
  name: app-role
  apiGroup: rbac.authorization.k8s.io
```

### Detection Patterns

```
# ClusterRoleBinding to cluster-admin
kind:\s*ClusterRoleBinding[\s\S]*?name:\s*cluster-admin

# Wildcard permissions
verbs:\s*\[?"?\*"?\]?
resources:\s*\[?"?\*"?\]?
apiGroups:\s*\[?"?\*"?\]?
```

### Missing NetworkPolicy

By default, all pods in a Kubernetes cluster can communicate with all other pods across all namespaces. Without NetworkPolicy, a compromised pod can probe, attack, and pivot to any other workload in the cluster.

```yaml
# VULNERABLE (by omission): No NetworkPolicy exists
# All pods can reach all other pods on all ports across all namespaces
# — there is no manifest to show; the absence IS the vulnerability
```

```yaml
# SECURE: Default-deny ingress policy — pods must be explicitly allowed
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: myapp
spec:
  podSelector: {}   # Applies to all pods in the namespace
  policyTypes:
    - Ingress
    # No ingress rules = deny all inbound traffic
---
# SECURE: Allow only specific traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: myapp
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8080
---
# SECURE: Default-deny egress — prevent data exfiltration
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-egress
  namespace: myapp
spec:
  podSelector: {}
  policyTypes:
    - Egress
    # No egress rules = deny all outbound traffic
```

### Pod Security

Pods should run as non-root, with a read-only root filesystem, and with explicit security contexts. Missing security contexts leave containers with default (often overly permissive) settings.

```yaml
# VULNERABLE: Running as root with no security context
apiVersion: v1
kind: Pod
metadata:
  name: insecure-pod
spec:
  containers:
    - name: app
      image: myapp:latest
# No securityContext at all — container runs as root by default
```

```yaml
# VULNERABLE: Explicitly running as root with dangerous settings
apiVersion: v1
kind: Pod
metadata:
  name: dangerous-pod
spec:
  containers:
    - name: app
      image: myapp:latest
      securityContext:
        runAsUser: 0                    # Root
        privileged: true                # Full host access
        allowPrivilegeEscalation: true  # Can gain additional privileges
```

```yaml
# SECURE: Hardened pod security context
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:
    runAsNonRoot: true          # Fail if image tries to run as UID 0
    runAsUser: 1001
    runAsGroup: 1001
    fsGroup: 1001
    seccompProfile:
      type: RuntimeDefault      # Apply default seccomp filtering
  containers:
    - name: app
      image: myapp:latest
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true   # Prevent writes to container filesystem
        capabilities:
          drop:
            - ALL                       # Drop all Linux capabilities
      volumeMounts:
        - name: tmp
          mountPath: /tmp
        - name: cache
          mountPath: /app/cache
  volumes:
    - name: tmp
      emptyDir: {}
    - name: cache
      emptyDir: {}
```

### Detection Patterns

```
# Running as root
runAsUser:\s*0

# Missing runAsNonRoot
# (Absence of runAsNonRoot in a pod spec is the vulnerability)

# Privileged container
privileged:\s*true

# Privilege escalation allowed
allowPrivilegeEscalation:\s*true
```

### Host Namespace Sharing

`hostNetwork`, `hostPID`, and `hostIPC` break container isolation by sharing the host's network stack, process tree, or inter-process communication namespace with the container.

```yaml
# VULNERABLE: Host namespace sharing
apiVersion: v1
kind: Pod
metadata:
  name: host-namespace-pod
spec:
  hostNetwork: true   # Pod shares the host's network — can bind to host ports,
                       # see all host network traffic, access localhost services
  hostPID: true        # Pod can see all host processes — enables ptrace attacks,
                       # signals to host processes, /proc filesystem access
  hostIPC: true        # Pod shares host IPC namespace — can access host shared memory
  containers:
    - name: app
      image: myapp:latest
```

```yaml
# SECURE: No host namespace sharing (these are the defaults, shown for clarity)
apiVersion: v1
kind: Pod
metadata:
  name: isolated-pod
spec:
  hostNetwork: false
  hostPID: false
  hostIPC: false
  containers:
    - name: app
      image: myapp:latest
      securityContext:
        runAsNonRoot: true
        readOnlyRootFilesystem: true
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
```

### Detection Patterns

```
# Host namespace sharing
hostNetwork:\s*true
hostPID:\s*true
hostIPC:\s*true
```

### Missing Resource Requests and Limits

Without resource requests and limits, a single pod can consume all available node resources, starving other workloads (noisy neighbor problem) or enabling denial-of-service attacks.

```yaml
# VULNERABLE: No resource constraints
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: app
          image: myapp:latest
          # No resources block — unbounded CPU and memory usage
```

```yaml
# SECURE: Resource requests and limits defined
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: app
          image: myapp:latest
          resources:
            requests:
              cpu: "100m"       # Guaranteed minimum
              memory: "128Mi"
            limits:
              cpu: "500m"       # Hard ceiling
              memory: "256Mi"   # OOMKilled if exceeded
```

### Secrets in Plaintext

Kubernetes Secrets are base64-encoded, not encrypted. Anyone with access to the etcd datastore or the API server can read them. Use external secret management or sealed-secrets for production.

```yaml
# VULNERABLE: Secret with base64-encoded values (trivially decodable)
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
data:
  db-password: c3VwZXJTZWNyZXQxMjM=    # echo -n 'superSecret123' | base64
  api-key: c2stbGl2ZS1hYmMxMjM=         # echo -n 'sk-live-abc123' | base64
```

```yaml
# VULNERABLE: Secret values hardcoded in pod spec
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  containers:
    - name: app
      image: myapp:latest
      env:
        - name: DB_PASSWORD
          value: "superSecret123"   # Plaintext in the manifest
```

```yaml
# SECURE: Use external-secrets-operator to sync from a vault
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: app-secrets
  namespace: myapp
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: app-secrets
  data:
    - secretKey: db-password
      remoteRef:
        key: myapp/production/db-password
    - secretKey: api-key
      remoteRef:
        key: myapp/production/api-key
```

```yaml
# SECURE: Use sealed-secrets (encrypted, safe to store in Git)
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: app-secrets
  namespace: myapp
spec:
  encryptedData:
    db-password: AgBy8hCi...encrypted...==
    api-key: AgCtr4Qp...encrypted...==
```

### Detection Patterns

```
# Hardcoded secret values in pod specs
env:[\s\S]*?name:\s*(PASSWORD|SECRET|API_KEY|TOKEN)[\s\S]*?value:\s*"[^"]+

# Base64-encoded secrets in Secret manifests (all k8s Secrets use this, flag for review)
kind:\s*Secret[\s\S]*?data:[\s\S]*?:\s*[A-Za-z0-9+/]+=*

# Secrets not using external-secrets or sealed-secrets
kind:\s*Secret[\s\S]*?type:\s*Opaque
```
