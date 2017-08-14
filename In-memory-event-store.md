Commanded provides an in-memory event store implementation, for **test use only**, in the module `Commanded.EventStore.Adapters.InMemory`. This is a transient event store without persistence.

### Configuration

Ensure you configure the in-memory adapter in your environment config file, `config/test.exs`:

```elixir
config :commanded,
  event_store_adapter: Commanded.EventStore.Adapters.InMemory
```

Ensure Commanded is recompiled to include the configured adapter:

```console
$ MIX_ENV=test mix deps.compile --force commanded
```

### Usage

Then start the in-memory `GenServer` process in `test/test_helper.exs`:

```elixir
{:ok, _pid} = Commanded.EventStore.Adapters.InMemory.start_link()
```

Or use ExUnit's case template feature to restart the in-memory event store for each test run. This will prevent one test from affecting another.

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

  # ...
end
```
