EventManager offers a powerful way to customize events, allowing you to communicate any type of information across different systems within your game logic with ease. 

This customization is pivotal as it caters to various scenarios in your game and specific requirements which can vary based on the particular system listening to the event. For example, an `OnEnemyDied` event might need to convey the enemy's position, type, and who killed it. With EventManager, you can tailor your events to send the exact data needed for each scenario.

## Simple Steps

Creating your own events in EventManager is a straightforward process. You can create an event by extending the base class `BaseEvent`, as demonstrated below:

```csharp
public class OnMyEvent : BaseEvent<OnMyEvent> 
{

}
```

This is the basic structure of a custom Event in EventManager. However, the real power comes from being able to specify the data the event carries. You can add fields to your event to store this data like any regular class:

```csharp
public class OnMyEvent : BaseEvent<OnMyEvent> 
{
    public int intValue;
    public float floatValue;
    public string stringValue;
}
```

In this example, we've added fields for integer, float, and string data, but you have the freedom to use any data types you need. An event can include other classes, structs, pointers, and more; it is simply a regular C# class. For example, an OnItemCollected event might carry data about the item's type, its rarity, and the player's position when the item was collected:


```csharp
public class OnItemCollected : BaseEvent<OnItemCollected> {
    public ItemType itemType;
    public ItemRarity itemRarity;
    public Vector3 playerPosition;
}
```

In case you prefer not to expose your fields publicly, you can use private fields and access them via properties/getters:

```csharp
public class OnMyEvent : BaseEvent<OnMyEvent> {
    private int intValue;
    public int IntValue { get { return intValue; } set { intValue = value; } }

    private float floatValue;
    public float FloatValue { get { return floatValue; } set { floatValue = value; } }

    private string stringValue;
    public string StringValue { get { return stringValue; } set { stringValue = value; } }
}
```

## Event Naming Best Practices

While it's not mandatory, it's recommended to follow a consistent naming pattern for your events. Typically, you can use the "On[event verb past]" format, such as OnGameStarted, OnEnemyDied, or OnPlayerHealthUpdated. This naming convention not only promotes consistency but also provides clear understanding of when the event is expected to be triggered.

Remember, EventManager is designed to provide you with the flexibility to meet your game's unique requirements. As such, there are no restrictions on the types or number of fields you can add to your custom events.