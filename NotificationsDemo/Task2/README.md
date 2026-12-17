### Письмово (у `README.md`)

- Що саме бере на себе `TypedResults.ServerSentEvents` порівняно з ручним записом у `HttpContext.Response`, і навіщо при цьому все одно потрібен `Channel<T>` у `NotificationBroadcaster`?

    - `TypedResults.ServerSentEvents` бере на себе запис відповіді до `Http Body`, бо це є головною особливістю SSE. Channel тут все одно потрібен, бо ця операція асинхонна. 
- Навіщо в `NotificationBroadcaster` використано обмежений канал (`BoundedChannelOptions(100)` + `DropOldest`)?

    - Щоб зробити ліміт у 100 нотіфікацій. Після його досягнення найстарші будуть просто видалятися.