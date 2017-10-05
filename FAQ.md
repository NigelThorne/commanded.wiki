## Frequently asked questions

- [What event store can I use with Commanded?](#what-event-store-can-i-use-with-commanded)
- [How do I build a read model?](#how-do-i-build-a-read-model)
- [How do I deal with eventually consistent read models?](#how-do-i-deal-with-eventually-consistent-read-models)

--- 

### What event store can I use with Commanded?

You can choose between:

- [EventStore](https://github.com/slashdotdash/eventstore) by Ben Smith
  - Implemented in Elixir, MIT licensed event store that uses PostgreSQL (v9.5 or later) as the underlying storage engine.
  - [commanded_eventstore_adapter](https://github.com/slashdotdash/commanded-eventstore-adapter)

- Greg Young's [Event Store](https://geteventstore.com/)
  - An open-source, functional database with Complex Event Processing in JavaScript.
  - [commanded_extreme_adapter](https://github.com/slashdotdash/commanded-extreme-adapter)

There is also an [[in-memory event store|In-memory event store]] for *test use only*.

--- 

### How do I build a read model?

Use an [event handler](https://github.com/slashdotdash/commanded/blob/master/guides/Events.md#event-handlers) to project domain events into a read model store. You can use almost any storage adapter: relational database, NoSQL, full-text search index, filesystem. 

You can use [Commanded Ecto projections](https://github.com/slashdotdash/commanded-ecto-projections) to build a read model using one of the databases supported by Ecto (PostgreSQL, MySQL, et al).

--- 

### How do I deal with eventually consistent read models?

Use Commanded's [`:strong` consistency guarantee](https://github.com/slashdotdash/commanded/blob/master/guides/Commands.md#command-dispatch-consistency-guarantee) when dispatching commands to ensure any read models are up-to-date once the command has been successfully dispatch (added in v0.14.0).
