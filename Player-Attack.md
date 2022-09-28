## Description

With the keyboard, the player tries to attack with their character in a single direction.

## Actors

The only actor involved is the player, who plays the role of initiator (primary actor). Monsters and breakable objects play the role of secondary actor.

## Pre-Conditions

The player needs to press a key recognized by the game.

## Post-Conditions

The player character attacks in the desired direction.

## Complete Flow

1. The player presses a key: `UP`, `DOWN`, `LEFT` or `RIGHT`.

2. A projectile appears in the chosen direction and will start moving in a straight line. The player's ammo will be reduced by one.

3. If the projectile collides with a monster, the monster will take damage and the projectile will be destroyed. Use case closed.

   1. If the projectile collides with a wall, it will be destroyed. Use case closed.

   2. If the projectile collides with a breakable object, it will be destroyed along with said object. Use case closed.
