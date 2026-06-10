# The trade-offs engineers argue about

Three distinctions cover most architecture disagreements. Knowing them means you can referee the argument instead of waiting for it to end.

## Performance vs scalability

- A **performance** problem: the system is slow for one user.
- A **scalability** problem: the system is fast for one user and slow under load.

Why it matters in delivery: these have different fixes, different costs, and different timelines. A performance problem might be a two-day profiling exercise. A scalability problem might be a re-architecture. When a team says "it's slow", the first question is *which one*, because the estimate differs by an order of magnitude.

## Latency vs throughput

- **Latency**: how long one request takes.
- **Throughput**: how many requests complete per unit time.

You can have brilliant throughput and terrible latency (batch processing) or the reverse. Systems are usually tuned for one at the expense of the other. When a requirement says "fast", make the business state which they mean: a trading desk cares about latency, a reporting pipeline cares about throughput, and building for the wrong one is expensive rework.

## Consistency vs availability (CAP)

When a distributed system suffers a network partition (and it eventually will), it must choose:

- **Consistency**: every read returns the latest write, or an error. The system may refuse to answer rather than give a stale answer. Right choice when stale data is dangerous: balances, payments, inventory.
- **Availability**: every request gets an answer, but it may be stale. Right choice when an approximate answer beats no answer: social feeds, product views, analytics.

There is no third option during a partition. "We need it always available AND always consistent" is not a requirement, it is a misunderstanding, and it is better caught in design review than in incident review.

### Consistency comes in grades

- **Strong**: read always sees the latest write. Costs latency and availability.
- **Eventual**: replicas converge given time, reads may briefly lag. Cheap and usually fine.
- **Weak**: best effort, reads may miss writes entirely. Acceptable for things like live video, where a lost frame doesn't matter.

## The delivery manager's version

Every one of these is a business decision wearing an engineering costume. The engineers can tell you the options and costs; only the business can say whether stale data for 30 seconds is acceptable. Your job is making sure that question gets asked explicitly, with the trade-off written down, before the system makes the choice by accident.
