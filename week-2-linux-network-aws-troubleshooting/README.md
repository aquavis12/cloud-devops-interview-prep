# Week 2: Linux, Networking and AWS Troubleshooting

Goal: when the interviewer says "something is broken", you know your **debugging order** and can say it clearly.

[Back to the main plan](../README.md) | [Previous: Week 1](../week-1-resume-and-stories/README.md) | [Next: Week 3](../week-3-terraform-cicd-containers/README.md)

## 1. Scenario: "I cannot reach my EC2 instance"

Follow the path of the request, from outside to inside:

```mermaid
flowchart TD
    A["Cannot reach EC2"] --> B{"Instance running and<br/>status checks passing?"}
    B -- No --> B1["Fix the instance first:<br/>console output, reboot, check disk and CPU"]
    B -- Yes --> C{"Public IP or Elastic IP<br/>(or reachable through VPN)?"}
    C -- No --> C1["Assign an Elastic IP, or use<br/>Session Manager or a bastion"]
    C -- Yes --> D{"Route table has a route<br/>to the Internet Gateway?"}
    D -- No --> D1["Add 0.0.0.0/0 route to the IGW"]
    D -- Yes --> E{"Security group allows<br/>the port from your IP?"}
    E -- No --> E1["Add the inbound rule"]
    E -- Yes --> F{"Network ACL allows traffic<br/>both directions?"}
    F -- No --> F1["Fix the NACL<br/>(it is stateless: allow return traffic)"]
    F -- Yes --> G{"Service listening on the port<br/>and OS firewall open?"}
    G -- No --> G1["Check with ss -tulpn,<br/>systemctl status, ufw or firewalld"]
    G -- Yes --> H["Check key pair, username,<br/>and application logs"]
```

Say it in one line: "I check instance health, then public path (IP and route), then security group, then NACL, then the service and OS firewall on the instance."

## 2. Scenario: "The website is slow or down"

```mermaid
flowchart LR
    U["User"] --> DNS["DNS resolves?<br/>dig"] --> CDN["CDN or load balancer<br/>healthy?"] --> TG["Targets healthy?<br/>health checks"] --> APP["App errors, CPU,<br/>memory, logs"] --> DB["Database slow?<br/>connections, queries"]
```

Questions to ask first: what changed recently (deployment, config, traffic spike)? Is it all users or some? Since when? Then check metrics and logs at each hop.

## 3. Linux commands you should be able to explain

| Problem | Commands |
|---|---|
| Is the service running? | `systemctl status nginx`, `journalctl -u nginx -n 100` |
| What is listening? | `ss -tulpn` |
| Disk full? | `df -h`, `du -sh /var/* \| sort -h`, `lsblk` |
| High CPU or memory? | `top` or `htop`, `free -m`, `ps aux --sort=-%mem \| head` |
| Network path | `curl -v URL`, `dig domain`, `traceroute host` |
| Permissions | `ls -l`, `chmod`, `chown`, `id` |
| Logs | `tail -f /var/log/...`, `journalctl -f` |

## 4. AWS questions with short answer outlines

| Question | Answer outline |
|---|---|
| Security group vs NACL | Security group: instance level, **stateful**, allow rules only. NACL: subnet level, **stateless**, allow and deny rules, evaluated in order. |
| IAM role vs IAM user | User: long-term credentials for a person or app. Role: temporary credentials, assumed by services or users. Prefer roles. |
| Internet Gateway vs NAT Gateway | IGW: two-way internet access for public subnets. NAT Gateway: lets private subnets reach the internet outbound only. It sits in a public subnet and costs hourly plus data processing. |
| Public vs private subnet | Public: has a route to an IGW. Private: no direct route to the internet. |
| VPC endpoint | Private access to AWS services without the internet. Gateway endpoints (S3, DynamoDB) vs interface endpoints (PrivateLink). |
| RDS Multi-AZ vs read replica | Multi-AZ: standby in another AZ for high availability and failover. Read replica: copy for scaling reads (asynchronous). Different purposes. |
| S3 storage classes | Choose by access pattern and cost: Standard, Intelligent-Tiering, Standard-IA, Glacier tiers. Use lifecycle rules. |
| How do you give an EC2 instance access to S3? | An IAM role attached through an instance profile, with least privilege. Never store access keys on the instance. |

## 5. Scenario: "Our AWS bill increased. Why?"

```mermaid
flowchart TD
    A["Bill increased"] --> B["Cost Explorer: group by Service"]
    B --> C["Drill into the top service<br/>group by Usage Type"]
    C --> D["Group by account, region or tag<br/>to find the owner"]
    D --> E["Find the resource<br/>(what changed and when?)"]
    E --> F["Fix: delete, resize, schedule or add a budget alert"]
    F --> G["Prevent: tags, budgets, anomaly detection"]
```

Common causes to mention: NAT Gateway data processing, idle or over-sized EC2 instances, unattached EBS volumes and old snapshots, idle load balancers, public IPv4 addresses, cross-AZ or internet data transfer, and forgotten test resources.

## Practice (out loud, 15 minutes each)

1. Debug an unreachable EC2 instance (use the flow above).
2. Explain the difference between security groups and NACLs with an example.
3. Explain why a private instance cannot reach the internet and how to fix it.
4. A bill doubled this month. Walk me through your investigation.
5. Disk is 100% full on a production server. What do you do?

## Week 2 checklist

- [ ] Can draw and explain the EC2 debugging flow from memory
- [ ] Can explain 8 AWS comparison questions in under 1 minute each
- [ ] Linux commands practised on a real VM
- [ ] Bill investigation explained out loud
