## Frequently asked questions

- [How do I build a read model?](#how-do-i-build-a-read-model)
- [How do I deal with eventually consistent read models?](#how-do-i-deal-with-eventually-consistent-read-models)

--- 

### How do I build a read model?

Use an [event handler](/slashdotdash/commanded#event-handlers) to project domain events into a read model store. You can use almost any storage adapter: relational database, NoSQL, full-text search index, filesystem. 

You can use [Commanded Ecto projections](https://github.com/slashdotdash/commanded-ecto-projections) to build a read model using one of the databases supported by Ecto (PostgreSQL, MySQL, et al).

### How do I deal with eventually consistent read models?

1. "Fake it, until you make it" by returning data populated from the command successfully dispatched.
2. Poll the read model until it has been updated with the expected change.
3. Use pub/sub to notify subscribers when the read model has been updated.

Commanded [v0.13.0](/slashdotdash/commanded/blob/master/CHANGELOG.md#v0130) includes support for returning the aggregate's stream version after successfully dispatching a command. This information can be used to wait for the read model to be updated. Here's an example read model projections using Commanded Ecto projections where Elixir's Registry is used for [pub/sub notifications of read model updates](https://gist.github.com/slashdotdash/6d99bab1996e3676bce70e76867263f7).

