## Description

With the keyboard, the player tries to pause the game by pressing a button. Pressing it again unpause the game.

## Actors

The only actor involved is the player, who plays the role of initiator (primary actor).

## Pre-Conditions

The player needs to press a key recognized by the game.

## Post-Conditions

Pause screen is either displayed or dismissed.

## Complete Flow

1. The player presses `ENTER`.

2. The system checks if the game is paused.

   1. If the game is already paused, the pause screen will be dismissed and everything will continue to work normally. Use case closed.

3. If the game is not paused, everything will stop, including the animations and the background music, and a message saying "PAUSE" will be displayed in the center of the screen. Use case closed.