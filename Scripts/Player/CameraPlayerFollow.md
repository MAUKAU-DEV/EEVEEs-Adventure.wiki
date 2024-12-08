# CameraPlayerFollow.cs
The **CameraPlayerFollow.cs** manages the camera movement based on the players input. 

## Variables
| name                      | type                                      | value                     | description |
| ------------------------- | ----------------------------------------- | ------------------------- | ----------- |
| _cameraOffset             | `` [SerializeField] private Vector3 ``    | `` 0.0f, 3.0f, -15.0f ``  | The distance of the camera to the player object. |
| _smootheTime              | `` [SerializeField] private float ``      | `` 0.1f ``                | The time it takes for the camera to align with the player objects position. |
| _playerTransform          | `` [SerializeField] private Transform ``  | (Inspector)               | The player objects [transform][unity_transform]. |
| _velocity                 | `` [SerializeField] private Vector3 ``    | `` 0.0f, 0.0f, 0.0f ``    | The velocity of the camera. |
| _currentTargetPosition    | `` [SerializeField] private Vector3 ``    | `` 0.0f, 0.0f, 0.0f ``    | The current position of the player object. |

## Methods
### FollowPlayer()
FollowPlayer if of the type `` private void ``. 
It changes the camera objects position to the player objects position with the `` _cameraOffset ``. 

[unity_transform]: https://docs.unity3d.com/ScriptReference/Transform.html "Transform Documentation"