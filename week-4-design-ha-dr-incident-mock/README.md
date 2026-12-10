# Week 4: Design, High Availability, DR, Incidents and Mock Interviews

Goal: design a system out loud in a clear order, handle failure and incident questions calmly, and finish with mock interviews.

[Back to the main plan](../README.md) | [Previous: Week 3](../week-3-terraform-cicd-containers/README.md)

## 1. How to answer a design question

```mermaid
flowchart TD
    A["Clarify requirements<br/>users, traffic, availability, budget"] --> B["High-level design<br/>draw the main components"]
    B --> C["Deep dive<br/>data, scaling, networking"]
    C --> D["Failure modes<br/>what breaks and what happens?"]
    D --> E["Security and cost"]
    E --> F["Summarise trade-offs<br/>and what you would improve"]
```

## 2. Example: highly available web application on AWS

```mermaid
flowchart TD
    U["Users"] --> R53["Route 53 (DNS)"]
    R53 --> CF["CloudFront (CDN, caching)"]
    CF --> ALB["Application Load Balancer<br/>across 2 AZs"]
    ALB --> A1["App servers in AZ 1<br/>Auto Scaling Group"]
    ALB --> A2["App servers in AZ 2<br/>Auto Scaling Group"]
    A1 --> DB["RDS Multi-AZ<br/>(primary + standby)"]
    A2 --> DB
    A1 --> S3["S3 for static files and uploads"]
    A2 --> S3
    A1 -. "metrics and logs" .-> CW["CloudWatch alarms and dashboards"]
    A2 -. "metrics and logs" .-> CW
```

What to say: servers in at least two Availability Zones behind a load balancer, Auto Scaling to handle traffic and replace unhealthy servers, a Multi-AZ database for failover, static content on S3 and cached by CloudFront, private subnets for app and database, security groups with least privilege, backups, and monitoring with alerts.

## 3. Disaster recovery

```mermaid
flowchart LR
    A["Backup and restore<br/>cheapest, slowest"] --> B["Pilot light<br/>core running, scale on failover"] --> C["Warm standby<br/>smaller copy always running"] --> D["Multi-site active-active<br/>most expensive, fastest"]
```

- **RPO:** how much data you can afford to lose (time between backups or replication lag).
- **RTO:** how long you can afford to be down.
- Pick the strategy from the business RPO and RTO and the budget. **Test restores regularly**: an untested backup is not a backup.

## 4. Incident response

```mermaid
flowchart LR
    A["Detect<br/>alert or report"] --> B["Triage<br/>severity and impact"] --> C["Mitigate first<br/>rollback, scale, failover"] --> D["Communicate<br/>status updates"] --> E["Find root cause"] --> F["Postmortem<br/>blameless, with action items"]
```

Key point to say: **mitigate first, investigate after.** Stop the impact quickly, then find the cause.

Monitoring answer: track the four golden signals (latency, traffic, errors, saturation), alert on symptoms users feel, keep runbooks for common alerts, and review alerts that fire too often.

## 5. Security checklist for answers

- Least privilege IAM, roles instead of long-term keys, MFA, no root usage
- Encryption at rest and in transit (KMS, TLS)
- Secrets in a secrets manager, not in code
- Audit logging (CloudTrail), threat detection, security scanning in the pipeline
- Network isolation: private subnets, security groups, restricted public access

## 6. Cost answer checklist

Right-size instances, use autoscaling, buy commitments for steady load (Savings Plans), use Spot for fault-tolerant work, use storage lifecycle rules, delete unused resources, use tags and budgets for visibility.

## 7. Mock interviews (last 3 days)

1. Ask a friend or colleague to interview you for 45 minutes, or record yourself answering.
2. Pick questions from the job description first.
3. After each mock, write down: where did I hesitate, what did I not know, what could be clearer?
4. Fix the top 3 gaps and repeat.

Self-score each answer from 1 to 3:

| Score | Meaning |
|---|---|
| 1 | I did not know, or I rambled |
| 2 | Correct but unstructured |
| 3 | Clear order, trade-offs and an example from my work |

## Practice questions

1. Design a highly available web application on AWS for a million users.
2. Your primary region goes down. What happens, and what is your RPO and RTO?
3. A deployment caused an outage. Walk me through the incident from alert to postmortem.
4. How would you reduce our AWS bill by 30% without hurting reliability?
5. How would you secure a CI/CD pipeline that deploys to production?
6. Tell me about the hardest production issue you solved. (Use your Week 1 story.)

## Q&A: Extra questions with answers

**1. Design a multi-region setup. When is it worth the cost?**
Worth it for very strict RTO and RPO, regulation, or global latency needs. Use Route 53 health checks and routing (failover or latency), replicated data (Aurora Global Database, DynamoDB global tables, S3 replication), infrastructure as code so both regions are identical, and regular failover tests. Mention the cost and complexity (data consistency, double the spend) and that many systems only need multi-AZ plus backups.

**2. Migrate a monolith from on-premises to AWS with minimal downtime?**
Assess and map dependencies, build the landing zone (accounts, network, IAM), choose the strategy (rehost first, then improve), replicate data continuously (for example AWS DMS for databases), test thoroughly, cut over with lowered DNS TTL, keep a rollback plan, and monitor closely afterwards.

**3. Logging, monitoring and alerting for 50 microservices?**
Standard structured logs to a central place (CloudWatch Logs or an ELK or Loki stack), metrics per service (latency, traffic, errors, saturation), distributed tracing, dashboards per service and a global one, alerts based on SLOs, runbooks linked from alerts, and a consistent tagging and naming standard.

**4. EC2, ECS, EKS or Lambda for a new workload?**
Lambda for event-driven and spiky workloads with short tasks. ECS (Fargate) for containers without Kubernetes overhead. EKS when you need the Kubernetes ecosystem, portability or advanced scheduling and have the team skills. EC2 for full control, special software or steady high utilisation. Decide using team skills, traffic pattern, cost and operational effort.

**5. On-call gets 100 alerts a night.**
Audit the alerts: delete ones nobody acts on, make alerts symptom-based (user impact), tune thresholds, group duplicates, add severity levels, automate common fixes, write runbooks, and review alert quality after each on-call rotation.

**6. How do you run a blameless postmortem?**
Within a few days, with a timeline, impact, root cause (use "five whys"), what went well, what went badly, and action items with owners and dates. Focus on systems and processes, not people.

**7. What are SLI, SLO and SLA?**
SLI is a measurement (for example the percentage of successful requests). SLO is the target (99.9% over 30 days). SLA is the contract with customers, with consequences if missed. The gap between 100% and the SLO is the error budget, which guides how fast you can release.

**8. A sudden 10x traffic spike?**
Short term: scale out (Auto Scaling, pre-warmed capacity), cache aggressively (CDN, application cache), shed or rate-limit non-critical traffic, and protect the database (connection pools, read replicas). Long term: load test, find bottlenecks, and use queues to absorb bursts.

**9. Least privilege across 20 AWS accounts?**
AWS Organizations with separate accounts per environment or workload, SCPs as guardrails, centralised sign-in with IAM Identity Center and role-based access, permission boundaries, no long-term keys, Access Analyzer and regular access reviews, and central logging in a dedicated account.

**10. A time you reduced cost or risk at scale?**
Use your own story: what you found (idle resources, oversized instances, missing tags, public exposure), how you measured it, what you changed, the exact saving or risk removed, and how you prevented it from coming back (budgets, guardrails, automation).

## Commands for incidents and scripting

### Quick triage on a Linux server
```bash
uptime; free -m; df -h
top -b -n1 | head -20
ss -s; ss -tulpn
dmesg -T | tail -30
journalctl -p err -n 50 --no-pager
last -n 10                              # recent logins
sudo ausearch -m USER_LOGIN -ts today   # auth events (auditd)
```

### Logs and metrics
```bash
aws logs tail /aws/ec2/app --since 1h --follow
aws logs filter-log-events --log-group-name NAME --filter-pattern "ERROR" --start-time $(date -d '1 hour ago' +%s)000
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-xxxx --start-time 2026-12-10T00:00:00Z \
  --end-time 2026-12-10T12:00:00Z --period 300 --statistics Average
```

### Backups and recovery
```bash
aws rds create-db-snapshot --db-instance-identifier DB --db-snapshot-identifier DB-manual-2026-12-10
aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier DB \
  --target-db-instance-identifier DB-restore --restore-time 2026-12-10T10:00:00Z
aws ec2 create-snapshot --volume-id vol-xxxx --description "before change"
aws s3api put-bucket-versioning --bucket BUCKET --versioning-configuration Status=Enabled
```

### Small bash and Python habits that impress
```bash
set -euo pipefail                       # first line of a safe bash script
for i in $(aws ec2 describe-instances --query 'Reservations[].Instances[].InstanceId' --output text); do echo "$i"; done
```
```python
import boto3
ec2 = boto3.client("ec2")
for r in ec2.describe_volumes(Filters=[{"Name": "status", "Values": ["available"]}])["Volumes"]:
    print(r["VolumeId"], r["Size"])      # unattached EBS volumes
```
Be ready to explain a short script you wrote at work: what it does, how it handles errors, and how you ran it safely.

## Rapid-fire round (one-line answers)

| Question | Answer |
|---|---|
| RPO vs RTO | Data you can lose vs time you can be down |
| Horizontal vs vertical scaling | More machines vs bigger machine |
| Stateful vs stateless | Keeps data locally vs any instance can serve any request |
| Forward vs reverse proxy | Client side vs server side |
| Symmetric vs asymmetric encryption | One shared key vs public and private key pair |
| What is a bastion host | Hardened entry server to reach private resources (SSM Session Manager can replace it) |
| What is a CDN | Edge caches that serve content closer to users |
| Cache invalidation strategies | TTL, versioned file names, explicit invalidation |
| What is a dead-letter queue | Holds messages that failed processing repeatedly |
| SQS vs SNS vs EventBridge | Queue (pull, decouple) vs pub/sub fan-out (push) vs event bus with rules and routing |
| What is eventual consistency | Replicas become consistent after a short delay |
| What is a circuit breaker | Stops calling a failing dependency to avoid cascading failure |
| What is chaos engineering | Injecting failures on purpose to find weaknesses |
| Shift left security | Test and scan early in the pipeline |
| What is the shared responsibility model | AWS secures the cloud, you secure what you put in it |
| Spot vs On-Demand vs Savings Plans | Cheap interruptible vs flexible pay-as-you-go vs commitment discount |

## Final checklist

- [ ] Can design and explain a highly available architecture in 5 to 8 minutes
- [ ] Can explain RPO, RTO and the 4 DR strategies
- [ ] Can walk through an incident from alert to postmortem
- [ ] 3 mock interviews done and top gaps fixed
- [ ] Questions for the interviewer ready

Good luck. If this helped, subscribe to V Cloud AI on YouTube for more Cloud, DevOps and AI videos in Telugu.
