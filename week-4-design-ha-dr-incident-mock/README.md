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

## Extra question bank

1. Design a multi-region setup. When is it worth the cost?
2. How would you migrate a monolith from on-premises to AWS with minimal downtime?
3. Design logging, monitoring and alerting for 50 microservices.
4. How do you decide between EC2, ECS, EKS and Lambda for a new workload?
5. Your on-call gets 100 alerts a night. How do you fix alert fatigue?
6. How do you do a blameless postmortem? What goes in it?
7. What are SLI, SLO and SLA? Give an example.
8. How would you handle a sudden 10x traffic spike?
9. How do you design for least privilege across 20 AWS accounts? (AWS Organizations, SCPs, roles)
10. Tell me about a time you reduced cost or risk at scale.

## Final checklist

- [ ] Can design and explain a highly available architecture in 5 to 8 minutes
- [ ] Can explain RPO, RTO and the 4 DR strategies
- [ ] Can walk through an incident from alert to postmortem
- [ ] 3 mock interviews done and top gaps fixed
- [ ] Questions for the interviewer ready

Good luck. If this helped, subscribe to V Cloud AI on YouTube for more Cloud, DevOps and AI videos in Telugu.
