# Kubernetes for service developers

An image packages a program and its runtime files. A **Pod** is the unit Kubernetes schedules and may contain one or more containers. A **Deployment** manages replicas and rollouts, and a **Service** gives clients a stable address for matching Pods. Ingress or Gateway resources can route external traffic through a controller. Study deployments and debugging first. [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [Services](https://kubernetes.io/docs/concepts/services-networking/service/)

## Make a service operable

| Mechanism | What it answers |
| --- | --- |
| Readiness probe | Can this Pod receive new traffic? |
| Liveness probe | Is the process stuck in a way that restarting could help? |
| Startup probe | Has a slow-starting container completed startup? |
| CPU and memory requests | What resources should the scheduler account for? |
| Resource limits | What bounds apply to container resource use? |
| ConfigMap and Secret | How does deployment-specific configuration reach the process? |
| Termination handling | Can in-flight work finish or release its claim before the grace period ends? |

Kubernetes Secrets require controls such as access restrictions and encryption at rest where applicable. Keep liveness checks focused on the process so that a brief dependency outage cannot trigger restarts across every replica. Use readiness based on whether the replica can serve its defined traffic. [Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/) · [Secret good practices](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)

## Debug a rollout

On a local cluster, add separate health and readiness endpoints to the Go lab and deploy two replicas behind a Service. Use `kubectl get pods`, `kubectl describe pod <pod>`, `kubectl logs <pod>`, and `kubectl rollout status deployment/<name>`. Point the readiness probe at an incorrect path and find the failing event. Restore the path and confirm both replicas receive traffic. Explain what happens to live clients when one Pod terminates. [Go services](../go/services.md) · [WebSockets](../websockets/README.md)
