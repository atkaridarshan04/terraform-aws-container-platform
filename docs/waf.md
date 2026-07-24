# WAF: Rule Chain

`modules/waf` attaches a regional WAFv2 Web ACL to the ALB. This document explains the reasoning behind the rule ordering — the rule list itself is already in the root [README](../README.md#configuration-reference).

## Why this priority order

```
priority 0  Rate limit (1000 req / 5 min)         ← cheapest check, runs first
priority 1  AWSManagedRulesCommonRuleSet
priority 2  AWSManagedRulesKnownBadInputsRuleSet
priority 3  AWSManagedRulesSQLiRuleSet             ← app talks to MySQL
priority 4  AWSManagedRulesLinuxRuleSet
priority 5  AWSManagedRulesAmazonIpReputationList
```

WAF evaluates rules in priority order and stops at the first match. The rate limit is priority 0 deliberately: it's a simple counter check, far cheaper than running a request through five managed rule groups' pattern matching. A flood of junk traffic gets dropped at priority 0 before it ever reaches the more expensive managed rules — so the flood doesn't waste WAF evaluation capacity on requests that were going to be blocked anyway.

The managed rule groups are AWS-maintained pattern sets, chosen for what actually applies to this stack:

- **SQLi rule set is explicitly prioritized because the app connects to MySQL RDS** — this isn't a generic "include everything" choice, it's because SQL injection is a real path to the database this stack exposes.
- **Known Bad Inputs** covers exploit patterns like Log4j and Spring4Shell — relevant regardless of app language, since these tend to spray broadly.
- **Linux rule set** — LFI/path traversal patterns relevant to the container's Linux base image.
- **IP reputation list** — blocks known bad actors (bots, scanners, TOR exit nodes) via AWS threat intel, independent of request content.

`override_action { none {} }` on the managed groups means each rule uses its own default action (mostly `Block`) rather than being downgraded to count-only.

## Reference

- `modules/waf/main.tf` — Web ACL and rule definitions
- `README.md` — WAF rule list in "Configuration Reference"
