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