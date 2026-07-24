# Security Groups: Trust Model

`modules/sg` defines the network trust boundaries between every layer of the stack. This document explains *why* the rules are chained the way they are, not just what they allow.

## The Chain

```mermaid
flowchart TD
    Internet(["Internet<br/>0.0.0.0/0 : 80, 443"]) --> ALBSG["alb-sg<br/>(ALB)"]
    ALBSG -->|"TCP container_port<br/>referenced_security_group_id (not a CIDR)"| ECSSG["ecs-sg<br/>(ECS Fargate tasks)"]
    ECSSG -->|"TCP 3306<br/>referenced_sg"| RDSSG["rds-sg<br/>(RDS MySQL)"]
    ECSSG -.->|"self-all: -1, all protocols<br/>(traffic between ECS tasks)"| ECSSG
    RDSSG -.->|"self-all: -1, all protocols"| RDSSG
```

## Why `referenced_security_group_id`, not CIDR blocks

Every ingress rule (except the ALB's own public 80/443) points at a **security group ID**, not an IP range:

- `ecs-sg` only accepts traffic on `container_port` from whatever holds `alb-sg` — not "anything in the VPC."
- `rds-sg` only accepts 3306 from `ecs-sg` — not "anything in the private subnets."

A CIDR-based rule (`10.0.0.0/16`) trusts *any* resource that happens to land in that subnet range. A SG-reference rule trusts only resources that are explicitly members of that SG. If an unrelated task or instance later launches into the same subnet, it still can't reach RDS — it isn't in `ecs-sg`.

## Why `self-all` on `ecs-sg` and `rds-sg`

```hcl
self-all = {
  ip_protocol                  = "-1"
  referenced_security_group_id = "self"
}
```

Allows members of the same SG to talk to each other on any port/protocol. For `ecs-sg`, this covers task-to-task traffic within the service. It's a broad rule — if the app never needs task-to-task communication, it could be dropped, but it's harmless since only ECS-managed ENIs ever join that SG.

## What's deliberately *not* open

- **No direct internet ingress to `ecs-sg` or `rds-sg`** — only the ALB is internet-facing; tasks and the database are reachable only through the chain above.
- Fargate tasks have `assign_public_ip = false` (see `docs/ecs.md`), so there's no path to them that bypasses the ALB even if the SG were misconfigured.

## Egress

All three SGs allow all outbound (`0.0.0.0/0`, all protocols). Tasks need this for ECR pulls, CloudWatch, and Secrets Manager calls routed through the NAT Gateway. Locking down egress would need explicit VPC endpoint rules per AWS service used; not done here.

## Reference

- `modules/sg/main.tf` — all three SG definitions
- `docs/ecs.md` — how the ECS security group and networking fit into task placement
