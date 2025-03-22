# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

## Optimization

> [!IMPORTANT]
> Push Pawn activates abilities whenever two pawns come into contact
> <br>This means that ability activations can be numerous

As of 2.0.0 abilities with lightweight implementations and C++ only are available for this reason.

For the sake of maximizing performance, classes have been marked with `final`

> [!NOTE]
> You may want to fork Push Pawn and remove this yourself, but your final Push Ability should always be `final`

> [!IMPORTANT]
> Using C++ ability classes goes a very long way to improving performance with higher player counts
> <br>Subclass as blueprints only to change properties at no meaningful cost
> <br>Avoid overriding functions and implementing logic to bypass the expensive blueprint virtual machine

> [!TIP]
> The simplest thing you can do to improve performance is reduce the scan rate, which will result in less abilities being fired off, and at a lower rate.

> [!TIP]
> Use varying collision size between character types, so that two overlaps don't occur simultaneously.

> [!TIP]
> Advanced users seeking maximum optimization may consider adding behaviour to `IPusheeInstigator::GetPusheeCollisionShape()` that adds minor variations to collision size for identical characters, but you will need to ensure this is net synced!

## Profiling
Push Pawn implements `TRACE_CPUPROFILER_EVENT_SCOPE()` where appropriate, so you will get meaningful traces to observe in Unreal Insights.

## Large Character Counts

> [!NOTE]
> There is no real limitation with large character counts and PushPawn
> <br>However, it should be factored in and some additional work will be required to manage this
> <br>How you handle this will depend entirely on your project and use-case

> [!WARNING]
> The scan ability keeps the `UAbilitySystemComponent` ticking at all times due to it's `WaitForPushTargets` task
> <br>You should pause or resume the scanning based on significance and other such factors using using `IPusheeInstigator::GetPushPawnScanPausedDelegate()`

> [!CAUTION]
> Even when you pause the scanning, task iteration occurs, and with significant character counts there can be significant task counts
> <br>In this case, it is recommended that you remove the `PushPawn_Scan` ability from dormant characters, and then give the ability back when they wake
> <br>This will depend on your own project and own use-case

There is no need to search for nearby characters if:
 * We're an AI-Controlled Character and no players are aware of us at all
 * No one is close enough to collide within thresholds defined by potential latency and movement capabilities

> [!TIP]
> When reactivating, Pawns will smoothly eject each other if overlapping, this won't cause teleports