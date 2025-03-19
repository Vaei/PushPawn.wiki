# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!TIP]
> PushPawn handles ability activation itself - all you have to do is give the scan ability and it handles the rest

> [!NOTE]
> So long as you don't specifically error/assert/check for non-base class ability then this is always the case
> <br>Applies to LyraShooter in particular

LyraShooter requires all abilities extend from `ULyraGameplayAbility`, which the abilities included in Push Pawn cannot do, as Push Pawn is a plugin. This is reasonably common practice beyond LyraShooter.

## Easy Difficulty
> [!TIP]
> You can simply provide consideration in your code-base to allow abilities derived from `UPushPawn_Ability`
> <br>How difficult, and how much of a chore that is, really depends on your own project
> <br>This is generally the recommended solution if available to you, because it requires no changes to PushPawn

## Normal Difficulty
> [!NOTE]
> If you can define your custom base ability in a plugin then you can fork Push Pawn and have it inherit that
> <br>If you are not comfortable with forking, then stash / pull / apply stash may be sufficient for you

## Hard Difficulty
> [!CAUTION]
> The final option is to move all abilities and tasks out of PushPawn and into your own project
> <br>You may wish to fork Push Pawn to provide a version free of the original abilities and tasks, or you may use different names in your own project
> <br>This will make updating PushPawn a tedious and time-consuming process, it should be a last resort

Change API macros from `PUSHPAWN_API`.

Unless your relative paths are identical, you will need to go through each .cpp and update to the appropriate include path for the corresponding .h.

If you use different names, you will need to update any references to abilities and tasks.

> [!WARNING]
> You will likely want to reparent the blueprint content to the new classes before removing the originals