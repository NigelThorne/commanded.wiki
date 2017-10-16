### Command

Used to instruct an application to do something, they are named in the imperative: register account, transfer funds, mark fraudulent activity. Commands only have one receiver: the code that does the work the command wants done. A command is dispatched to its corresponding handler using a [router](#router).

### Event handler

Receives every event persisted to the event store. The event store remembers the handler's last seen event to support restarts. The handler must acknowledge receipt of each processed event. 

### Process manager

Coordinates one or more aggregates: receives events and dispatches commands. May also track state necessary to route commands to the appropriate aggregate.

### Projection

Read model built to support a specific query, often using denormalised data. Projections are cheap and easy to build and rebuild.

#### Projector

An [event handler](#event-handler) that populates a read model projection from data contained within the events it is interested in. Projectors run asynchronously and are decoupled from each other.

### Router

Maps a command to its corresponding handler function.