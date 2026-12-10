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

## Q&A: Interview questions with answers

**Terraform**

**1. Two people ran `apply` at the same time.**
Without locking, the state can be corrupted or changes overwritten. Use a remote backend with state locking so the second run waits or fails. Also run applies through a pipeline so only one runs at a time.

**2. Plan shows it will destroy and recreate a database.**
Stop. Read why (the plan marks the argument that forces replacement). Back up first (snapshot). Options: revert the change, use `lifecycle { prevent_destroy = true }`, use `moved` blocks if it is only a rename, or change in place if possible. Never apply blindly; review the plan with a teammate.

**3. How do you structure dev, stage and prod?**
Reusable modules for common patterns, and a separate root configuration and separate state for each environment (separate folders or repositories, separate AWS accounts). Variables or tfvars per environment, and a pipeline that promotes changes dev, then stage, then prod.

**4. How do you import existing resources?**
Write the resource block, then import it (`terraform import` or an `import` block in recent versions), run `plan` until there is no diff, and commit. Do it resource by resource and keep the state backed up.

**5. What is `lifecycle` and when do you use it?**
`prevent_destroy` blocks accidental deletion of critical resources. `create_before_destroy` builds the replacement first (zero-downtime replacement). `ignore_changes` ignores attributes changed outside Terraform (for example autoscaling desired count). Use them sparingly and document why.

**6. How do you test and review Terraform changes in a team?**
Pull request with `fmt`, `validate`, linting and security scanning (for example tflint, checkov), a `plan` posted to the PR, approval, then `apply` from the pipeline on merge. Use a test or sandbox account for module testing.

**CI/CD and containers**

**7. Design a pipeline for a microservice from commit to production.**
Commit, build, unit tests, static and dependency scan, build and scan the image, push to a registry with an immutable tag, deploy to staging, integration and smoke tests, approval (or automated gates), progressive deploy to production (rolling or canary), monitor, auto-rollback on failed health checks.

**8. Zero-downtime database schema change?**
Use the expand and contract pattern: add new columns or tables in a backward-compatible way, deploy code that works with both old and new, migrate data, then remove the old structure in a later release. Avoid long locks, and test migrations on production-like data.

**9. How do you speed up a slow pipeline?**
Cache dependencies and Docker layers, run independent jobs in parallel, run only affected tests, use faster or bigger runners, slim the images, and split slow tests into a nightly run.

**10. Secrets in CI/CD?**
Use the CI platform's secret store or a secrets manager, never commit secrets, prefer short-lived credentials (OIDC federation to AWS instead of stored keys), mask secrets in logs, scan commits for secrets, and rotate regularly.

**11. Shrink a Docker image from 1 GB to under 200 MB?**
Use a minimal or distroless base image, multi-stage builds (build tools stay out of the final image), combine and clean up layers, add a `.dockerignore`, and install only runtime dependencies.

**12. A pod keeps getting OOMKilled.**
`kubectl describe pod` shows `OOMKilled`. Compare the memory limit to actual use (metrics). Fix a leak in the app or raise the memory request and limit. Check for JVM or runtime memory settings that ignore container limits.

**13. Rolling update, canary and rollback in Kubernetes?**
Rolling update is the Deployment default (`maxSurge`, `maxUnavailable`, readiness probes). Canary sends a small share of traffic to the new version (two Deployments with a service mesh or ingress weights, or tools like Argo Rollouts). Roll back with `kubectl rollout undo`.

**14. How do you secure a Kubernetes cluster?**
RBAC with least privilege, network policies, private API endpoint where possible, image scanning and trusted registries, no root containers (pod security standards), secrets encrypted and ideally from an external manager, regular upgrades, audit logs and runtime monitoring.

**15. What happens when a node goes down?**
The control plane marks the node NotReady after a timeout, pods on it are evicted and rescheduled onto other nodes (stateless pods quickly; pods with volumes depend on the volume attaching in the new zone). Use multiple replicas spread across nodes and AZs, and PodDisruptionBudgets.

## Commands cheat sheet

### Git (asked in almost every interview)
```bash
git status; git log --oneline --graph -20
git checkout -b feature/x
git add -p; git commit -m "message"
git fetch --all; git pull --rebase
git merge feature/x; git rebase main
git stash; git stash pop
git cherry-pick COMMIT
git revert COMMIT                       # safe undo (new commit)
git reset --hard COMMIT                 # destructive: only on local work
git reflog                              # recover lost commits
git diff main...feature/x
git blame file; git bisect start        # find the commit that broke something
```
Key answers: **merge vs rebase** (merge keeps history, rebase makes it linear; never rebase shared branches), **revert vs reset** (revert is safe for shared history), how you resolve conflicts, and your branching strategy.

### Terraform
```bash
terraform fmt -recursive
terraform init -upgrade
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform destroy -target=aws_instance.web      # use carefully
terraform state list
terraform state show aws_instance.web
terraform state mv old.address new.address
terraform state rm aws_instance.web             # forget, not delete
terraform import aws_instance.web i-0123456789abcdef0
terraform output; terraform graph
terraform force-unlock LOCK_ID                  # only if you are sure no run is active
terraform workspace list|new|select
```

### Docker
```bash
docker build -t app:1.0 .
docker run -d -p 8080:80 --name web app:1.0
docker ps -a; docker logs -f web; docker exec -it web sh
docker inspect web; docker stats
docker images; docker rmi IMAGE
docker system df; docker system prune          # clean up (check first)
docker compose up -d; docker compose logs -f; docker compose down
docker login; docker tag app:1.0 REGISTRY/app:1.0; docker push REGISTRY/app:1.0
```

### Kubernetes (kubectl)
```bash
kubectl config get-contexts; kubectl config use-context NAME
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get pods -n NS --field-selector=status.phase!=Running
kubectl describe pod POD -n NS
kubectl logs POD -n NS --previous
kubectl logs -f POD -c CONTAINER -n NS
kubectl exec -it POD -n NS -- sh
kubectl get events -n NS --sort-by=.lastTimestamp
kubectl top nodes; kubectl top pods -n NS
kubectl apply -f file.yaml; kubectl delete -f file.yaml
kubectl rollout status|history|undo deployment/NAME -n NS
kubectl scale deployment/NAME --replicas=5 -n NS
kubectl set image deployment/NAME app=IMAGE:TAG -n NS
kubectl port-forward svc/NAME 8080:80 -n NS
kubectl get svc,ingress,pvc -n NS
kubectl cordon NODE; kubectl drain NODE --ignore-daemonsets   # maintenance
kubectl auth can-i create pods --as USER -n NS
```

### Helm
```bash
helm repo add NAME URL; helm repo update
helm install RELEASE chart -f values.yaml -n NS
helm upgrade --install RELEASE chart -f values.yaml -n NS
helm list -A; helm history RELEASE -n NS
helm rollback RELEASE REVISION -n NS
helm template RELEASE chart -f values.yaml      # render locally to debug
```

## More important topics (short answers)

**GitOps: what is it?**
Git is the source of truth for the desired state. A controller (for example Argo CD or Flux) continuously compares the cluster with Git and syncs it. Benefits: audit trail, easy rollback (revert a commit), consistent environments.

**Blue/green vs canary vs rolling?**
Rolling: replace instances gradually. Blue/green: run a full new environment, then switch traffic (instant rollback, double capacity during the switch). Canary: send a small percentage of traffic to the new version and increase if metrics are healthy.

**Ansible vs Terraform?**
Terraform provisions infrastructure (declarative, state-based). Ansible configures servers and runs tasks (agentless, via SSH). They are often used together.

**What is idempotency?**
Running the same operation many times gives the same result. Terraform and Ansible aim for this, and your scripts should too.

**Kubernetes components?**
Control plane: API server, etcd (state), scheduler, controller manager. Nodes: kubelet, kube-proxy, container runtime. Know what happens when you run `kubectl apply`: API server stores it, controllers create pods, scheduler picks a node, kubelet starts the container.

**Liveness vs readiness vs startup probes?**
Liveness restarts a stuck container. Readiness removes the pod from service endpoints until it is ready. Startup gives slow-starting apps time before the other probes begin.

**Helm vs Kustomize?**
Helm uses templates and packaged charts with values. Kustomize overlays plain YAML without templating. Helm for reusable packaged apps, Kustomize for simple environment differences.

## Week 3 checklist

- [ ] Terraform workflow and state questions practised
- [ ] Pipeline flow drawn from your own project
- [ ] Pod debugging flow memorised
- [ ] Docker best practices listed
