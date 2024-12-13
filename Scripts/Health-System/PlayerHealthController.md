# PlayerHealhtController.cs
The **PlayerHealhtController** class inherits from the [HealthSystemBase](HealthSystemBase.md).

## Variables
| name              | type                                      | default value  | description |
| ----------------- | ----------------------------------------- | -------------- | ----------- |
| _deathController  | `` [SerializedField] private UnityEvent`` | (Inspector)    | The function that happens when the player dies.      |
| _healhtDisplay    | `` [SerializedField] private TMP_Text ``  | (Inspector)    | The text component from the [TextMeshPro][unity_textmeshpro] package.   |
| maxHealth         | `` public int ``                          | `` 1 ``        | The max amount of health the character can have.      |
| startHealth       | `` public int ``                          | `` 1 ``        | The amount of health the character spawns with.   |
| currentHealth     | `` public int ``                          | (Internal)     | The current amount of health the character has while runtime.   |
| damageCategory    | `` public DamageCategories ``             | (Inspector)    | The damage category of the character. Of the type [DamageCaterories](DamageCategories.md)   |

## Methods
### Die()
The ``Die()`` method is of the type `` public override void `` and gets called when the character`s health reaches zero or below. If the player character dies the ``_deathController`` gets invoked. 

### UpdateHealthDisplay()
The ``UpdateHealthDisplay()`` method is of the type `` private void `` and gets called in the [Update][unity_update] function to keep the players health updated.

[unity_textmeshpro]: https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.2/manual/index.html "TextMeshPro Documentation"
[unity_update]: https://docs.unity3d.com/6000.0/Documentation/ScriptReference/MonoBehaviour.Update.html "Update Documentation"