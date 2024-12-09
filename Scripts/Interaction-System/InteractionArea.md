# InteractionArea.cs
The **InteractionArea.cs** inherits from [InteractionObject](InteractionObject.md).
And manages the backend interaction when the player walks through an area.

## Variables
| name              | type                      | value          | description |
| ----------------- | ------------------------- | -------------- | ----------- |
| _tagCheck         | `` public string ``       | `` "Player" `` | Inherited from [InteractionObject/Veriables](InteractionObject.md#variables)  |
| _actionEvent      | `` public UnityEvent ``   | (Inspector)    | Inherited from [InteractionObject/Veriables](InteractionObject.md#variables)  |
| _actionPerformed  | `` private bool ``        | `` false ``    | If the area event was triggered already.   |

## Methods
### SetCanActionPerform()
SetCanActionPerform is of the type `` public void ``. 

#### Parameters
| changedValue | `` bool `` |

**changedValue**
The changedValue is a `` bool `` that updates the `` _actionPerformed `` variable to its own value.

### GetActionPerformed()
GetActionPerformed is of the type `` public bool ``. 
It returns the `` _actionPerformed `` veriable.

[unity_monobehaviour]: https://docs.unity3d.com/6000.0/Documentation/ScriptReference/MonoBehaviour.html "Monobehaviour Documentaion"
[unity_unityevent]: https://docs.unity3d.com/ScriptReference/Events.UnityEvent.html "UnityEvent Documentation"