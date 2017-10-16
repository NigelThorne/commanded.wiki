### Event handler

Receives every event persisted to the event store. The event store remembers the handler's last seen event to support restarts. The handler must acknowledge receipt of each processed event. 

### Projection

Read model built to support a specific query, often using denormalised data.

#### Projector

An [event handler](#event-handler) that populates a read model projection from data contained within the events it is interested in.