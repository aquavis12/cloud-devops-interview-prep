# Week 3: Terraform, CI/CD, Docker and Kubernetes

Goal: explain how you automate and ship changes safely, and how you debug when automation or containers fail.

[Back to the main plan](../README.md) | [Previous: Week 2](../week-2-linux-network-aws-troubleshooting/README.md) | [Next: Week 4](../week-4-design-ha-dr-incident-mock/README.md)

## 1. Terraform

```mermaid
flowchart LR
    A["Write code<br/>(.tf files)"] --> B["terraform init<br/>providers, backend"] --> C["terraform plan<br/>preview changes"] --> D["Review"] --> E["terraform apply"] --> F["State updated<br/>(remote backend)"]
```

Questions and answer outlines:

| Question | Answer outline |
|---|---|
| What is Terraform state and why remote? | State maps your code to real resources. Keep it in a remote backend (for example S3 with versioning) so the team shares it, and use state locking so two people cannot apply at once. |
| State file is lost or corrupted. What now? | Restore a previous version from the versioned bucket. If lost, rebuild with `terraform import` for each resource. Prevent it with versioning, access control and backups. |
| What is drift and how do you handle it? | Real infrastructure changed outside Terraform. Detect it with `terraform plan`. Either update the code to match, or apply to bring reality back. Reduce it by limiting manual console changes. |
| Modules: why and how? | Reusable, versioned building blocks (inputs, outputs). Keep them small and documented. Pin module versions. |
| `count` vs `for_each` | `for_each` gives stable keys per item, so removing one item does not shift the others. `count` is index based and can recreate resources when the list changes. |
| Workspaces vs separate state per environment | Many teams prefer separate state (folders or repos) per environment for stronger isolation. Workspaces are lighter but easier to mix up. |
| How do you handle secrets? | Never in code or state in plain text if avoidable. Use a secrets manager, and mark outputs sensitive. State can still contain secrets, so protect and encrypt it. |

## 2. CI/CD pipeline

```mermaid
flowchart LR
    A["Commit"] --> B["Build"] --> C["Unit tests"] --> D["Security scan<br/>code and image"] --> E["Artifact or image<br/>stored and versioned"] --> F["Deploy to staging"] --> G["Smoke tests"] --> H{"Approval"} --> I["Deploy to production"] --> J["Monitor"]
    J -- "problem" --> K["Rollback"]
```

Questions:

- **A pipeline is failing. How do you debug?** Read the first error (not the last). Check what changed (code, dependencies, runner image, credentials, secrets). Re-run to check if it is flaky. Reproduce locally. Check recent changes to the pipeline file itself.
- **How do you deploy without downtime?** Rolling, blue/green or canary deployments, with health checks and a fast rollback path.
- **How do you secure the pipeline?** Short-lived credentials (for example OIDC to AWS instead of stored access keys), least privilege roles, secret scanning, signed or scanned images, approvals for production.
- **How do you roll back?** Redeploy the previous artifact version, or use the platform's rollback. Database changes need backward-compatible migrations.

## 3. Docker

- **Image vs container:** an image is the template, a container is a running instance.
- **Small, safe images:** multi-stage builds, minimal base image, no secrets in layers, run as a non-root user, scan images, pin versions.
- **Why is my container exiting?** `docker ps -a`, `docker logs`, check the command, environment variables and the exit code.

## 4. Kubernetes debugging

```mermaid
flowchart TD
    A["Pod not healthy"] --> B["kubectl get pods<br/>kubectl describe pod"]
    B --> C{"Status?"}
    C -- "Pending" --> D["Not enough CPU or memory, taints or<br/>node selectors, or unbound PVC.<br/>Check events and node capacity"]
    C -- "ImagePullBackOff" --> E["Wrong image name or tag,<br/>or missing registry permissions<br/>(imagePullSecrets, ECR access)"]
    C -- "CrashLoopBackOff" --> F["kubectl logs --previous<br/>Check config, secrets, probes,<br/>OOMKilled in describe output"]
    C -- "Running but not ready" --> G["Readiness probe failing,<br/>check the probe path, port and app logs"]
```

More questions:

| Question | Answer outline |
|---|---|
| Deployment vs StatefulSet | Deployment: stateless, interchangeable pods. StatefulSet: stable identity and storage per pod (databases). |
| Service types | ClusterIP (internal), NodePort, LoadBalancer. Ingress routes HTTP traffic to services. |
| How does a rolling update work? | New pods are created gradually while old ones are removed, guided by readiness probes. Roll back with `kubectl rollout undo`. |
| Requests vs limits | Requests: what the scheduler reserves. Limits: the maximum allowed. Exceeding the memory limit gets the container killed (OOMKilled). |
| How do you scale? | HPA scales pods on metrics. Cluster autoscaling (or Karpenter) adds nodes. |
| ConfigMap vs Secret | Both inject configuration. Secrets are for sensitive values (base64 encoded, not encrypted by default, so enable encryption at rest and restrict access). |

## Practice (out loud, 15 minutes each)

1. Explain your Terraform workflow and how a team works on it safely.
2. The state file is gone. What do you do?
3. Walk through your CI/CD pipeline from commit to production, and how you roll back.
4. A pod is in CrashLoopBackOff. Step by step.
5. Explain how you keep credentials out of your pipeline.

## Question bank (practise out loud)

**Terraform**
1. Two people ran `apply` at the same time. What happens and how do you prevent it?
2. `terraform plan` shows it will destroy and recreate a database. What do you do?
3. How do you structure code for dev, stage and prod?
4. How do you import existing resources into Terraform?
5. What is `lifecycle` (`prevent_destroy`, `create_before_destroy`, `ignore_changes`) and when do you use it?
6. How do you test and review Terraform changes in a team?

**CI/CD and containers**
7. Design a pipeline for a microservice from commit to production.
8. How do you do a zero-downtime database schema change?
9. How do you speed up a slow pipeline?
10. How do you manage secrets in CI/CD?
11. How do you reduce a Docker image from 1 GB to under 200 MB?
12. A pod keeps getting OOMKilled. What do you do?
13. How do you do a rolling update, a canary and a rollback in Kubernetes?
14. How do you secure a Kubernetes cluster? (RBAC, network policies, image scanning, secrets, least privilege)
15. What happens when a node goes down in Kubernetes?

## Week 3 checklist

- [ ] Terraform workflow and state questions practised
- [ ] Pipeline flow drawn from your own project
- [ ] Pod debugging flow memorised
- [ ] Docker best practices listed
