# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

# Overview

> [!IMPORTANT]
> Net-predicted organic soft collisions for great game-feel and no de-syncing when running near other pawns!

Browse this Wiki using the sidebar to learn how to make use of PushPawn.

[About the Author](https://vaei.github.io/)

# Features

[List of Features Here](https://github.com/Vaei/PushPawn?tab=readme-ov-file#features)

## Difficulty Level
> [!NOTE]
> **Intermediate** :triumph: for Blueprint based projects
> <br>Blueprint only projects can use PushPawn
> <br>Must have a functional Ability System Component

> [!CAUTION]
> **Advanced** :cursing_face: for C++ users
> <br>Beginners will struggle with this considerably

## Minimum Engine Version

> [!Important]
> Supports UE5.3+
> <br>[More Information Here](https://github.com/Vaei/PushPawn/wiki/Requirements#minimum-engine-version)

# Abilities

## PushPawn_Scan
Held by the `Pushee` and used to find any nearby `Pusher`.

> [!TIP]
> Make sure to change the TraceChannel at minimum!

## PushPawn_Action
Held by the `Pusher` and is given via `GiveAbility` to the `Pushee` to apply a force to them and maybe more.

> [!TIP]
> Different Pushers can have their own versions of this ability
> <br>There are [many ways](https://github.com/Vaei/PushPawn/wiki/Custom-Action-Functionality) this can be implemented

> [!NOTE]
> This is where you define what actually happens
> <br>You could play a root motion animation when pushed back instead
> <br>Or change the strength or duration of the push
> <br>Or change other settings to get the behaviour you desire

# Ability Tasks
## AbilityTask_PushPawnScan

*Activated by PushPawn_Scan*

Scans for nearby Pawns. If found, updates their Push Options. Grants the PushPawn_Action ability. Triggers the ability.

Intermittently activates a Wait Net Sync task. This re-syncs us so we don't start to de-sync, eventually severely.

## AbilityTask_PushPawnForce

Simplified lightweight non-replicating non-ticking version of `UAbilityTask_ApplyRootMotionConstantForce`

Suitable handling for PushPawn, ensures that OnFinish always calls so that the PushPawn_Action ability always calls EndAbility.

# Structure

![firefox_2024-10-27_06-23-53](https://github.com/user-attachments/assets/123a052a-396e-4544-aff3-de0a4057934c)