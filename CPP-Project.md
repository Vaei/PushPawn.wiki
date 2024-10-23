# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!WARNING]
> It is expected you have completed TODO<< SETUP

> [!IMPORTANT]
> For the purpose of this guide, the character has been renamed `AMyCharacter : public ACharacter`

## Inherit Interfaces
> [!TIP]
> This guide enables PushPawn for everything, if you want only AI character to push only Players, your Player Character would implement `IPusheeInstigator` and your AI character would implement `IPusherTarget`

```cpp
class AMyCharacter : public ACharacter
	, public IPusheeInstigator  // PUSHPAWN - Look for Pushers to push us, and apply their push ability
	, public IPusherTarget	    // PUSHPAWN - Respond to Pushees that we push, and hand them our push ability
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

Implement interfaces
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