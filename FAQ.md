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

1. "Fake it, until you make it" by returning data populated from the command successfully dispatched.
2. Poll the read model until it has been updated with the expected change.
3. Use pub/sub to notify subscribers when the read model has been updated.

Commanded [v0.13.0](/slashdotdash/commanded/blob/master/CHANGELOG.md#v0130) includes support for returning the aggregate's stream version after successfully dispatching a command. This information can be used to wait for the read model to be updated. Here's an example read model projections using Commanded Ecto projections where Elixir's Registry is used for [pub/sub notifications of read model updates](https://gist.github.com/slashdotdash/6d99bab1996e3676bce70e76867263f7).

