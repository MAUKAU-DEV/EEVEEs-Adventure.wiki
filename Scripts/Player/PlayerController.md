# PlayerController.cs
The **PlayerController.cs** inherits from [Monobehaviour][unity_monobehaviour], and manages the movement of the player with the input from the [InputContrull.cs](../Input/InputController.md).

## Variables
| name                  | type                                      | value         | description |
| --------------------- | ----------------------------------------- | ------------- | ----------- |
| _moveSpeed            | `` [SerializeField] private float ``      | `` 8.0f ``    | The normal movement speed. |
| _crouchSpeed          | `` [SerializeField] private float ``      | `` 4.0f ``    | The chrouch movement speed. |
| _jumpForce            | `` [SerializeField] private float ``      | `` 15.0f ``   | The amount of force that pushes the player upwards. |
| _gravity              | `` [SerializeField] private float ``      | `` 22.0f ``   | The amount of force that pushes the player downwards. Is doubled when the player is falling. |
| _isGroundedDistance   | `` [SerializeField] private float ``      | `` 1.1f ``    | The distance for the groundcheck [raycast][unity_raycast]. |
| _rigidbody            | `` [SerializeField] private Rigidbody ``  | (Inspector)   | The player objects [Rigidbody][unity_rigidbody] for physic calculations. |
| _inputController      | `` private InputController ``             | (Internal)    | Manages the input from the players devices. |
| _currentMovement      | `` private Vector3 ``                     | (Internal)    | Contains the current movement input. |

## Methods
### SideMovement()
Side movement is of type `` private void ``.
It handles the input and movement of the player to the sides. 

#### Parameters
| inputValue | `` float `` |

**inputValue**
The inputValue is a `` float `` that based on if its positive or negative changes the movement direction of the player object.

### Jump()
Jump is of the type `` private void ``.
When its called and [IsGrounded()](#IsGrounded) returns `` true `` it adds a force upwards based on `` _jumpForce ``.
Jump is subscribed to the [InputControlls.PlayerGameplay.Movement_Jump](../Input/InputController.md) Action.

#### Parameters
| ctx | `` InputAction.CallbackContext `` |

**ctx**
The ctx or [context of the inputActions][unity_inputAction-CallbackContext] is not used.

### IsGrounded()
IsGrounded is of the type `` private bool ``.

**Return**
Its returns `` true `` if a [raycast][unity_raycast] downwards with the lenght of `` _isGroundedDistance `` hits a [collider][unity_collider].

### Gravity()
Gravity is of the type `` private void ``.
It adds a constant force to push the player downward based on the `` _gravity `` variable.
If the player is falling the `` _gravity `` value gets doubled. 

[unity_monobehaviour]: https://docs.unity3d.com/6000.0/Documentation/ScriptReference/MonoBehaviour.html "Monobehaviour Documentaion"
[unity_raycast]: https://docs.unity3d.com/ScriptReference/Physics.Raycast.html "Raycast Documentation"
[unity_rigidbody]: https://docs.unity3d.com/ScriptReference/Rigidbody.html "Rigidbody Documentation"
[unity_inputAction-CallbackContext]: https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/api/UnityEngine.InputSystem.InputAction.CallbackContext.html "InputAction.CallbackContext Documentation"
[unity_collider]: https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Collider.html "Collider Documentaion"