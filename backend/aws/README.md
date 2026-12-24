# AWS for a backend service

Read a deployment diagram by identifying how traffic enters, what runs the code, where data lives, and what identity lets each part talk to the next. “Served directly from AWS” in the meeting notes leaves open several architectures.

| Layer | AWS examples | Question to answer |
| --- | --- | --- |
| Ingress | API Gateway, Application Load Balancer | Where are requests routed and timeouts set? |
| Compute | Lambda functions, ECS container tasks, EKS workloads | Who owns scaling, process lifetime, and connection state? |
| Networking | VPC, subnet routes, security groups, VPN | Which systems can reach the integration and through what path? |
| Identity | IAM roles and policies | Which service identity can perform each operation and on which resource? |
| Data and events | RDS for relational data, S3 for objects, SQS for queued jobs | What is the source of truth and how is failed delivery retried? |
| Operations | CloudWatch metrics and logs, service health dashboards | How would you find a slow downstream call without logging private inputs? |

[API Gateway documentation](https://docs.aws.amazon.com/apigateway/) · [AWS Lambda developer guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html) · [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) · [Amazon VPC guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)

## Try two deployment sketches

1. **Event-driven Python.** A managed gateway receives a request, invokes a Python handler, and returns a response. A worker can react to a queued notification intent. Label where invocation timeouts, retries, and failure destinations are configured.
2. **Long-running Go.** An ingress layer routes to Go service replicas. An external database stores visits. A replica can terminate during deployment, so use readiness checks, bounded graceful shutdown, and a reconnect path for persistent clients.

For the fictional healthcare integration, mark a narrowly scoped network path and IAM permissions. Network reachability and application authorization are separate controls. Trace a timeout and show where the workflow enters staff review. Complete these sketches locally without provisioning cloud resources. [Kubernetes](../kubernetes/README.md) · [Healthcare privacy](../../workplace/healthcare-privacy/README.md)
