# DamageBase.cs
Manages the basic damage components.

## Variables
| name          | type                                   | default value  | description |
| ------------- | -------------------------------------- | -------------- | ----------- |
| damage        | `` public int ``                       | `` 1 ``        | The amount of damage the characters get.      |
| _collider     | `` [SirelizedField] private Collider ``| (Inspector)    | The [Collider][unity_collider] that triggers the [OnTriggerEnter][unity_ontriggerenter] Event.   |
| damagesCategory | `` public DamageCategories `` | (Inspector)    | The damage category of the collider. Of the type [DamageCaterories](DamageCategories.md)   |

## Methods
### OnTriggerEnter()
The ``OnTriggerEnter()`` method is of the type ``public virtual void`` and gets called when the [Collider][unity_collider] in ``_collider`` hits another [Collider][unity_collider].
If the other collider has the type ``DamageCategories.Player``, the other object will add damage to the [PlayerHealthController](PlayerHealhtController.md). If not it will add the damage to the HealtSystem.

[unity_ontriggerenter]: https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Collider.OnTriggerEnter.html "OnTriggerEnter Documentation"
[unity_collider]: https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Collider.html "Collider Documentation"