# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> The purpose of this guide is to create the type of collision system that Marvel Rivals uses
> <br>Collision only occurs when idle, and only the last moving player gets pushed

> [!NOTE]
> This guide starts from the [Blueprint Third Person Setup](https://github.com/Vaei/PushPawn/wiki/Blueprint-Only-Project)

> [!TIP]
> This implementation exists in the PushPawn demo content if you want to test it or copy it
> <br>Enable `UseIdlePrioritySystem` on `BP_PushPawnDemoCharacter` to test the system

# Bindings

> [!NOTE]
> We use acceleration instead of velocity because tracking intentional player-driven movement is more meaningful here
> <br>You're free to experiment with using velocity instead!

> [!WARNING]
> This setup only recognizes acceleration that actually resulted in velocity!

> [!TIP]
> Acceleration is net predicted unlike our actual input, so this updates the same on server and local client alike

Optionally add `UseIdlePrioritySystem` bool toggle but don't forget to set it to `true` for testing!

Add `LastMoveTime` float to track when we last moved. Replicate it to `Simulated Only`.

![UnrealEditor-Win64-DebugGame_2025-03-19_20-08-42](https://github.com/user-attachments/assets/2ce376a6-9023-4639-8328-b8b34839706c)

Bind to `OnCharacterMovementUpdated` to cache the last time we moved with actual input (Acceleration)

![image](https://github.com/user-attachments/assets/63aa1a42-1f3b-49df-a6b4-9a69645664f5)

# Implementation

> [!NOTE]
> C++ users may find the use of components unfamiliar here - they are substitutes for the `IPusheeInstigator` and `IPusherTarget` interfaces

> [!TIP]
> We modify the Pushee not the Pusher here, although either could contain this logic

## Cache Owner

Open your derived `UPusheeComponent` and override `UpdatePawnOwner()`:

![image](https://github.com/user-attachments/assets/ea733bec-fee9-49e5-9e69-8b3465b19447)

## Has Acceleration

Create a `const` `pure` function `HasAcceleration()`:

![UnrealEditor-Win64-DebugGame_2025-03-19_19-57-20](https://github.com/user-attachments/assets/61b4273e-bfe8-4d06-8e05-69ee6b9654e0)

![image](https://github.com/user-attachments/assets/06920fa1-b734-4263-b091-01d725620227)

## Prevent Push while Accelerating

Override `IsPushable()` to prevent being pushed while we have acceleration:

![image](https://github.com/user-attachments/assets/ca9d06cf-0fe2-4864-861a-edfbd2e4d31e)

> [!TIP]
> Once again, you can experiment with factoring velocity here also

## Determine Who Gets Pushed

> [!NOTE]
> We have disabled being pushed while under Acceleration, however if both Pawns are Idle then we need to determine who gets pushed
> <br>And we determine this based on who was the last to provide input (Acceleration)

> [!TIP]
> If you Play-in-Editor now you will see you can push another Pawn by running through them without getting pushed yourself

Override `CanBePushedBy()`:

![UnrealEditor-Win64-DebugGame_2025-03-19_20-10-31](https://github.com/user-attachments/assets/3c73e6f0-9d08-462e-80ba-2e0ea0903cee)

> [!NOTE]
> ***Finished!***
> <br>Play-in-Editor to test!