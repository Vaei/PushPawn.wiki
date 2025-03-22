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

> [!TIP]
> `EventMagnitude` is available if you're passing in a simple scalar

PushPawn uses these already and you should not use them:
* `EventTag`
* `Instigator`
* `Target`

# Adding New Target Data

If none of the available parameters suffice for your needs then look at `FPushPawnAbilityTargetData`, and make your own version of it, and add it to `TargetData`. Be sure to read the information below about retrieving target data.

# Retrieving New Data

If you're using the `EventData` itself you can simply grab the property from that struct.

# Retrieving New Target Data

> [!CAUTION]
> The length of target data consumed by PushPawn is not always 1!
> <br>PushPawn sends additional strength target data only when required (i.e. not scaling by 1.0)

If you're using `TargetData` with a custom type then this is how PushPawn retrieves it's own `FPushPawnAbilityTargetData`:

```cpp
// Get the target data from the event data
const FGameplayAbilityTargetData* RawData = EventData.TargetData.Get(0);
check(RawData);
const FPushPawnAbilityTargetData& PushTargetData = static_cast<const FPushPawnAbilityTargetData&>(*RawData);
```

> [!WARNING]
> Your index will not be 0 ( `Get(0)` )

If you send target data that is always sent, you can retrieve your target data by counting backwards: `EventData.TargetData.Get(Event.TargetData.Num() - 1);`

The only time it becomes difficult is if you also conditionally add target data the same way PushPawn does with `FPushPawnAbilityStrengthTargetData` **and** you are utilizing PushPawn's runtime strength functionality.

> [!TIP]
> If you never return anything than `1.0` from `GetPusheeStrengthScalar()` or `GetPusherStrengthScalar()` and never return `true` from `GetPusheeStrengthOverride()` or `GetPusherStrengthOverride()` then PushPawn will never conditionally add the Strength data and the length will always be 1

In this case you will need to send an additional byte: `uint8 NumCustomTargetData` and use that to work out how far to count backwards, and what indices pertain to your custom data. Unfortunately `FGameplayEventData` does not have something usable unless you want to cast `EventMagnitude`. You will likely need to send an additional data simply to record this byte.

This is how PushPawn retrieves it's `FPushPawnAbilityStrengthTargetData`:

```cpp
if (const FGameplayAbilityTargetData* RawStrengthData = EventData.TargetData.Get(1))
{
	const FPushPawnAbilityStrengthTargetData& PushStrengthTargetData = static_cast<const FPushPawnAbilityStrengthTargetData&>(*RawStrengthData);
```

> [!TIP]
> Truly unique implementations may want to avoid this complexity by forking PushPawn and modifying `UPushPawn_Scan_Base::TriggerPush()` and `UPushStatics::GetPushDataFromEventData()`