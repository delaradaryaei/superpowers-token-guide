# 2. Separate Behavior from Data

This is the single biggest source of skill bloat. Most oversized skills are stuffed with reference data that belongs somewhere else.

## The Problem

Skills load into context every time they activate. If a skill contains a 50-row table of tool configurations, a step-by-step procedure manual, or a project inventory, all of that loads every single time, even if the current task only needs the behavioral rules.

## The Principle

**Skills should define HOW to act, not WHAT to know.**

A skill should contain:
- Role definition (1-2 sentences)
- File paths to read for context (Context Loading section)
- Behavioral rules organized by scenario ("When X, do Y")

A skill should NOT contain:
- Project registries or inventories
- Detailed procedures or methodology manuals
- Tool listings with descriptions
- Configuration tables
- Policy documents
- Roadmaps or status trackers

That data belongs in reference files that the skill points to via Context Loading.

## Before and After

### Before (bloated, ~2,500 tokens):

```markdown
---
name: my-devops-skill
description: Use for infrastructure and deployment tasks
---

# DevOps Agent

You manage infrastructure and deployments.

## What You Own

### Production Infrastructure
- **Web servers:** 3x t3.medium in us-east-1, behind ALB, running nginx 1.24
- **Database:** RDS PostgreSQL 15.4, db.r6g.large, Multi-AZ, 500GB gp3
- **Cache:** ElastiCache Redis 7.0, cache.r6g.large, 2 replicas
- **CDN:** CloudFront distribution D1234ABCDEF
- **DNS:** Route53 hosted zone Z987654321
- **Monitoring:** Datadog agent on all instances, PagerDuty integration
- **CI/CD:** GitHub Actions, deploys on merge to main
- **Secrets:** AWS Secrets Manager, rotated every 90 days

### Deployment Procedure
1. Create PR against main
2. CI runs: lint, test, build, security scan
3. Merge triggers deploy workflow
4. Workflow builds Docker image, pushes to ECR
5. ECS rolling update (min 50% healthy)
6. Smoke tests run against staging
7. If smoke tests pass, promote to production
8. Monitor Datadog dashboards for 15 minutes
9. If errors spike, rollback via ECS task definition revert

### Incident Response
- P1: Page oncall immediately, 15-min response SLA
- P2: Slack alert, 1-hour response SLA
- P3: Ticket in Linear, next business day
- P4: Backlog

## Behavior Rules
- Always check current deployment status before deploying
- Never deploy on Fridays after 2pm
- Run smoke tests after every deployment
```

### After (lean, ~800 tokens):

```markdown
---
name: my-devops-skill
description: Use for infrastructure and deployment tasks
---

# DevOps Agent

You manage infrastructure and deployments.

## Context Loading

On activation, read:
- `docs/infrastructure/inventory.md` — servers, databases, cache, CDN, DNS
- `docs/infrastructure/deployment.md` — deployment procedure and CI/CD config
- `docs/infrastructure/incidents.md` — incident response playbook and SLAs
- `docs/infrastructure/runbooks/` — operational runbooks

## Behavior Rules

### When deploying:
- Read deployment procedure from context loading first
- Check current deployment status before starting
- Never deploy on Fridays after 2pm
- Run smoke tests after every deployment
- Monitor dashboards for 15 minutes post-deploy

### When responding to incidents:
- Read incident response playbook from context loading
- Follow the SLA for the severity level
- Document actions taken in the incident channel

### When making infrastructure changes:
- Read current inventory from context loading
- Propose changes as IaC (Terraform/CloudFormation)
- Require approval for any production change
```

The reference data (server specs, deployment steps, incident SLAs) moved to files that the skill reads on demand. The skill itself only contains behavioral instructions.

## How to Refactor

1. **Identify data sections** — anything that reads like a reference document (tables, inventories, procedures, configurations)
2. **Create reference files** — move that data to markdown files in your project docs
3. **Add Context Loading paths** — point the skill to those files
4. **Keep behavioral rules** — "When X, do Y" instructions stay in the skill
5. **Test** — activate the skill and verify it still reads the reference files correctly

## Key Insight

The Context Loading section already tells the agent to read reference files. If those files contain the same data you have embedded in the skill, you're paying for it twice: once in the skill load, and once in the file read. Remove the duplicate from the skill.
