The `EventListener` is a powerful Unity component that allows you to subscribe to specific events in the Event Manager system directly from the Unity Inspector. This component can be attached to any GameObject and eliminates the need for writing extra scripts for simple actions triggered by events. 

## Overview

The `EventListener` subscribes to a specific event derived from the `BaseEvent` abstract class during its `OnEnable()` method. When the event is triggered, a UnityEvent is called, allowing you to execute methods or change values directly from the Unity Inspector.

**Note**: Each `EventListener` can only subscribe to one event. If you wish to subscribe to multiple events, simply add multiple `EventListener` components to your GameObject.

**Note**: All classes in the Event Manager plugin are open source and can be modified or extended as needed.

## How to Use

### Step 1: Add the EventListener Component

Attach the `EventListener` component to a GameObject from the Unity Inspector.

(Placeholder for Image 1: Showing how to add `EventListener` component)

### Step 2: Choose an Event to Subscribe

Select an event derived from the `BaseEvent` abstract class in the Event Manager system.

(Placeholder for Image 2: Showing the dropdown menu for selecting an event)

### Step 3: Set the Priority

Set the callback priority for this `EventListener`. Lower values get called before higher values. Default priority is 100.

(Placeholder for Image 3: Showing where to set priority)

### Step 4: Attach UnityEvent Actions

In the Unity Inspector, attach the methods or change the values you wish to be triggered when the event occurs.

(Placeholder for Image 4: Showing UnityEvent attachment)

## Use Cases

### Game Over Actions

Suppose you want to disable a group of enemies and display a "Game Over" UI panel when the player's health reaches zero. You could set up an `EventListener` to listen for a `GameOverEvent`, and then attach methods to disable the enemies and display the UI panel.

### Timed Power-ups

Imagine your game has a power-up that lasts for a limited amount of time. You could use an `EventListener` to listen for a `PowerUpExpiredEvent` and revert the player's stats when the event is triggered.

## Unsubscribing from Events

The `EventListener` automatically unsubscribes from its event during its `OnDisable()` method. You can disable the GameObject or the `EventListener` component itself to unsubscribe.

(Placeholder for Image 5: Showing how to disable the `EventListener` component)

