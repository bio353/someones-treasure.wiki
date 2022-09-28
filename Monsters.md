## Description

The player character, after being spotted by a monster, is chased by it. If the monster succeeds, it will try to attack the player character. The player can control their character to attack the enemy with ranged attacks and/or escape from enemy attacks.

## Actors

The role of primary actor is being played by a generic monster, and the secondary actor is the player, who controls their character.

## Pre-Conditions

A monster spots the player character.

## Post-Conditions

The monster will attack the player character, who will die after taking too much damage.

## Complete Flow

1. A monster checks if the player character is in its sight.

   1. If the player character is not in sight, the monster will remain in place until the player character is seen again. Use case closed.

2. As soon as the player character is seen, the monster will start moving towards them.

   1. If the player moves their character too far from the monster, it will remain in place until the player character is seen again. Use case closed.

   2. If the player attacks and deal enough damage, the monster will die. Use case closed.

3. Once the player character is in attack range, the monster will try to perform an attack.

4. If the attack succeeds, the player character takes damage.

   5. If the player character dies, the game over screen will be displayed and the game must be restarted. Use case closed.

5. The monster will repeat the process until they die, the player character dies or it's s no longer in sight. Use case closed.
