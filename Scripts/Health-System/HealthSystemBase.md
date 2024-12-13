# HealthSystemBase.cs
The **HealthSystemBase** class is `` abstract ``. 
And manages the health of the characters.

## Variables
| name          | type                          | default value  | description |
| ------------- | ----------------------------- | -------------- | ----------- |
| maxHealth     | `` public int ``              | `` 1 ``        | The max amount of health the character can have.      |
| startHealth   | `` public int ``              | `` 1 ``        | The amount of health the character spawns with.   |
| currentHealth | `` public int ``              | (Internal)     | The current amount of health the character has while runtime.   |
| damageCategory| `` public DamageCategories `` | (Inspector)    | The damage category of the character. Of the type [DamageCaterories](DamageCategories.md)   |

## Methods
### Die()
The ``Die()`` method is of the type `` virtual void `` and gets called when the character`s health reaches zero or below.

### AddDamage()
The method ``AddDamage()`` is of the type `` virtual bool `` and removes the health given by the parameter ``damage`` of type `` int ``. If the character reaches a `` currentHealth `` of zero or below it returns ``true`` if the ``currentHealth`` is above zero it returns `` false ``.

### AddHealth()
The method ``AddDamage()`` is of the type `` virtual int`` and adds the health given by the parameter ``newHealth`` of type `` int ``. It returns the ``currentHealht`` of the character after the `` newHealth`` was added. If the ``newHealth`` plus the ``currentHealth`` is more than the ``maxHealth`` then ``maxHealth`` is returned and the ``currentHealth`` gets set to ``maxHealht``. 