# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

## Minimum Engine Version

> [!Important]
> PushPawn was built on UE5.2.

> [!TIP]
> However, this could likely be rebuilt with ease in earlier engine versions.
> <br>If you're C++ only, then the only asset you will need is `CV_PushPawn_VelocityToStrength`.

> [!WARNING]  
> Earlier versions have not been tested

## Difficulty Level
> [!NOTE]
> **Intermediate** difficulty :triumph: for Blueprint based projects
> <br>Blueprint only projects can use PushPawn
> <br>C++ highly recommended for performance, if possible
> <br>Must have a functional Ability System Component

> [!CAUTION]
> **Advanced** difficulty :cursing_face: for C++ users
> <br>Beginners will struggle with this considerably

## UCharacterMovementComponent
> [!NOTE]
> The default PushPawn Push Action uses root motion sources to apply a force.
> <br>If you handle this differently, this section is possibly irrelevant for you.

`UCharacterMovementComponent` does not allow root motion sources to function while anim root motion is in progress. Therefore, PushPawn effectively becomes disabled while root motion montages are playing!

To fix this, derive from `UCharacterMovementComponent` and override `ApplyRootMotionToVelocity`. Copy/paste the function from the engine, but comment away the first `return;` statement. That's it.

Don't accidentally call `Super::ApplyRootMotionToVelocity()`.

> [!IMPORTANT]
> [PR has been submitted with the fix aimed at UE5.6](https://github.com/EpicGames/UnrealEngine/pull/12366)
> <br>Has been posted to UDN and Epic have made a note to specifically review this
> <br>Until this is added, there is no fix for Blueprint-only users :worried:

## Custom Gameplay Ability Base Class

> [!NOTE]
> Applies to LyraShooter in particular

LyraShooter requires all abilities extend from `ULyraGameplayAbility`, which the abilities included in Push Pawn cannot do, as Push Pawn is a plugin. This is reasonably common practice beyond LyraShooter.

> [!TIP]
> If you can define your custom base ability in a plugin then you can fork Push Pawn and have it inherit that
> <br>This is the easiest solution if available to you

Failing that, you can simply provide consideration in your code-base to allow abilities derived from `UPushPawn_Ability`.

If that isn't feasible, then the final option is to move all abilities and tasks out of PushPawn and into your own project.

You may wish to fork Push Pawn to provide a version free of the original abilities and tasks. Or you may use different names in your own project.

> [!WARNING]
> You will likely want to reparent the blueprint content to the new classes before removing the originals.

> [!TIP]
> Don't forget to replace the PUSHPAWN_API macros when moving them to your project