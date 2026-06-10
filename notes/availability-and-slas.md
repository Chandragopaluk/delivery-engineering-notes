# Availability, nines, and SLAs

## What the nines mean

Availability is quoted in "nines". Each extra nine cuts permitted downtime by a factor of ten, and roughly multiplies the engineering cost of achieving it.

| Availability | Downtime per year | Downtime per month | In plain terms |
|---|---|---|---|
| 99% ("two nines") | ~3.65 days | ~7.3 hours | Acceptable for internal tools nobody uses at weekends |
| 99.9% ("three nines") | ~8.8 hours | ~44 minutes | Typical commercial SaaS SLA |
| 99.99% ("four nines") | ~52 minutes | ~4.4 minutes | Requires redundancy, failover, and on-call discipline |
| 99.999% ("five nines") | ~5.3 minutes | ~26 seconds | Telco/payments territory. Very expensive |

## The arithmetic vendors hope you won't do

Availability compounds. If your service depends on components **in sequence**, you multiply their availabilities:

```
Service = Vendor A (99.9%) × Vendor B (99.9%) × Vendor C (99.9%)
        = 99.7%  →  ~26 hours of downtime a year
```

Three vendors each promising three nines, chained together, give you a service that is meaningfully worse than any of them individually. If your contract promises your customer 99.9% and your architecture chains three 99.9% dependencies, you have signed up to an SLA your system cannot mathematically deliver.

Components **in parallel** (redundant paths, either can serve) work the other way and improve availability:

```
Two redundant 99.9% components = 1 - (0.001 × 0.001) = 99.9999%
```

## Questions this lets you ask

- "Our customer SLA is 99.9%. What is the *composite* availability of the dependency chain, not the best component?"
- "Is that vendor's 99.95% measured monthly or annually, and what do service credits actually compensate us for?" (Usually: a token credit, never your business impact.)
- "Which dependencies are in sequence and which are redundant? Show me on the diagram."
- "What does moving from three nines to four nines cost, and does the business case justify it?" (Often it doesn't. Saying so is a delivery decision, not an engineering one.)

## Failover is not free

Redundancy patterns (active-passive failover, active-active, replication) are how teams buy nines. Each adds cost, complexity, and new failure modes of its own: failover that has never been tested is a hope, not a control. If a team claims four nines, the follow-up is "when did we last exercise the failover, and what happened?"
