# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> The best way to learn how to produce custom push actions is to look at the included `_BP` actions

> [!CAUTION]
> You can create custom push actions in both BP and C++ however for performance reasons C++ is highly recommended

> [!TIP]
> The blueprint version is identical in terms of functionality and is a great preview for how to extract data and work with it!
> <br>It also provides examples of functionality you can add such as playing a push montage, or a get pushed montage

# Context

For the data you work with to be properly predicted it needs to be sent as a payload. Retrieving the data from within the ability is not predicted and can result in de-sync.

# Retrieving Data

These are the available nodes for extracting event data into usable properties:

![image](https://github.com/user-attachments/assets/507de585-8e74-41c4-afde-80b7c433b260)

And these are available nodes for processing data based on PushPawn's intended design:

![UnrealEditor-Win64-DebugGame_2025-03-22_17-53-07](https://github.com/user-attachments/assets/4f9ac68b-16ed-4e81-9f36-5317d2ddbca4)

## Example

![image](https://github.com/user-attachments/assets/6de8bb7d-24b9-4302-b3e2-d0a6e742472a)

# Cached Data
When inheriting any of the existing Push Actions you can generally use the data already cached by the parent provided you call Super (the parent function).

![UnrealEditor_2025-03-21_17-08-01](https://github.com/user-attachments/assets/02ba7245-f439-4ea7-a400-2a8ad5ec97ea)

> [!TIP]
> Same is true with the C++ Abilities

# Functionality

> [!IMPORTANT]
> These are shown based on Blueprint implementation for ease of viewing but C++ is recommended for implementation

## Push Force

This force is responsible for the soft collision feel, where other characters feel spongy to walk into. You can modify, replace, or remove this to your heart's content.

![image](https://github.com/user-attachments/assets/d5c9d033-eacd-4de2-800d-a5ba12e7b558)

## Root Motion Pushed Montage

We could use a root motion montage to replace the push force altogether for an entirely different collision system!

![UnrealEditor-Win64-DebugGame_2025-03-22_17-56-04](https://github.com/user-attachments/assets/f3be0d18-17b8-4c9d-989d-0123cc1ca730)

> [!TIP]
> If you want a simple cosmetic montage that doesn't drive the movement, or you want the pusher to play a cosmetic montage, [see this section on Push Animations instead](https://github.com/Vaei/PushPawn/wiki/Push-Animations)