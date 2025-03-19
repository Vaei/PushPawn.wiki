# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> The goal of this guide is to leave you with a ThirdPersonTemplate that is GAS ready

# C++ vs Blueprint

> [!IMPORTANT]
> PushPawn is a very active system, running in a blueprint virtual machine is expensive
> <br>Blueprint vs C++ should be a question of your capability when making the choice

> [!TIP]
> Always use C++ if you are capable of doing so

# Create Third Person Template

Create a Third Person Template

[Install the PushPawn plugin](https://github.com/Vaei/PushPawn/wiki/How-to-Use#installation)

# Init Ability System
> [!WARNING]
> Unreal Engine **5.2** and earlier _only_
> <br>**5.3+** should skip this step

> [!TIP]
> If using BP you cannot do this - A plugin such as [GASCompanion](https://www.fab.com/listings/72e2bc50-658e-43cd-bd40-535f46d2f113) is likely required

Create an asset manager class `UMyAssetManager : public UAssetManager`

Initialize as follows:

```cpp
// MyAssetManager.h
virtual void StartInitialLoading() override;
```

```cpp
// MyAssetManager.cpp
#include "AbilitySystemGlobals.h"

void UMyAssetManager::StartInitialLoading()
{
	Super::StartInitialLoading();

	UAbilitySystemGlobals::Get().InitGlobalData();
}
```

Now compile and launch the editor. Open Project Settings.

Filter by "Asset manager" and assign `MyAssetManager` to `Asset Manager Class`

# Add Ability System Component
`UAbilitySystemComponent` (ASC) typically goes on `APlayerState` but for this minimal example we will put it on the `ACharacter`.

> [!TIP]
> If only used for Pushpawn then the Character is the appropriate owner of the ASC
> <br>Player State owner is outside the scope of this guide

Open your character blueprint and add the AbilitySystem

![UnrealEditor-Win64-DebugGame_2024-10-24_15-30-52](https://github.com/user-attachments/assets/60425e86-7f85-4b9a-86d2-b5c18f13c0e5)

> [!TIP]
> C++ users should add this in C++ and implement the `IAbilitySystemInterface`
> <br>Then override `GetAbilitySystemComponent()` to return your ASC

# Add PushPawn Trace Channel

Edit ➜ Project Settings ➜ Collision ➜ New Trace Channel...

Add PushPawn as a Trace Channel with Default Response set to `Ignore`

Modify the `Pawn` profile to `Ignore` `Pawn` and `Block` `PushPawn`

> [!WARNING]
> Do not accidentally add this as an object channel

![UnrealEditor_2025-03-19_18-19-38](https://github.com/user-attachments/assets/ef475a7b-eec8-4436-bab6-993d4ba11471)

![UnrealEditor_2025-03-19_18-21-51](https://github.com/user-attachments/assets/49b6682a-5bb3-4c2e-a962-7bfa8fa2bbf6)