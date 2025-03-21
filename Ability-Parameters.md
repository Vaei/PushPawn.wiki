# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Learn how to customize the included PushPawn Behaviour here

# Scan

> [!NOTE]
> `My Pawn` scans for `Other Pawns`

The scan ability determines how we search for nearby pawns that can push us away.

There are many parameters that can be understood either by their name or by reading the tooltip that won't be covered.

## Radius

`ScanRadiusScalar` determines how far we search for someone to push us (a pusher). `PusheeRadiusScalar` changes how large we assume the pusher to be. There are equivalent properties that we use while under Acceleration that allows us to shift these priorities based on whether we're idle or not.

`RadiusVelocityScalar` modifies `PusheeRadiusScalar` based on our own Velocity (not theirs). By default when we're moving faster we consider them to be bigger.

## Rate

`ScanRate` is an important property to understand because a low rate is less performance intensive because it can trigger push actions less often, but if its too low and we're moving fast we can pass through our target before a push action triggers, or when we're past their center point resulting in a push in the other direction. Changing `ScanRate` can also result in a different feel altogether.

## Net Sync [ Advanced ]

PushPawn eventually becomes out of sync between server and client. PushPawn automatically re-syncs itself. Read the tooltips to understand how the parameters affect this. Good defaults have been dialed in for you already.

# Action

> [!NOTE]
> `My Pawn` requests the `Other Pawn` to push away `My Pawn`

TODO