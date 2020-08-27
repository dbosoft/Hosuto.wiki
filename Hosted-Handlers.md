Hosuto adds a extension method AddHostedHandler (for IServiceCollection) to register a handler that will executed as hosted service. A handler is created from the hosts DI container and contains one method Execute to run the handler. 
Another overload of AddHostedHandler also allows to use a Func<IServiceProvider, CancellationToken, Task> delegate to set the handler code. 

```csharp
            services.AddHostedHandler((sp, cancelToken) =>
            {
                var dispatcher = sp.GetRequiredService<IMessageDispatcher>();
                dispatcher.RegisterRecipient(this);
                return Task.CompletedTask;
            });
  ```