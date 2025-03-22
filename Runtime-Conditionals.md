# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> PushPawn behaviour can change during runtime

# Common Use-Cases

To stop a dead character from being pushed, override `IsPushable()`.

To stop a _dead character_ from being pushed but only by friendly players, override `CanBePushedBy(const AActor* PusherActor)` and query the faction of the `PusherActor`.

To stop a _character in a sensitive state_ with poor braking or friction e.g. hovering with jetpack, from being pushed as far, override `GetPusheeStrengthScalar()` and scale down the amount or override `GetPusheeStrengthOverride()` to set a specific strength value that will ignore the velocity curve.

To make a _buffed character that is in a powerful state_ be able to push farther override `GetPusherStrengthScalar()`, and of course the above override is available here also.

# Blueprint

Open your `PusherComponentHelper` and `PusheeComponentHelper` and check the available function overrides to see whats available:

![image](https://github.com/user-attachments/assets/618a20c8-3161-4396-9205-b73893b2326d)

Don't forget to cast and cache your character in `Update Pawn Owner`:

![image](https://github.com/user-attachments/assets/26c18192-afad-4b17-a688-2df992d9624e)

# C++

Override the functions provided by `IPusheeInstigator` and `IPusherTarget` interfaces to change behaviour during runtime.