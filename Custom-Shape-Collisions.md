# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

![UnrealEditor-Win64-DebugGame_2024-10-22_17-46-56](https://github.com/user-attachments/assets/0f8f142e-1642-4e9c-98c1-9fafafa77997)

> [!IMPORTANT]
> This covers any use-case where a separate shape is used instead of the root component
> <br>Horizontal capsule or Box collisions for characters will be the most common use-case
> <br>Supports spheres and non-character Pawns too

> [!NOTE]
> This guide assumes you already have PushPawn setup and fully functional

> [!TIP]
> Available to **C++** and **Blueprint**

# Add a Collider

Start by adding the shape component you wish to use to your Pawn:
* BoxComponent
* CapsuleComponent
* SphereComponent

This should generally be parented under your root component. For the sake of this guide, it is a `UBoxComponent` named `PushPawnBox`.

> [!IMPORTANT]
> Change your root `CapsuleComponent` to **ignore** `PushPawn`
> <br><br>![UnrealEditor-Win64-DebugGame_2024-10-22_17-12-23](https://github.com/user-attachments/assets/4ec4eba1-a10a-4f4f-9fc8-93234e191ee5)

> [!IMPORTANT]
> Change your `PushPawnBox` to **block** `PushPawn` and **ignore** all other channels
> <br><br>![UnrealEditor-Win64-DebugGame_2024-10-22_17-14-08](https://github.com/user-attachments/assets/0671aa14-da1e-4648-baef-c9da65d5a40e)

> [!NOTE]
> It may be appropriate to set the `PushPawnBox` `ObjectType` to `Pawn`, but it does not matter

> [!TIP]
> Creating collision profiles may be cleaner than directly changing the blueprint

# Pushee
> [!TIP]
> Skip this if not implementing `IPusheeInstigator` on this Pawn, i.e. it may be a `IPusheeTarget` only


# Extend C++ Support for Blueprint

> [!NOTE]
> If you are using a C++ only project, you may find it worthwhile to make a function blueprint can override
> <br>This is entirely optional

Add the following helper function and blueprint function:
```cpp
UFUNCTION(BlueprintPure, BlueprintImplementableEvent, Category=PushPawn, meta=(DisplayName="Get Pushee Collision Shape"))
FPushPawnCollisionShapeHelper K2_GetPusheeCollisionShape() const;

UFUNCTION(BlueprintPure, Category=PushPawn, meta=(DisplayName="Get Default Pushee Collision Shape"))
FPushPawnCollisionShapeHelper K2_GetDefaultPusheeCollisionShape(EPushCollisionType OptionalShapeType = EPushCollisionType::None, USceneComponent* OptionalComponent = nullptr) const;
```

Update the function definition to return it:
```cpp
FCollisionShape AMyCharacter::GetPusheeCollisionShape() const
{
	return K2_GetPusheeCollisionShape().ToCollisionShape();
}
```

Implement the helper function:
```cpp
FPushPawnCollisionShapeHelper AMyCharacter::K2_GetDefaultPusheeCollisionShape(EPushCollisionType OptionalShapeType,
	USceneComponent* OptionalComponent) const
{
	FCollisionShape Shape = UPushStatics::GetDefaultPusheeCollisionShape(this, OptionalShapeType, OptionalComponent);
	return FPushPawnCollisionShapeHelper { Shape };
}
```

## C++
> [!TIP]
> If you completed "Extend C++ Support for Blueprint" then go to "C++ with Blueprint Support"
Override `GetPusheeCollisionShape`:
```cpp
FCollisionShape AMyCharacter::GetPusheeCollisionShape() const
{
	return UPushStatics::GetDefaultPusheeCollisionShape(this, EPushCollisionType::Box, PushPawnBox);
}
```

## C++ with Blueprint Support
> [!TIP]
> For this section, you should have completed "Extend C++ Support for Blueprint"

Override `Get Pushee Collision Shape`

![UnrealEditor-Win64-DebugGame_2024-10-24_17-12-04](https://github.com/user-attachments/assets/8ae41770-c0f7-4379-b06c-17170e93f25f)

> [!TIP]
> Specifying the `OptionalBoxShape` is a performance boost, because it doesn't need to check the type

> [!CAUTION]
> Specifying the wrong `OptionalShapeType` will crash the engine
> <br>This is intentional, and not a bug

## Blueprint
In your `UPusheeComponentHelper` Blueprint, override `Update Pawn Owner` and cache your character

![UnrealEditor-Win64-DebugGame_2024-10-22_16-50-23](https://github.com/user-attachments/assets/2323ec59-a3db-4411-8947-c40c6bb75028)

Override `GetPusheeCollisionShape`:
![UnrealEditor-Win64-DebugGame_2024-10-22_17-55-54](https://github.com/user-attachments/assets/70328722-b893-4f8b-adb0-803497f160ee)

**You're all done!**

# Testing
You can use `p.PushPawn.Scan.Debug.Draw 1` console command to draw the shape used to scan.

> [!WARNING]
> If your scan shape does not match the box shape it is probably because PusheeRadiusScalar on your scan ability is not 1.0