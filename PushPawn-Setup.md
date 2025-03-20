# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Here we do the prerequisite setup to prepare for PushPawn
> <br>Ensure you have completed [Setup New Project](https://github.com/Vaei/PushPawn/wiki/Setup-New-Project)

# Trace Channel
Open Project Settings: Edit ➜ Project Settings

Navigate to: Engine ➜ Collision

Add a New Trace Channel named `PushPawn`, set the `Default Response` to `Ignore`

> [!WARNING]
> Ensure you add a `Trace Channel` and don't accidentally add an `Object Channel` instead

![UnrealEditor_2025-03-19_18-19-38](https://github.com/user-attachments/assets/5631a590-ff88-4e88-adf1-059eb8d2a94e)

Expand the `Preset` category and double click the `Pawn` preset to change settings.

Change `Pawn` to `Ignore` and change `PushPawn` to `Block`.

![UnrealEditor_2025-03-19_18-21-51](https://github.com/user-attachments/assets/a7cdf9e3-b8a8-4800-92f2-5c61dc308dc6)

> [!IMPORTANT]
> This setting expects all Pawns to use PushPawn
> <br>Otherwise, you may want to change these settings on the Character's Collision Capsule instead
> <br>Or, add an additional preset for them to use

# Ability Creation

Create a gameplay ability derived from `GA_PushPawn_Scan`

For this guide we will call it `GA_DemoPushPawn_Scan`

![image](https://github.com/user-attachments/assets/68f21341-9969-44e4-b707-fbf80bc9fa64)

Set the `TraceChannel` to `PushPawn`

![image](https://github.com/user-attachments/assets/bb60607f-ae35-475d-a041-1ac6cba90cd4)