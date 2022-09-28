## Description

With the keyboard, the player tries to move his character across a 2D surface. The system checks how to proceed, being able to move the player's character or make him collide with a solid block, make him suffer damage or even kill him.

## Actors

The only actor involved is the player, who plays the role of initiator (primary actor).

## Pre-Conditions

The player needs to press a key recognized by the game.

## Post-Conditions

The player character is moved to the desired position.

## Complete Flow

1. The player presses one or more keys: `W`, `A`, `S` and/or `D`.

2. The system checks if there are collisions with obstacles, objects or enemies.

   1. In the event of a collision with a wall, obstacle, or object, the player character is not moved and a collision sound is played. Use case closed.

   2. In case of collision with an enemy attack, the player character takes an amount of damage.

      1. If the damage taken is greater than the amount of health remaining, the player character dies. Use case closed.

      2. If the damage taken is less than the amount of health remaining, the player character becomes unable to take damage again for a short time. Use case closed.

   3. In case of collision with a hole, the player character cannot go through it. Use case closed.

3. If there are no collisions, the player character is moved to the desired position. Use case closed.
