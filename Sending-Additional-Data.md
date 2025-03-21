# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> If the available [retrievable data](https://github.com/Vaei/PushPawn/wiki/Custom-Action-Functionality#retrieving-data) is insufficient you might need to pass more information to the ability's `EventData`

> [!WARNING]
> C++ only

> [!NOTE]
> PushPawn passes data to the ability instead of calculating it inside the ability for prediction purposes

# Adding New Data

You will have an implementation for `IPusherTarget::CustomizePushEventData()` that does nothing unless you need to pass in additional data.

To preview what options you can use for passing additional data see `FGameplayEventData`

PushPawn uses these already and you should not use them:
* `EventTag`
* `Instigator`
* `Target`
* `TargetData` - its an array, you can add to this, but don't reset it

If none of the available parameters suffice for your needs then look at `FPushPawnAbilityTargetData`, and make your own version of it, and add it to `TargetData`.

> [!TIP]
> `EventMagnitude` is available if you're passing in a simple Scalar

# Retrieving New Data

If you're using the `EventData` itself you can simply grab the property from that struct.

If you're using `TargetData` with a custom type then this is how PushPawn retrieves it's own `FPushPawnAbilityTargetData`:

```cpp
// Get the target data from the event data
const FGameplayAbilityTargetData* RawData = EventData.TargetData.Get(0);
check(RawData);
const FPushPawnAbilityTargetData& PushTargetData = static_cast<const FPushPawnAbilityTargetData&>(*RawData);
```

> [!WARNING]
> Your index will not be 0, it will be 1 (unless you add more data)