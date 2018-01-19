Commanded provides an in-memory event store implementation, for **test use only**, in the module `Commanded.EventStore.Adapters.InMemory`. This is a transient event store without persistence.

### Configuration

Ensure you configure the in-memory adapter in your environment config file, `config/test.exs`:

```elixir
config :commanded,
  event_store_adapter: Commanded.EventStore.Adapters.InMemory
```

### Usage

#### ExUnit test helper

Start the in-memory `GenServer` process in `test/test_helper.exs`:

```elixir
{:ok, _pid} = Commanded.EventStore.Adapters.InMemory.start_link()
```

#### ExUnit case template

You can use ExUnit's case template feature to restart the in-memory event store for each test run. This will prevent one test from affecting another.

```elixir
defmodule InMemoryEventStoreCase do
  use ExUnit.CaseTemplate

  setup do
    {:ok, event_store} = Commanded.EventStore.Adapters.InMemory.start_link()

    on_exit fn ->
      shutdown(event_store)
    end

    :ok
  end

  def shutdown(pid) when is_pid(pid) do
    Process.unlink(pid)
    Process.exit(pid, :shutdown)

    ref = Process.monitor(pid)
    assert_receive {:DOWN, ^ref, _, _, _}, 5_000
  end
end
```

```elixir
defmodule ExampleTest do
  use InMemoryEventStoreCase

  # ... your tests
end
```

#### Issues

You might find that event handlers in your application attempt to subscribe to the in-memory event store before it has started. Use the `--no-start` flag to run the tests without starting your application supervisor.

```console
mix test --no-start
```

You can configure a mix alias to do this for you:

```elixir
defmodule MyApp.Mixfile do
  defp aliases do
    [
      "test": ["test --no-start"],
    ]
  end
end
```

Then you can run `mix test` as usual.

You will need to start you app after the in-memory event store using either of the above approaches (ExUnit test helper or case template):

```elixir
{:ok, _pid} = Commanded.EventStore.Adapters.InMemory.start_link()
{:ok, _} = Application.ensure_all_started(:my_app)
```