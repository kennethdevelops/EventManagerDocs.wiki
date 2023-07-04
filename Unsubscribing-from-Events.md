In EventManager, there are two primary methods to unsubscribe from an event. 

## Unsubscribing a Specific Callback

The first method allows you to unsubscribe a specific callback associated with an event. This is done using the following line of code:

```csharp
EventManager.Unsubscribe<OnMyEvent>(MyEventHandler);
```

In this example, the `MyEventHandler` callback will no longer be executed when `OnMyEvent` is triggered. 

This is a useful method when you want to stop a specific response to an event, but still want to keep other responses active. For example, in a game, let's imagine that the `OnEnemyDefeated` event is subscribed to by several methods across various scripts, including `UpdateScore`, `PlayVictorySound`, and `SpawnLoot`. If we wish to stop updating the score after an enemy is defeated (perhaps because the game has ended), but still want to play the victory sound and spawn loot, we could use the `Unsubscribe` method to only remove the `UpdateScore` callback.

## Unsubscribing All Callbacks from a Subscriber

The second method allows you to unsubscribe all callbacks from a specific subscriber from an event. This is done using the following line of code:

```csharp
EventManager.Unsubscribe<OnMyEvent>(this);
```

In this example, all callbacks subscribed by `this` to the `OnMyEvent` event will no longer be executed when `OnMyEvent` is triggered.

This is particularly useful when you want to stop a GameObject from responding to an event altogether. For example, in an RPG game, if a character object has several responses to an `OnLevelUp` event (increasing stats, playing level up animation, etc.) and we want to stop all of them (perhaps because the character has been frozen by a spell), we can use this method to unsubscribe all the character's callbacks from the `OnLevelUp` event.

## Notes

- If you attempt to unsubscribe from an event you never subscribed to, or if you attempt to unsubscribe a callback or a subscriber that doesn't exist, the EventManager will not raise an error but it will log a warning. 

## Real-life Use Case

Consider a scenario in a multiplayer game where players can form teams. When a player joins a team, the player's character script might subscribe to a `OnTeamObjectiveCompleted` event with multiple callbacks, such as `UpdateScore`, `PlayVictoryAnimation`, `DisplayNotification`, etc. However, if the player decides to leave the team, it would be important to unsubscribe all these callbacks to prevent them from executing when the `OnTeamObjectiveCompleted` event is triggered. This can be achieved simply with:

```csharp
EventManager.Unsubscribe<OnTeamObjectiveCompleted>(this);
```

This line would ensure that none of the player's character callbacks respond to the `OnTeamObjectiveCompleted` event, avoiding any undesired outcomes.

