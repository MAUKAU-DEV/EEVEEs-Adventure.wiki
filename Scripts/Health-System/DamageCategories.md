# DamageCategories.cs

Damage Categories is of the type `` ENUM `` and contains the different types of damage that the characters can get.

## Categories:
### ALL
This category contains all characters and will trigger damage even when the character has another category selected.

### PLAYER
This category is only for the player and will damage only him. 

### NPCS
The npcs category will only effect npc charaters not the [enemy](#enemies) characters.

### ENEMIES
The enemies category will only effect npc characters that can damage/kill the player and will be called "ENEMY". 