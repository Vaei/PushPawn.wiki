# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> The ultimate goal of this guide is to leave you with a ThirdPersonTemplate that is GAS ready
> <br>If you have a project with GAS functional you don't need to do this
> <br>PushPawn will not be relevant during this guide, we will only establish the prerequisites

> [!TIP]
> This guide truly starts from square zero, as if you haven't even made a project yet
> <br>Feel free to skip ahead as needed
> <br>You can also download the included [Example Project](https://github.com/Vaei/PushPawn/wiki/Example-Projects) which will have everything setup for you

> [!CAUTION]
> Unreal Engine **5.2** and earlier require C++ to call `UAbilitySystemGlobals::Get().InitGlobalData()`
> <br>This means you either need a plugin that performs this for you in your blueprint only project
> <br>Or, you will need to make a C++ project
> <br>From **5.3** onwards, this is done for you by the engine itself

> [!WARNING]
> If you are a blueprint only user and are using a plugin for GAS support then you might already be ready

# C++ vs Blueprint

> [!IMPORTANT]
> PushPawn is a very active system, running in a blueprint virtual machine is expensive
> <br>Blueprint vs C++ should be a question of your capability when making the choice

> [!TIP]
> Always use C++ if you are capable of doing so

# Create Third Person Template

Create a Third Person Template.

> [!NOTE]
> For the purpose of this guide, the character is `AMyCharacter : public ACharacter`

# Init Ability System
> [!WARNING]
> Unreal Engine **5.2** and earlier _only_
> <br>**5.3+** should skip this step

> [!TIP]
> If using BP you cannot do this
> <br>A plugin such as [GASCompanion](https://www.fab.com/listings/72e2bc50-658e-43cd-bd40-535f46d2f113) is likely required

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





















TODO - Nuke this
## THIS EXISTS FOR LEGACY PURPOSES ONLY AND WILL BE REPLACED


## How to Use
_This how to was written from the viewpoint of a brand new 5.2 "Third Person" template. Many of these steps may be unnecessary for your project, this is for the purpose of documenting the entire process without leaving anything out._

_These instructions are based on 1.0.0 but should be similar for 2.0.0_

### Create New Project
1. Launch Unreal 5.2 and create C++ Third Person template named `PushPawnProject`
1. Close the editor and IDE

### Install Plugin
1. Create a "Plugins" folder in the project root folder
1. Clone using `git clone https://github.com/Vaei/PushPawn.git`.
  * Due to the use of Git LFS, do NOT download a zip or your content will be missing. You must clone!
1. Delete project Binaries & Intermediate folder
1. Right click .uproject and `Generate Visual Studio project files`
1. Open it in your IDE
1. Add `PushPawn` to your .uproject plugins and enable it
1. Add `PushPawn` to your .build.cs `PublicDependencyModuleNames`
1. Compile and launch the editor

### Collision Setup
1. Change `Pawn` profile and `CharacterMesh` profile to ignore `ECC_Camera`
  * Gets in the way when testing
1. Add trace channel `PushPawn` and set Default Response to `Ignore`
1. Change `Pawn` profile to block `PushPawn` and ignore `Pawn`

### Testing Settings
1. Open Editor Preferences and select `Level Editor` -> `Play`
1. Change `Play Net Mode` to `Play As Client`
1. Enable `Enable Network Emulation`
1. Set `Minimum Latency` to `90` and `Maximum Latency` to `110` for both `Incoming Traffic` and `Outgoing Traffic`
  * This ensures real-world networking conditions with considerable latency of over 200ms
1. Open `BP_ThirdPersonCharacter` and `Event BeginPlay` -> `Is Locally Controlled` -> `Execute Console Command` -> `p.netshowcorrections 1`
  * Any time your character de-syncs, it will draw red/green capsules representing the correction, we now know if this plugin can de-sync us or not and how it handles de-sync when it should occur

### AI Setup
1. Duplicate `BP_ThirdPersonCharacter` and name it `BP_ThirdPersonBot`
1. Change it's MaxWalkSpeed to 100cm/s for easier testing
1. Add a `Nav Mesh Bounds Volume` to the level
1. Press "P" to visualize
1. Scale the volume to fill the level
1. Delete the `Is Locally Controlled` and `Execute Console Command`
1. `Begin Play` -> `Switch Has Authority` -> `Authority` -> `AI MoveTo` -> (`Destination`) -> `GetRandomReachablePointInRadius` -> Set `Origin` to center of scene roughly & `Radius` to `3000`
1. Connect both `On Success` and `On Fail` to the same `AI MoveTo` node resulting in an infinite execution

The AI now runs around the level when simulating.

### AbilitySystem
1. Close Editor
1. Add `GameplayAbilities` to Build.cs `PrivateDependencyModuleNames`
1. Extend `IAbilitySystemInterface` from `PushPawnProjectCharacter`
  * This is confirmed working with `UAbilitySystemComponent` on `APlayerState`
1. Add `UAbilitySystemComponent* AbilitySystemComponent` to `PushPawnProjectCharacter`
  * `AbilitySystemComponent = ObjectInitializer.CreateDefaultSubobject<UAbilitySystemComponent>(this, TEXT("AbilitySystemComponent"));`
  * `AbilitySystemComponent->SetIsReplicated(true);`
  * `AbilitySystemComponent->SetReplicationMode(EGameplayEffectReplicationMode::Mixed);`
1. Override `virtual UAbilitySystemComponent* GetAbilitySystemComponent() const override;` to return `AbilitySystemComponent`
1. Create `PushPawnAssetManager` derived from `UAssetManager`
1. Override `virtual void StartInitialLoading() override;` and call `UAbilitySystemGlobals::Get().InitGlobalData();`

### PushPawn
1. Extend `PushPawnProjectCharacter` to `MyPlayerCharacter` and also `MyBotCharacter`
1. `MyBotCharacter` extend `IPusherTarget`
1. `MyPlayerCharacter` extend `IPusheeInstigator`

#### MyBotCharacter
```cpp
	UPROPERTY(EditDefaultsOnly)
	TSubclassOf<UGameplayAbility> PushAbilityToGrant;

	//~ Begin IPusherTarget Interface
	virtual void GatherPushOptions(const FPushQuery& PushQuery, FPushOptionBuilder& OptionBuilder) override
	{
		if (PushQuery.RequestingAvatar.IsValid())
		{
			FPushOption Push;
			Push.PushAbilityToGrant = PushAbilityToGrant;
			Push.PusheeActorLocation = PushQuery.RequestingAvatar->GetActorLocation();
			Push.PusheeForwardVector = GetActorForwardVector();
			Push.PusherActorLocation = GetActorLocation();
			OptionBuilder.AddPushOption(Push);
		}
	}
	virtual void CustomizePushEventData(const FGameplayTag& PushEventTag, FGameplayEventData& InOutEventData) override {}
	virtual bool CanPush(const AActor* PusheeActor) const override { return !IsPendingKillPending(); }
	//~ End IPusherTarget Interface
```

#### MyPlayerCharacter
```cpp
	//~ Begin IPusherTarget Interface
	virtual bool CanBePushed(const AActor* PusherActor) const override { return !IsPendingKillPending(); }
	//~ End IPusherTarget Interface
```

### Ability
1. Add `UPROPERTY(EditDefaultsOnly, BlueprintReadOnly) TSubclassOf<UGameplayAbility> PushScanAbilityClass;` to `AMyPlayerCharacter`
1. Override `PossessedBy` and call:
  * `AbilitySystemComponent->InitAbilityActorInfo(this, this);`
  * `AbilitySystemComponent->K2_GiveAbility(PushScanAbilityClass);`
1. Compile and launch editor

### Assignments
1. Reparent `BP_ThirdPersonCharacter` to `AMyPlayerCharacter`
1. Assign `PushScanAbilityClass` -> `GA_PushPawn_Scan`
1. Reparent `BP_ThirdPersonBot` to `AMyBotCharacter`
1. Assign `PushAbilityToGrant` -> `GA_PushPawn_Action`
1. Open `GA_PushPawn_Scan` and change `TraceChannel` to `PushPawn`
  * You probably want to duplicate `GA_PushPawn_Scan` instead of modifying the original

### Asset Manager
1. Open Project Settings and change `Asset Manager Class` to `PushPawnAssetManager`
1. Restart Editor

### Activate Ability
1. Open `BP_ThirdPersonCharacter` and add a `Sequence` before `Is Locally Controlled`
1. `Sequence` -> `1` -> `Delay 2.0` -> `Try Activate Ability by Class` -> `Push Scan Ability Class`
  * No sane game uses a `Delay` node to ensure initialization, this is only for testing, if the PIE initialization takes too long this will never activate

### Optional
Duplicate the gameplay ability from the content folder to your project and extend as required. If you don't need to extend it, no need to do this step.

Any character that can be pushed must implement the IPusheeTarget interface (C++ only)
Any character that can do the pushing must implement the IPusherTarget interface (C++ only)

In `GA_Push_Action`, assign a trace channel. You probably do not want to leave this as `ECC_Visibility`, but instead setup a channel that only valid Pushers will block.
