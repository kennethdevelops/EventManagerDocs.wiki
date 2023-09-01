The `EventListener` is a powerful Unity component that allows you to subscribe to specific events in the Event Manager system directly from the Unity Inspector. This component can be attached to any GameObject and eliminates the need for writing extra scripts for simple actions triggered by events. 

## Overview

The `EventListener` subscribes to a specific event derived from the `BaseEvent` abstract class during its `OnEnable()` method. When the event is triggered, a UnityEvent is called, allowing you to execute methods or change values directly from the Unity Inspector.

![Event Listener Component](https://github.com/kennethdevelops/EventManagerDocs/assets/114253296/12206808-7154-46a2-8ec7-b1acff9614ae)

**Note**: Each `EventListener` can only subscribe to one event. If you wish to subscribe to multiple events, simply add multiple `EventListener` components to your GameObject.

**Note**: All classes in the Event Manager plugin are open source and can be modified or extended as needed.

## How to Use

### Step 1: Add the EventListener Component

Attach the `EventListener` component to a GameObject from the Unity Inspector.

![how to add `EventListener` component](https://github.com/kennethdevelops/EventManagerDocs/assets/114253296/f2b3d5ec-5488-46ab-9928-e667e63ed8f3)

### Step 2: Choose an Event to Subscribe

Select an event derived from the `BaseEvent` abstract class in the Event Manager system.

![Dropdown menu for selecting an event](https://github.com/kennethdevelops/EventManagerDocs/assets/114253296/b7c9b7c3-aec3-4810-b2ae-c2e1c00aeac5)

### Step 3: Set the Priority

Set the callback priority for this `EventListener`. Lower values get called before higher values. The default priority is 100.

![Showing where to set priority](https://github.com/kennethdevelops/EventManagerDocs/assets/114253296/1ac39f79-33d6-4b9c-9141-00441662ee34)

### Step 4: Attach UnityEvent Actions

In the Unity Inspector, attach the methods or change the values you wish to be triggered when the event occurs.

![Image](https://github.com/kennethdevelops/EventManagerDocs/assets/114253296/159c2bb1-7c21-4e63-8922-27346542811a)

## Use Cases

### Game Over Actions

Suppose you want to disable a group of enemies and display a "Game Over" UI panel when the player's health reaches zero. You could set up an `EventListener` to listen for an `OnGameOver` event, and then attach methods to disable the enemies (the parent game object perhaps) and display the GameOver UI panel.

### Timed Power-ups

Imagine your game has a power-up that lasts for a limited amount of time. You could use an `EventListener` to listen for an `OnPowerUpExpired` event and revert the player's stats when the event is triggered.

## Unsubscribing from Events

The `EventListener` automatically unsubscribes from its event during its `OnDisable()` method. You can disable the GameObject or the `EventListener` component itself to unsubscribe.

