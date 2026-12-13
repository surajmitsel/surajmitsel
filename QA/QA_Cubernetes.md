## Question: How do you reduce Docker image size?

- Use a **minimal base image**, such as Alpine or Distroless.
- Use **multi-stage builds**.
- Remove package caches and temporary files.
- Add a proper `.dockerignore` file.
- Install only required dependencies.
- Combine related `RUN` commands.
- Avoid unnecessary tools and documentation.
- Use specific image tags instead of large general-purpose images.
- Keep application files and dependencies minimal.
- Regularly scan and clean unused layers.

## Question: Explain pods, nodes, deployments, and services

- **Pod:** The smallest Kubernetes deployment unit. It runs one or more closely related containers.
- **Node:** A physical or virtual machine that runs pods.
- **Deployment:** Maintains the desired number of pod replicas and manages updates and rollbacks.
- **Service:** Provides a stable network address to access a group of pods.

```text
Deployment → Pods → Containers
Node       → Runs Pods
Service    → Routes traffic to Pods
```

## Question: What is the difference between a Deployment, StatefulSet, and DaemonSet?

- **Deployment:** Runs stateless applications and manages replicated pods. Pods are interchangeable.
- **StatefulSet:** Runs stateful applications. Pods have stable names, identities, and persistent storage.
- **DaemonSet:** Runs one pod on every node, or on selected nodes.

| Resource | Common use |
|---|---|
| Deployment | Web servers, APIs |
| StatefulSet | Databases, Kafka |
| DaemonSet | Monitoring or logging agents |

## Question: What are Kubernetes ConfigMaps and Secrets?

- **ConfigMap:** Stores non-sensitive configuration data, such as application settings, URLs, or feature flags.
- **Secret:** Stores sensitive data, such as passwords, API keys, and TLS certificates.

Both can be provided to pods as **environment variables** or **mounted files**.

```text
ConfigMap → Non-sensitive configuration
Secret    → Sensitive configuration
```