# EventDispatcher in Unity

## Overview

The **EventDispatcher** is not a component by itself but a series of components generated manually through `Tools/KennethDevelops/Generate Dispatchers Menu`. These components are automatically created for every class derived from `BaseEvent` that you have defined in your project.

![Unity menu path to generate the EventDispatcher components](https://github.com/kennethdevelops/EventManagerDocs/assets/114253296/4309cb6a-be84-4aa9-8ef7-2cd792897d32)

**Note**: Each class derived from `BaseEvent` needs to have the `[Serializable]` attribute, and all its public fields should be serializable for this to work, like this:

```csharp
[Serializable]
public class OnMatchStarted : BaseEvent<OnMatchStarted> { }
```

## How to Generate Event Dispatchers

1. Go to `Tools/KennethDevelops/Generate Dispatchers Menu` in the Unity editor.
2. Click on the `Generate Dispatchers` button.
3. Unity will create an `EventDispatcher` for each `BaseEvent` derived class in your project.

![image](https://github.com/kennethdevelops/EventManagerDocs/assets/114253296/312b07b1-6f9f-4df1-b6c1-1225d8d60dfc)

## eventData Field

Each generated `EventDispatcher` component will have a public field called `eventData`. This field contains all the data for the event and can be edited through the Unity Inspector. The data must be serializable by Unity, including but not limited to types like `string`, `int`, `float`, `bool`, `Vector3`, `Quaternion`, etc. Custom classes with the [Serializable] attribute can be used as well.

![image](https://github.com/kennethdevelops/EventManagerDocs/assets/114253296/0352a2c7-0e85-40c2-bc8b-a42b5c34d92a)

## Dispatch Method

Each `EventDispatcher` has a button called `Dispatch` which becomes enabled only in play mode. Clicking this button will manually trigger the event with the current `eventData`. This is particularly useful for debugging purposes. 

![Dispatch button](https://github.com/kennethdevelops/EventManagerDocs/assets/114253296/464f40b2-dd43-4643-8dcf-18e53080066e)

To programmatically dispatch the event, you can call the `Dispatch()` method from another script.

## Further Reading

For more advanced scenarios where you might want to execute methods conditionally based on various triggers, consider using [`DevUtils' ExecuteOn`](https://github.com/kennethdevelops/DevUtilsDocs/wiki/ExecuteOn).

## Reminder

All classes in the Event Manager plugin are open-source and can be extended and edited by anyone.
