You can use the [[in-memory event store]] to test your application.

1. Configure the in-memory adapter in the test environment config file `config/test.exs`:

    ```elixir
    config :commanded,
      event_store_adapter: Commanded.EventStore.Adapters.InMemory
    ```

2. Start the in-memory event store and your application in `test/test_helper.exs`:

    ```elixir
    {:ok, _pid} = Commanded.EventStore.Adapters.InMemory.start_link()
    {:ok, _} = Application.ensure_all_started(:my_app)
    ```

3. Run your tests using the `--no-start` flag:

    ```console
    mix test --no-start
    ```

You can also use an [ExUnit `CaseTemplate` to have the in-memory event store restarted between each test run](https://github.com/commanded/commanded/wiki/In-memory-event-store#exunit-case-template).

---

#### Using `strong` consistency for tests only

You can configure environment specific consistency setting for Commanded event handlers:

```elixir
# config/config.exs
use Mix.Config

config :my_app, consistency: :eventual
```

```elixir
# config/test.exs
use Mix.Config

config :my_app, consistency: :strong
```

Then read the setting when defining your event handlers and process managers:

```elixir
defmodule ExampleEventHandler do
  use Commanded.Event.Handler, 
    name: __MODULE__, 
    consistency: Application.get_env(:my_app, :consistency, :eventual)
end
```

--- 

#### Given *events* / When *command* / Then *assert* tests

In your test you can append events to the aggregate's event stream to setup its *given* state. Use `Commanded.EventStore.append_to_stream/3` to append events directly to the event store you've configured to use with Commanded. This allows you to configure a different event store for each environment (e.g. in-memory event store for test env). 

You need to map your app's domain events to `Commanded.EventStore.EventData` structs as follows:

```elixir
causation_id = UUID.uuid4()
correlation_id = UUID.uuid4()

event_data =
  Enum.map(events, fn -> event
    %Commanded.EventStore.EventData{
      causation_id: causation_id,
      correlation_id: correlation_id,
      event_type: Commanded.EventStore.TypeProvider.to_string(event),
      data: event,
      metadata: %{},
    }
  )

{:ok, _} = Commanded.EventStore.append_to_stream(stream_uuid, expected_version, event_data)
```

The `stream_uuid` will be your aggregate's identity and `expected_version` is the aggregate version (count of events already appended to its stream, use `0` when creating a new aggregate).

Once you've appended the events, you can dispatch the command via your router. The aggregate process will be started, it'll fetch its events, including those you just appended, and then handle the command.