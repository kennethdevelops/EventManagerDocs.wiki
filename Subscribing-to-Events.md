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

## Unsubscribing

After subscribing to events, there may come a time when you no longer want to listen for those events. In that case, you would need to unsubscribe. See the [Unsubscribing](link-to-unsubscribing-page) page for details on how to do this.
