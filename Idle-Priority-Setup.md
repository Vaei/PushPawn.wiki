# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> The purpose of this guide is to create the type of collision system that Marvel Rivals uses
> <br>Collision only occurs when idle, and only the last moving player gets pushed

> [!NOTE]
> For accessibility this guide starts from the [Blueprint Third Person Setup](https://github.com/Vaei/PushPawn/wiki/Blueprint-Only-Project)
> <br>If working in C++ do it there instead! It is MUCH cleaner

# Bindings

Bind to `OnCharacterMovementUpdated` to cache the last time we moved with actual input (Acceleration)

> [!NOTE]
> We use acceleration instead of velocity because tracking intentional player-driven movement is more meaningful here
> <br>You're free to experiment with using velocity instead!

> [!WARNING]
> This setup only recognizes acceleration that actually resulted in velocity!

> [!TIP]
> Acceleration is net predicted unlike our actual input, so this updates the same on server and local client alike

![image](https://github.com/user-attachments/assets/63acbe03-4ed1-4b1a-b284-1522a05fc49a)

# Implementation

> [!NOTE]
> C++ users may find the use of components unfamiliar here - they are substitutes for the `IPusheeInstigator` and `IPusherTarget` interfaces

Open your derived `UPusheeComponent`

> [!TIP]
> We modify the Pushee not the Pusher here, although both could contain this logic

Override 

Override `IsPushable()` to determine if we should be pushed based on our Acceleration

> [!TIP]
> Once again, you can experiment with factoring velocity here also