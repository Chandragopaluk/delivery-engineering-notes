# Queues, async, and back pressure

## The pattern

Synchronous systems make the caller wait for the work. Asynchronous systems accept the work, queue it, and do it when capacity allows. Most modern architectures push slow or bursty work (emails, report generation, payment settlement, document processing) onto **message queues** or **task queues** so the user-facing system stays responsive.

What this buys: the front of the system stays fast even when the back is busy, components can fail and retry independently, and load spikes get absorbed instead of causing outages.

What it costs: complexity. Work is now "accepted but not done", which creates new questions: what happens to a message that fails three times? How do you know how far behind the queue is? Who notices when it grows?

## Back pressure

The failure mode worth knowing by name. If work arrives faster than the system drains it, the queue grows without limit until something breaks: memory exhausts, latency explodes, or messages get silently dropped. **Back pressure** is the discipline of pushing back at the source: rejecting or slowing new work when the queue passes a threshold, so the system degrades loudly and predictably instead of collapsing quietly.

A system without back pressure doesn't fail when overloaded. It fails *later*, somewhere else, in a way that's much harder to diagnose.

## The same maths runs your delivery

This is queueing theory, and it applies identically to teams. A team taking on work faster than it finishes work is a queue without back pressure: WIP grows, cycle time explodes, and the failure shows up downstream as missed dates nobody can explain. Kanban WIP limits *are* back pressure: refusing new work at the threshold so the system stays predictable.

If you have ever enforced WIP limits on a delivery board, you already understand back pressure. The engineers' version just measures in messages per second instead of tickets per sprint.

## Questions this lets you ask

- "What happens to messages that fail processing? Where do they go and who looks at them?" (The answer should mention a dead-letter queue. Silence is a finding.)
- "What's our queue depth alerting threshold, and what's the runbook when we hit it?"
- "If the downstream system goes down for an hour, does the queue absorb it or overflow?"
- "Where does this design apply back pressure?" If the answer is nowhere, the design has decided overload is someone else's problem.
