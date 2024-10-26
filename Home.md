# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

# Game Flow

![firefox_2024-10-26_21-50-35](https://github.com/user-attachments/assets/a23c3855-7c75-47d1-b56c-2af0d89150f9)

# Terminology
> [!IMPORTANT]
> ***Wrap your head around this first:***
> <br>`My Pawn` scans for `Other Pawns`, then `My Pawn` requests the `Other Pawn` to push away `My Pawn`

> [!TIP]
> Think of it as walking up to someone and asking them to push you! :smiling_imp:

## AICharacter
An AI controlled `ACharacter` (possesed by `AAIController`)

Typically represents an NPC.

## PlayerCharacter
A player controlled `ACharacter` (possesed by `APlayerController`)

## Pushee
This is the Pawn that is getting pushed by another Pawn. Implementing `IPusheeInstigator`.

This Pawn is the ability Instigator.

This Pawn searches for anyone who can push them (known as the Pusher). The Pusher then hands us their ability that we apply to ourselves to push us back.

This means that unique characters can have character-specific functionality with unique behaviour, instead of a single universal method for pushing back

## Pusher
This is the Pawn that is pushing the other player. Implementing `IPusherTarget`.

# Abilities

## PushPawn_Scan
Held by the Pushee and used to find nearby Pushers.

> [!TIP]
> Make sure to change the TraceChannel at minimum!

## PushPawn_Action
Held by the Pusher and is given via `GiveAbility` to the Pushee to apply a force to them.

> [!TIP]
> There are many ways this can be implemented, look at the blueprint for more information.

> [!TIP]
> Different Pushers can have their own versions of this ability.

> [!NOTE]
> This is where you define what actually happens
> <br>You could play a root motion animation when pushed back instead
> <br>Or, simply change the strength or duration of the push
> <br>Or, change other settings to get the behaviour you desire.

# Ability Tasks
## AbilityTask_PushPawnScan

*Activated by PushPawn_Scan*

Scans for nearby Pawns, updates their Push options when found, then tells PushPawn_Scan ability to triggers the PushPawn_Action ability.

Intermittently activates a Wait Net Sync task. This re-syncs us so we don't start to de-sync, eventually severely.

## AbilityTask_GrantPushAbility

Scans for nearby Pawns, queries their push options and grants the push ability that is activated after being found by the AbilityTask_PushPawnScan

## AbilityTask_PushPawnForce

Simplified lightweight non-replicating non-ticking version of `UAbilityTask_ApplyRootMotionConstantForce`

Suitable handling for PushPawn, ensures that OnFinish always calls so that the PushPawn_Action ability always calls EndAbility.