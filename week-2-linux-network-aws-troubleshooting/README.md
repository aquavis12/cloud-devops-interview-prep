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

## Q&A: Interview questions with answers

**Linux and networking**

**1. A server is slow. What do you check, in order?**
First ask what changed and since when. Then check load and CPU (`top`, `uptime`), memory and swap (`free -m`), disk space and I/O (`df -h`, `iostat`), network (`ss -s`, connection counts), then the application logs and the dependencies it calls (database, other APIs). Fix the bottleneck you find, not the first suspect.

**2. What happens when you type a URL in the browser?**
DNS resolves the name to an IP (browser cache, OS, resolver, authoritative servers). The browser opens a TCP connection (three-way handshake), then a TLS handshake (certificate check, keys), then sends the HTTP request. A load balancer or CDN forwards it to a server, which responds. The browser renders the page.

**3. A process uses 100% CPU. What do you do?**
Find it with `top` or `ps aux --sort=-%cpu`. Check whether it is expected (batch job, traffic spike) or stuck (infinite loop). Look at its logs and, if needed, tools like `strace` or a profiler. Restart or scale as a short-term fix, then fix the cause. Add a CPU alarm.

**4. `df` says disk full but `du` does not add up. Why?**
Usually deleted files still held open by a running process (find with `lsof +L1`, restart the process to free space), or inode exhaustion (`df -i`), or a mount hiding files underneath, or files in another mount.

**5. TCP vs UDP?**
TCP is connection-based, reliable and ordered (web, SSH, databases). UDP is connectionless with no delivery guarantee but lower overhead (DNS queries, streaming, VoIP, QUIC is built on UDP).

**6. How does DNS resolution work? Why does TTL matter in migrations?**
The client asks a recursive resolver, which queries root, TLD and authoritative servers and caches the answer for the TTL. Before a migration, lower the TTL in advance so the change reaches users quickly, and raise it again afterwards.

**7. What are load average and swap? When do you worry?**
Load average is the average number of runnable (and waiting) processes over 1, 5 and 15 minutes. Compare it to the CPU count: sustained load above the core count means queuing. Heavy swap use means memory pressure and slowness, so check memory leaks or size up the instance.

**AWS**

**8. A private-subnet EC2 cannot reach the internet.**
Check the subnet route table for `0.0.0.0/0` to a NAT Gateway, that the NAT Gateway is in a public subnet whose route table points to an Internet Gateway, that it has an Elastic IP, and that the security group and NACL allow outbound traffic and return traffic. For AWS services only, a VPC endpoint can replace NAT.

**9. Two accounts need the same S3 bucket securely.**
Best: a bucket policy that allows a specific IAM role in the other account, plus that role's own IAM policy in the other account (both sides must allow). Use least privilege, require TLS, and enable logging. Avoid sharing access keys.

**10. Lambda in a VPC cannot reach the internet or AWS APIs.**
A Lambda in a VPC has no internet by default. Put it in private subnets with a route to a NAT Gateway, or use VPC endpoints for the AWS services it needs. Also check the security group's outbound rules.

**11. How do you reduce NAT Gateway cost?**
Use VPC gateway endpoints for S3 and DynamoDB (free), interface endpoints for heavy AWS API traffic, keep traffic in the same AZ, avoid sending large downloads through NAT (for example pull images from ECR through endpoints), and remove unneeded NAT Gateways in dev environments.

**12. An S3 bucket was made public by mistake.**
Immediately turn on S3 Block Public Access, fix the policy or ACL, and check access logs or CloudTrail for what was accessed. Prevent it with account-level Block Public Access, AWS Config rules, Access Analyzer alerts and SCPs.

**13. Cross-account access with IAM roles?**
In the target account create a role with a trust policy that names the source account (or specific principal) and a permissions policy. The caller uses `sts:AssumeRole` and receives temporary credentials. Use external IDs for third parties and least privilege.

**14. How does Auto Scaling decide to scale? What makes it flap?**
By policies on metrics (target tracking on CPU, request count per target, or scheduled and step scaling). Flapping comes from thresholds too tight, too short cooldowns or warm-up times, slow-starting instances, or health checks that terminate healthy instances. Use target tracking and sensible warm-up and cooldown values.

**15. ALB returns 502 or 504. Causes?**
502 means a bad response from the target: the app crashed, closed the connection early, or sent an invalid response. 504 means the target timed out: slow app or database, the idle timeout being lower than the app's response time, or security groups blocking the ALB to target path. Check target health, app logs and the ALB access logs.

## Commands cheat sheet

### Linux: system and processes
```bash
uptime; top; htop                       # load and live processes
ps aux --sort=-%cpu | head              # top CPU users
ps aux --sort=-%mem | head              # top memory users
free -m                                 # memory and swap
vmstat 1 5                              # CPU, memory, swap, I/O over time
iostat -xz 1 5                          # disk I/O (sysstat package)
dmesg -T | tail -50                     # kernel messages (OOM killer, disk errors)
journalctl -xe                          # recent system logs with explanations
journalctl -u nginx --since "1 hour ago"
systemctl status|start|stop|restart|enable nginx
systemctl list-units --failed
kill -15 PID; kill -9 PID               # graceful stop, force stop
lsof -i :80                             # who uses port 80
lsof +L1                                # deleted files still held open
```

### Linux: disk, files, text
```bash
df -h; df -i                            # space and inodes
du -sh /var/* | sort -h | tail          # biggest folders
lsblk; blkid; mount | column -t
find / -type f -size +500M 2>/dev/null  # big files
find /var/log -name "*.log" -mtime +30  # old logs
grep -rn "ERROR" /var/log/app/          # search logs
tail -f /var/log/syslog | grep -i error
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head   # top client IPs
sed -i 's/old/new/g' file.conf
ls -l; chmod 640 file; chown user:group file; id; sudo -l
crontab -l; cat /etc/crontab
```

### Networking
```bash
ip addr; ip route; ip -s link          # addresses, routes, interface errors
ss -tulpn                               # listening ports and processes
ss -s                                   # connection summary
curl -v https://example.com             # full HTTP/TLS detail
curl -I https://example.com             # headers only
curl -w "%{time_namelookup} %{time_connect} %{time_starttransfer} %{time_total}\n" -o /dev/null -s URL
dig example.com; dig +short example.com; dig @8.8.8.8 example.com
nslookup example.com
ping -c 4 host; traceroute host; mtr host
nc -zv host 443                         # is the port reachable?
openssl s_client -connect host:443 -servername host   # inspect TLS certificate
sudo tcpdump -i any port 80 -nn         # packet capture
iptables -L -n; sudo ufw status; sudo firewall-cmd --list-all
```

### AWS CLI: EC2 and networking
```bash
aws sts get-caller-identity                              # who am I?
aws ec2 describe-instances --query 'Reservations[].Instances[].[InstanceId,State.Name,PrivateIpAddress,Tags[?Key==`Name`]|[0].Value]' --output table
aws ec2 describe-instance-status --instance-ids i-xxxx
aws ec2 get-console-output --instance-id i-xxxx --output text
aws ec2 describe-security-groups --group-ids sg-xxxx
aws ec2 describe-route-tables --filters Name=vpc-id,Values=vpc-xxxx
aws ec2 describe-network-acls --filters Name=vpc-id,Values=vpc-xxxx
aws ec2 describe-nat-gateways
aws ec2 describe-volumes --filters Name=status,Values=available     # unattached EBS
aws ec2 describe-addresses                                           # Elastic IPs
aws ssm start-session --target i-xxxx                                # shell without SSH
```

### AWS CLI: S3, IAM, logs, cost
```bash
aws s3 ls; aws s3 ls s3://bucket --recursive --human-readable --summarize
aws s3 sync ./folder s3://bucket/folder
aws s3api get-public-access-block --bucket BUCKET
aws iam list-users; aws iam list-roles
aws iam get-role --role-name ROLE
aws iam simulate-principal-policy --policy-source-arn ARN --action-names s3:GetObject
aws iam generate-credential-report; aws iam get-credential-report
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=DeleteBucket
aws logs tail /aws/lambda/FUNCTION --follow
aws cloudwatch describe-alarms --state-value ALARM
aws ce get-cost-and-usage --time-period Start=2026-11-01,End=2026-12-01 --granularity MONTHLY --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE
aws elbv2 describe-target-health --target-group-arn ARN
aws autoscaling describe-scaling-activities --auto-scaling-group-name ASG
aws rds describe-db-instances --query 'DBInstances[].[DBInstanceIdentifier,DBInstanceStatus,MultiAZ]'
```

## More important AWS topics (short answers)

**IAM policy evaluation: how does AWS decide allow or deny?**
Default is deny. An explicit deny always wins. Otherwise an allow is needed from the right policy types (identity policy, resource policy, and for Organizations the SCP must also allow; permission boundaries and session policies limit further). For cross-account access both accounts must allow.

**How do you secure the root user?**
Enable MFA, remove or never create root access keys, use it only for the few tasks that need it, and use IAM Identity Center or IAM roles for daily work.

**S3: how do you secure a bucket?**
Block Public Access, bucket policy with least privilege, encryption (SSE-S3 or SSE-KMS), versioning, access logging, TLS-only policy, and Access Analyzer. Use presigned URLs for temporary sharing.

**CloudWatch vs CloudTrail vs Config?**
CloudWatch: metrics, logs and alarms (how is it performing). CloudTrail: API call history (who did what). Config: resource configuration history and compliance rules (what changed and is it compliant).

**RDS: failover and backups.**
Multi-AZ gives automatic failover to a standby (HA). Automated backups give point-in-time restore within the retention period; manual snapshots stay until you delete them. Read replicas scale reads and can be promoted. Test restores.

**What is a VPC peering vs Transit Gateway?**
Peering is a one-to-one non-transitive connection. Transit Gateway is a hub that connects many VPCs and on-premises networks with transitive routing. Use peering for a few VPCs, Transit Gateway at scale.

**Route 53 routing policies?**
Simple, weighted (canary or A/B), latency, failover (with health checks), geolocation, and multi-value. Pick by the requirement (DR, performance, region rules).

**EBS vs EFS vs S3?**
EBS: block storage attached to one instance (in one AZ). EFS: shared network file system (NFS) across many instances and AZs. S3: object storage accessed over HTTP, virtually unlimited.

**How does an ALB differ from an NLB?**
ALB works at layer 7 (HTTP, path and host routing, WebSockets, authentication). NLB works at layer 4 (TCP, UDP, TLS), very high throughput, static IPs.

## Week 2 checklist

- [ ] Can draw and explain the EC2 debugging flow from memory
- [ ] Can explain 8 AWS comparison questions in under 1 minute each
- [ ] Linux commands practised on a real VM
- [ ] Bill investigation explained out loud
