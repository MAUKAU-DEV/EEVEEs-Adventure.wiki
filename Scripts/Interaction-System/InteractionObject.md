# InteractionObject.cs
The **InteractionObject.cs** is the base class for the interaction system.
its an abstract class that inherits from the [Monobehaviour class][unity_monobehaviour].

## Variables
| name          | type                      | value          | description |
| ------------- | ------------------------- | -------------- | ----------- |
| _tagCheck     | `` public string ``       | `` "Player" `` | The name of the tag that triggers the collider.      |
| _actionEvent  | `` public UnityEvent ``   | (Inspector)    | The action that gets triggered by the interaction.   |

## Methods
### TriggerAction()
TriggerAction is of the type `` public abstract void ``. 
Its the function that manages the [UnityEvent][unity_unityevent] and invokes it on trigger. 

[unity_monobehaviour]: https://docs.unity3d.com/6000.0/Documentation/ScriptReference/MonoBehaviour.html "Monobehaviour Documentaion"
[unity_unityevent]: https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html "UnityEvent Documentation"