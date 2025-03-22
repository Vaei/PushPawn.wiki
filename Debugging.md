# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

# CVars

## Generic

> [!TIP]
> `p.PushPawn.Disable`
> <br>Disable PushPawn. Will continue running tasks, but Pushes will never occur

> [!TIP]
> `p.PushPawn.DisableVelocityScaling`
> <br>Disable PushPawn velocity based strength scalar

> [!TIP]
> `p.PushPawn.DisableDistanceScaling`
> <br>Disable PushPawn distance based strength scalar

### Actions
> [!TIP]
> `p.PushPawn.Action.Debug.Draw`
> <br>Draws arrows showing the push direction.
> <br>`1` enables drawing for sim proxies and local client, `2` enables for local client only

## Scanning

> [!TIP]
> `p.PushPawn.Scan.Debug.Draw`
> <br>Draw the collision shape used for scanning

> [!TIP]
> `p.PushPawn.PrintNetSync`
> <br>Print to screen when a net sync occurs
> <br>Useful for fine-tuning the result of `UPushPawn_Scan_Base::ShouldWaitForNetSync()`
> <br>`1` enables drawing for server and local client, `2` enables for authority only, `3` enables for local client only

> [!TIP]
> `p.PushPawn.PrintScanPaused`
> <br>Print to screen when scanning is toggled on or off
> <br>`1` enables drawing for server and local client, `2` enables for authority only, `3` enables for local client only