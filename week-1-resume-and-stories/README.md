# Week 1: Resume with Impact and Your 5 Stories

Goal: by the end of this week you can talk about your own work clearly, with numbers.

[Back to the main plan](../README.md) | [Next: Week 2](../week-2-linux-network-aws-troubleshooting/README.md)

## 1. Resume: show impact, not duties

Write each bullet with this formula:

```mermaid
flowchart LR
    A["Action<br/>(what you did)"] --> B["Tool or method<br/>(how)"] --> C["Result with a number<br/>(impact)"]
```

| Weak (duty) | Strong (impact) |
|---|---|
| Managed AWS infrastructure | Cut monthly AWS cost by 28% by right-sizing EC2 and removing unused EBS volumes |
| Worked on CI/CD pipelines | Reduced deployment time from 45 to 12 minutes by moving to a parallel pipeline with caching |
| Used Terraform | Rebuilt 3 environments with reusable Terraform modules, cutting environment setup from 2 days to 2 hours |
| Handled incidents | Led the response for a database outage and cut recovery time from 90 to 25 minutes with new runbooks and alerts |

These examples show the format only. Use your own real numbers. If you do not know a number, estimate honestly and be ready to explain how you measured it.

Resume checklist:

- [ ] 3 to 4 strongest projects at the top, each with impact numbers
- [ ] Tools listed by what you actually used in production
- [ ] Certifications at the bottom (they support your experience, they do not replace it)
- [ ] One page if possible, two at most

## 2. The 5 stories

Prepare one story for each. Interviewers at this level ask for them directly: "Tell me about a time when..."

| # | Story | Prompt to remember it |
|---|---|---|
| 1 | An outage you handled | What broke, how did you find it, what did you change so it never repeats? |
| 2 | A cost saving | Where did money leak, how did you find it, how much did you save? |
| 3 | A migration or upgrade | What moved, what was risky, how did you reduce risk? |
| 4 | An automation you built | What manual work, what tool, how much time saved? |
| 5 | A security fix | What was exposed, how did you find it, how did you fix and prevent it? |

Tell each story with the STAR method:

```mermaid
flowchart LR
    S["Situation<br/>Context in 1 or 2 lines"] --> T["Task<br/>What you were responsible for"]
    T --> A["Action<br/>What YOU did, step by step"]
    A --> R["Result<br/>Numbers and outcome"]
    R --> L["Learning<br/>What you changed afterwards"]
```

Tips:

- Spend most of the time on **Action** and **Result**.
- Say "I" for what you did and "we" for what the team did. Be honest about both.
- Keep each story to 2 or 3 minutes. Practise with a timer.
- Include one thing that went wrong or was hard. It makes the story credible.

## 3. "Tell me about yourself" (60 to 90 seconds)

```mermaid
flowchart TD
    A["Who you are now<br/>Role, years, area"] --> B["Your strongest 2 or 3 achievements<br/>with numbers"]
    B --> C["Main tools you use<br/>AWS, Terraform, Kubernetes..."]
    C --> D["Why this role<br/>and why this company"]
```

Write it, say it out loud 5 times, and record yourself once.

## 4. Questions to ask the interviewer

- How does the team handle on-call and incidents?
- What does the deployment process look like today, and what would you like to improve?
- What is the biggest infrastructure challenge in the next 6 months?
- How do you measure success for this role in the first 90 days?

## Week 1 checklist

- [ ] Resume rewritten with impact bullets
- [ ] 5 stories written in STAR format and practised out loud
- [ ] "Tell me about yourself" ready and recorded once
- [ ] 4 questions for the interviewer chosen
