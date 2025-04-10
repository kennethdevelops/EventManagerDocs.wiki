EventManager is a robust tool designed to streamline and enhance communication within your game's logic. Its simplicity, ease of use, and 'plug-and-play' nature make it the perfect solution for managing complex events and interactions.

## Importing EventManager

After purchasing EventManager from the Asset Store, you'll be prompted to download and import the Asset. Upon completion of the import, the Unity Editor will load the asset package, and you'll be all set to start using EventManager!

## Creating Custom Events

Before diving into subscribing and triggering events, let's create a custom event. EventManager makes this process simple. To create a custom event, extend the base class `BaseEvent`:

```csharp
public class OnMyEvent : BaseEvent<OnMyEvent> { }
```

For example, if you're working on a game where the player can collect items, you might create an OnItemCollected event:

```csharp
public class OnItemCollected : BaseEvent<OnItemCollected> 
{
    public Item collectedItem;
}
```

In this case, the OnItemCollected event contains information about the collected item. We will subscribe to this event in the next section.

You can learn more about creating your own Events [here](https://github.com/kennethdevelops/EventManagerDocs/wiki/Creating-your-own-Events)

## Basic Actions

EventManager operates primarily through three actions: Subscribe, Trigger, and Unsubscribe. Here's a brief guide on how to use them:

### Subscribe to Events
This action allows you to listen for specific events. For example, to subscribe to the OnItemCollected event, use the following code:

```csharp
void Awake()
{
    EventManager.Subscribe<OnItemCollected>(OnItemCollectedHandler, this);
}
```

### Trigger Events
This action initiates the event, notifying all subscribed listeners. To trigger the OnItemCollected event, use the following code:

```csharp
public void OnTriggerEnter(Collider collider)
{
    new OnItemCollected { collectedItem = item }.Trigger(this);
}
```

### Unsubscribe from Events
This action removes the listener from specific events. To unsubscribe from the OnItemCollected event, use the following code:

```csharp
void OnDestroy()
{
    EventManager.Unsubscribe<OnItemCollected>(OnItemCollectedHandler);
}
```

Check out the other pages in this wiki for more examples and detailed instructions on how to use EventManager effectively.