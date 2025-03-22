# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> The best way to learn how to produce custom push actions is to look at the included `_BP` actions

> [!CAUTION]
> You can create custom push actions in both BP and C++ however for performance reasons C++ is highly recommended

> [!TIP]
> The blueprint version is identical in terms of functionality and is a great preview for how to extract data and work with it!
> <br>It also provides examples of functionality you can add such as playing a push montage, or a get pushed montage

# Foreword

For the data you work with to be properly predicted it needs to be sent as a payload. Retrieving the data from within the ability is not predicted and can result in de-sync.

# Retrieving Data

These are the available nodes for extracting event data into usable properties

![UnrealEditor_2025-03-21_17-06-23](https://github.com/user-attachments/assets/a42bdd01-35f0-4818-8613-c871ec178c11)

**Example:**

![UnrealEditor_2025-03-21_17-22-51](https://github.com/user-attachments/assets/c3972883-59f3-45ec-bf7c-477c991afaf6)

# Cached Data
When inheriting any of the existing Push Actions you can generally use the data already cached by the parent provided you call Super (the parent function).

![UnrealEditor_2025-03-21_17-08-01](https://github.com/user-attachments/assets/02ba7245-f439-4ea7-a400-2a8ad5ec97ea)

# Functionality

> [!IMPORTANT]
> These are shown based on Blueprint implementation for ease of viewing but C++ is recommended for implementation

## Push Force

This force is responsible for the soft collision feel, where other characters feel spongy to walk into. You can modify, replace, or remove this to your heart's content.

![UnrealEditor_2025-03-21_17-23-51](https://github.com/user-attachments/assets/35da3560-ffe2-42d4-bf60-501fe6616adb)

## Do Push Animation

We can optionally play an animation to make the pusher actually shove us!

![UnrealEditor_2025-03-21_17-26-00](https://github.com/user-attachments/assets/f88ecb6a-4a4d-480d-a93f-a13861b5f4e4)

## Get Pushed Animation

We could have an animation that reacts to getting pushed - or we could use a root motion montage to replace the push force altogether for an entirely different collision system!

![UnrealEditor_2025-03-21_17-27-00](https://github.com/user-attachments/assets/9b96b0a3-a5ed-4263-975f-df2283a0b4f5)

# Additional Functionality

## Procedural Hit Reaction

TODO

## Text Reaction

TODO