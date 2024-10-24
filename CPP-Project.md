# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> It is expected you have completed [Setup New Project](https://github.com/Vaei/PushPawn/wiki/Setup-New-Project) and [PushPawn Setup](https://github.com/Vaei/PushPawn/wiki/PushPawn-Setup)

> [!NOTE]
> For the purpose of this guide, the character is `AMyCharacter : public ACharacter`

# C++ Setup

## Build.cs
Add "PushPawn" to your `PrivateDependencyModuleNames` or `PublicDependencyModuleNames`.

Private is sufficient for the purpose of this tutorial, but if you want to extend your own abilities then you'll want public.

## Inherit Interfaces
> [!TIP]
> This guide enables PushPawn for everything
> <br>If you want only AI character to push only Players, your Player Character implements `IPusheeInstigator` and your AI character implements `IPusherTarget`

```cpp
class AMyCharacter : public ACharacter
	, public IPusheeInstigator  // PUSHPAWN - Look for Pushers to push us, and apply their push ability
	, public IPusherTarget	    // PUSHPAWN - Respond to Pushees that we push, and hand them our push ability
```

Add a property containing the ability you want to push others with:
```cpp
UPROPERTY(EditDefaultsOnly, Category=PushPawn)
TSubclassOf<UGameplayAbility> PushAbilityToGrant;
```

And a property containing the ability you want to scan for pushers with:
```cpp
UPROPERTY(EditDefaultsOnly, Category=PushPawn)
TSubclassOf<UGameplayAbility> PushPawnScanAbility;
```
In the constructor, default to the C++ ability:
```cpp
AMyCharacter::AMyCharacter()
{
	PushAbilityToGrant = UPushPawn_Action::StaticClass();
	PushPawnScanAbility = UPushPawn_Scan::StaticClass();
        // ...
}

```
> [!TIP]
> This can later be changed to your derived ability

Example function for testing if we can be pushed, or push. Most projects will implement this in some manner:
```cpp
bool IsDead() const { return false; }
```
If you want to be able to pause scanning at any time, add the delegate and helper function:
```cpp
UFUNCTION(BlueprintCallable, Category=PushPawn)
void PausePushPawnScan(bool bPause)
{
	// Pause scanning for performance optimization
	// Relevant Wiki: https://github.com/Vaei/PushPawn/wiki/Performance#large-character-counts
	OnPushPawnScanPaused.ExecuteIfBound(bPause);
}
FOnPushPawnScanPaused OnPushPawnScanPaused;
```

Implement interfaces:
```cpp
/* IPusheeInstigator Interface */
virtual bool IsPushable() const override { return !IsPendingKillPending() && !IsDead(); }
virtual bool CanBePushedBy(const AActor* PusherActor) const override { return /* !PusherCharacter->IsDead() */ true; }
virtual FVector GetPusheeAcceleration() const override;
virtual FVector GetPusheeVelocity() const override { return GetVelocity(); }
virtual bool IsPusheeMovingOnGround() const override;
virtual FCollisionShape GetPusheeCollisionShape() const override;
virtual FOnPushPawnScanPaused* GetPushPawnScanPausedDelegate() override { return &OnPushPawnScanPaused; }
/* ~IPusheeInstigator Interface */

/* IPusherTarget Interface */
virtual void GatherPushOptions(const FPushQuery& PushQuery, FPushOptionBuilder& OptionBuilder) override;
virtual void CustomizePushEventData(const FGameplayTag& PushEventTag, FGameplayEventData& InOutEventData) override {}
virtual bool IsPushCapable() const override { return !IsPendingKillPending() && !IsDead(); }
virtual bool CanPushPawn(const AActor* PusheeActor) const override { return /* !PusheeCharacter->IsDead() */ true; }
/* ~IPusherTarget Interface */
```

Define remaining functions:
```cpp
FVector AMyCharacter::GetPusheeAcceleration() const
{
	return GetCharacterMovement() ? GetCharacterMovement()->GetCurrentAcceleration() : FVector::ZeroVector;
}

bool AMyCharacter::IsPusheeMovingOnGround() const
{
	return GetCharacterMovement() ? GetCharacterMovement()->IsMovingOnGround() : false;
}

FCollisionShape AMyCharacter::GetPusheeCollisionShape() const
{
	return UPushStatics::GetDefaultPusheeCollisionShape(this, EPushCollisionType::Capsule, GetRootComponent());
}

void AMyCharacter::GatherPushOptions(const FPushQuery& PushQuery, FPushOptionBuilder& OptionBuilder)
{
	UPushStatics::GatherPushOptions(PushAbilityToGrant, this, PushQuery, OptionBuilder);
}
```

That completes the C++ side. Compile and open the editor.