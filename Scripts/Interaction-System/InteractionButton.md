# InteractionButton.cs
The **InteractionButton.cs** inherits from [InteractionObject](InteractionObject.md).
And manages buttons or toggles the player can interact with.

## Variables
| name              | type                              | value          | description |
| ----------------- | --------------------------------- | -------------- | ----------- |
| _tagCheck         | `` public string ``               | `` "Player" `` | Inherited from [InteractionObject/Veriables](InteractionObject.md#variables)  |
| _actionEvent      | `` public UnityEvent ``           | (Inspector)    | Inherited from [InteractionObject/Veriables](InteractionObject.md#variables)  |
| _buttonToggle     | `` public bool ``                 | `` true ``     | If the button can be toggled or only be activated once.   |
| _buttonStartState | `` public bool ``                 | `` false ``    | What state the button is in.  |
| _interactPrompt   | `` public InteractionPrompt ``    | (Inspector)    | The [interaction prompt](InteractionPrompt.md) connected with the interaction button.   |
| _inputController  | `` private InputController ``     | (Inspector)    | The player inputActions from the [InputController](../Input/InputController.md)   |
| _isPlayerInside   | `` private bool ``                | `` false ``    | If the player is inside the collider.   |
| _wasUsed          | `` private bool ``                | `` true ``     | If the button was used before.   |

## Methods
### CheckIfPlayerIsInCollider()
CheckIfPlayerIsInCollider is of the type `` private void ``. 
If the button is on toggle the action event can be called as long as `` _isPlayerInside `` is `` true ``.
It the button is not on toggle then the action event can only be called once.