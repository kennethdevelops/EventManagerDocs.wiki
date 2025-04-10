EventManager offers flexible options for subscribing to events, tailored to fit your specific needs. This page walks you through these options and how to use them effectively.

## Basic Subscription

The simplest way to subscribe to an event looks like this:

```csharp
EventManager.Subscribe<OnMyEvent>(MyEventHandler, this);
```

In this case, the `MyEventHandler` method gets called when the `OnMyEvent` event gets triggered. Here's what the `MyEventHandler` method might look like:

```csharp
private void MyEventHandler(OnMyEvent e)
{
    // Perhaps the event carries data about an enemy that has been slain
    Debug.Log("Enemy " + e.enemyID + " was slain!");
}
```

Note that the `callback` (here `MyEventHandler`) has a void return type and takes `TEvent` as a parameter.

## Prioritized Subscription

If you need to ensure that your event handler gets executed before or after others, you can set a `priority`:

```csharp
EventManager.Subscribe<OnMyEvent>(MyEventHandler, this, 0);
```

In this example, the `MyEventHandler` gets called before others with higher priority values. The default priority is `100`, and lower values get called sooner.

For instance, in a game where a player can collect items, you might have an inventory system that needs to process the item collection before an audio system plays a sound:

```csharp
// In the inventory system script
EventManager.Subscribe<OnItemCollected>(HandleItemCollected, this, 0);

...

private void HandleItemCollected(OnItemCollected e)
{
    // Process item collection
}

// In the audio system script
EventManager.Subscribe<OnItemCollected>(PlayItemCollectedSound, this, 100);

...

private void PlayItemCollectedSound(OnItemCollected e)
{
    // Play sound
}
```

## Targeted Subscription

EventManager also allows you to subscribe to events from specific objects:

```csharp
EventManager.Subscribe<OnMyEvent>(MyEventHandler, this, sender);
```

In this case, `MyEventHandler` only gets called when the object `sender` triggers the `OnMyEvent` event.

For example, if you have a game with multiple enemies and a specific action should only happen when a particular enemy dies, you could use targeted subscription:

```csharp
// This will only react to 'OnEnemyDied' events triggered by 'specificEnemy'
EventManager.Subscribe<OnEnemyDied>(HandleSpecificEnemyDeath, this, specificEnemy);

...

You can also use the extension to directly subscribe from the sender:

```csharp
// This will only react to 'OnEnemyDied' events triggered by 'specificEnemy'
specificEnemy.Subscribe<OnEnemyDied>(HandleSpecificEnemyDeath, this);

...

private void HandleSpecificEnemyDeath(OnEnemyDied e)
{
    // Special action for this enemy's death
}
```

## Targeted and Prioritized Subscription

Finally, you can combine targeted and prioritized subscription:

```csharp
EventManager.Subscribe<OnMyEvent>(MyEventHandler, this, sender, 150);
```

In this example, `MyEventHandler` only gets called when `sender` triggers the `OnMyEvent` event, and it gets called after all other handlers with priority below `150`.

```csharp
// In a game with a scoring system and a UI that displays the score
// The scoring system updates the score and then the UI reads the new score and updates the display

// In the scoring system script
EventManager.Subscribe<OnPointsScored>(UpdateScore, this, player, 0);

...

private void UpdateScore(OnPointsScored e)
{
    // Update score
}

// In the UI script
EventManager.Subscribe<OnPointsScored>(UpdateScoreDisplay, this, player, 100);

...

private void UpdateScoreDisplay(OnPointsScored e)
{
    // Display new score
}
```

You can also do this by calling the Subscribe method from the object itself (using an extension on Plugins.KennethDevelops.Extensions):

```csharp
sender.Subscribe<OnMyEvent>(MyEventHandler, this);
```

And you can optionally add a priority:

```csharp
sender.Subscribe<OnMyEvent>(MyEventHandler, this, 0);
```

## Advanced Sender Filtering

Sometimes, you might want to filter event triggers based on more complex criteria than simply the sender. In these cases, you can access the sender (stored as a C# object) and cast it to the specific type you're interested in:

```csharp
private void MyEventHandler(OnMyEvent e)
{
    if (e.sender is Enemy)
    {
        // Only handle event if it was triggered by an Enemy
        Enemy enemy = e.sender as Enemy;
        Debug.Log("Enemy " + enemy.name + " triggered an event!");
    }
}
```

In the example above, the event handler `MyEventHandler` will only process the event if it was triggered by an object of type `Enemy`. This allows for more sophisticated filtering based on the type of object triggering the event.

However, the sender filtering can be extended even further. You can filter by any other attribute of the sender, such as their game object, layer, or any other property that may be necessary. The only requirement is that you need to know the type of the sender to access its fields, methods, etc.

Here are a couple of additional examples:

```csharp
private void MyEventHandler(OnMyEvent e)
{
    if (e.TryGetSenderGameObject(out GameObject senderGameObject))
    {
        // Only handle event if the sender is in Layer "Enemies"
        if (senderGameObject.layer == LayerMask.NameToLayer("Enemies"))
        {
            Debug.Log("GameObject in the Enemies layer triggered an event!");
        }
    }
}

private void MyEventHandler(OnMyEvent e)
{
    if (e.sender is Player senderPlayer)
    {
        // Only handle event if the sender has less than 50% health
        if (senderPlayer.Health < senderPlayer.MaxHealth / 2)
        {
            Debug.Log("Player with less than 50% health triggered an event!");
        }
    }
}
```

The first example uses the `TryGetSenderGameObject` method provided by the BaseEvent class. This method attempts to retrieve the GameObject of the sender, whether the sender is a GameObject itself, or a component derived from a GameObject (such as a MonoBehaviour). This makes it easy to filter events based on GameObject properties like its layer.

In the second example, the sender is a `Player` and the event is only handled if the player's health is below 50%.


## Unsubscribing

After subscribing to events, there may come a time when you no longer want to listen for those events. In that case, you would need to unsubscribe. See the [Unsubscribing](https://github.com/kennethdevelops/EventManagerDocs/wiki/Unsubscribing-from-Events) page for details on how to do this.
