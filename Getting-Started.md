Once you purchase EventManager from the Asset Store, a prompt to download and import the Asset appears, followed by the import dialog. 

*Note: Make sure to keep the "KennethDevelops" folder inside the "Assets/Plugins" folder. This is crucial because changing the location can disrupt the functioning of the asset.*

Post-import, the Unity Editor will take a few seconds to load the asset package. After this, you're set to dive into using EventManager!

Check the other pages in this wiki to see examples of how to utilize the asset effectively. 

Here's a brief guide on the three basic actions you can do with the asset: 

- **Subscribe to Events**
To subscribe to events, use the following code:
```csharp
EventManager.Subscribe(callback, this);
```

- **Unsubscribe to Events**
To unsubscribe from events, use the following code:
```csharp
EventManager.Unsubscribe(callback);
```

- **Trigger Events**
To trigger events, use the following code:
```csharp
new OnGameStart().Trigger();
```

There are a couple of sample events that come with the asset, but you can also create your own custom events by just extending the base class BaseEvent, like this:

```csharp
public class OnMyEvent : BaseEvent<OnMyEvent> { }
```