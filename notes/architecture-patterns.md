# Architecture patterns in one page

Six patterns cover most of what a delivery manager will hear proposed. For each: what it is, what it buys, what it costs, and the question to ask.

## Layered (n-tier)

Code organised in horizontal layers (presentation, business logic, data), each talking only to the layer below. **Buys**: simplicity, separation of concerns, easy to staff. **Costs**: changes often cut through every layer, so "small" changes aren't. **Ask**: "How often does a typical change touch more than one layer?" If the answer is "usually", estimates will run hot.

## Monolithic

One deployable unit containing everything. Unfashionable and frequently correct. **Buys**: simple deployment, easy debugging, no network calls between components, fast to build with a small team. **Costs**: scaling means scaling everything; one team's bad release takes down everyone. **Ask**: "What's the actual problem with the monolith?" If nobody can name one beyond fashion, breaking it up is cost without benefit.

## Microservices

Independent services, each owning one capability, communicating over a network. **Buys**: teams deploy independently, components scale independently, failures can be isolated. **Costs**: every function call becomes a network call (slower, can fail), testing and debugging span services, and you now run a distributed system with all the operational weight that carries. **Ask**: "Do we have the operational maturity (monitoring, on-call, deployment automation) to run twenty services, or are we splitting a monolith into a distributed monolith?" Conway's law works both ways: microservices fix team-scaling problems, not technology problems.

## Event-driven

Components react to events published by other components, usually via a message broker, rather than calling each other directly. **Buys**: loose coupling, natural fit for async work, easy to add new consumers without touching producers. **Costs**: the flow of logic is invisible (no call stack to read), debugging is archaeology, and exactly-once processing is genuinely hard. **Ask**: "How do we trace one business transaction across the events it spawns?" No good answer means incident calls will be long.

## MVC (Model-View-Controller)

Separates data (model), display (view), and input handling (controller). The default pattern of most web frameworks. **Buys**: well-understood, well-supported, easy hiring. **Costs**: at scale, controllers bloat into dumping grounds. **Ask**: rarely worth interrogating; it's the wallpaper of web development.

## Primary-replica (master-slave)

One node handles writes, copies (replicas) handle reads. The standard way databases scale read traffic. **Buys**: read scaling, a warm standby for failover. **Costs**: replication lag means replicas serve slightly stale data; writes don't scale this way at all. **Ask**: "What's our replication lag under load, and does anything read-after-write depend on the replica?" That mismatch is a classic source of bugs that "only happen in production".

## The meta-question

For any proposed pattern: "What problem do we have *today* that this solves, and what new operational burden does it create?" Patterns adopted for CV value rather than problem fit are a delivery risk you can spot before a line of code is written.
