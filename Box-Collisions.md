# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

![UnrealEditor-Win64-DebugGame_2024-10-22_17-46-56](https://github.com/user-attachments/assets/0f8f142e-1642-4e9c-98c1-9fafafa77997)


> [!IMPORTANT]
> This covers any use-case where a separate shape is used instead of the root component
> <br>The most common use-case will be a character that wants box collisions, but also supports spheres and non-character Pawns
> <br>Consider using a horizontal capsule too!

> [!NOTE]
> This guide assumes you already have PushPawn setup and fully functional

> [!TIP]
> Available to **C++** and **Blueprint**

# Add a Box
Start by adding a `UBoxComponent` (or `USphereComponent`) to your Pawn. This should generally be parented under your root component. For the sake of this guide, it has been named `PushPawnBox`.

> [!NOTE]
> It may be appropriate to set the PushPawnBox ObjectType to Pawn, but it does not matter

> [!IMPORTANT]
> Change your root capsule to **ignore** PushPawn
> <br>![UnrealEditor-Win64-DebugGame_2024-10-22_17-12-23](https://github.com/user-attachments/assets/4ec4eba1-a10a-4f4f-9fc8-93234e191ee5)

> [!IMPORTANT]
> Change your PushPawnBox to **block** PushPawn and **ignore** all other channels
> <br>![UnrealEditor-Win64-DebugGame_2024-10-22_17-14-08](https://github.com/user-attachments/assets/0671aa14-da1e-4648-baef-c9da65d5a40e)

# Pushee
> [!TIP]
> Skip this if not implementing `IPusheeInstigator` on this Pawn, i.e. it may be a `IPusheeTarget` only

## C++
Override `GetPusheeCollisionShape`:
```cpp
FCollisionShape AMyCharacter::GetPusheeCollisionShape() const
{
	return UPushStatics::GetDefaultPusheeCollisionShape(this, EPushCollisionType::Box, PushPawnBox);
}
```
## BP
In your `UPusheeComponentHelper` Blueprint, override `Update Pawn Owner` and cache your character

![UnrealEditor-Win64-DebugGame_2024-10-22_16-50-23](https://github.com/user-attachments/assets/2323ec59-a3db-4411-8947-c40c6bb75028)

Override `GetPusheeCollisionShape`:
![UnrealEditor-Win64-DebugGame_2024-10-22_17-55-54](https://github.com/user-attachments/assets/70328722-b893-4f8b-adb0-803497f160ee)

**You're all done!**

# Testing
You can use `p.PushPawn.Scan.Debug.Draw 1` console command to draw the shape used to scan.

> [!WARNING]
> If your scan shape does not match the box shape it is probably because PusheeRadiusScalar on your scan ability is not 1.0