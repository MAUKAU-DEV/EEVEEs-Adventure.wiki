# InteractionPrompt.cs
The **InteractionPrompt.cs** class inherits from the [Monobehaviour class][unity_monobehaviour].
It manages the display of the key prompts for the interaction system.

## Variables
| name              | type                                      | value       | description |
| ----------------- | ----------------------------------------- | ----------- | ----------- |
| _keyboardPrompt   | `` [SerializeField] private GameObject `` | (Inspector) | The [GameObject][unity_gameobject] of the Keyboard prompts sprite.  |
| _gamepadPrompt    | `` [SerializeField] private GameObject `` | (Inspector) | The [GameObject][unity_gameobject] of the Gamepad prompts sprite.   |
| _inputController  | `` private GameObject ``                  | (Internal)  | The [InputController](../Input/InputController.md) that manages the players input. |


## Methods
### deviceChange()
deviceChange is of the type `` private  void ``. 
It gets called from the `` _inputController `` on device change. 
It deactivates the other device's prompts if the player gives a input with a device.

[unity_monobehaviour]: https://docs.unity3d.com/6000.0/Documentation/ScriptReference/MonoBehaviour.html "Monobehaviour Documentaion"
[unity_gameobject]: https://docs.unity3d.com/6000.0/Documentation/ScriptReference/GameObject.html "GameObject Documentation"