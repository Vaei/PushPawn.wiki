# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

# Synchronization

PushPawn does not perpetually remain completely in sync between server and client. It makes a best effort that gets great results, however with consistent repeated push actions, sometimes there will be corrections. This is expected and by design. Even with high latency in the realm of 150-200ms the player experience will be great especially compared to not having predicted collisions at all!

This is tested and actively used in production without any player complaints whatsoever.

[There is a little more information here on net syncing](https://github.com/Vaei/PushPawn/wiki/Ability-Parameters#net-sync--advanced-)

# Changing Collision Size

> [!IMPORTANT]
> If the collision dimensions change between prediction frames it can de-sync

For most use-cases sending this data would be an unnecessary bandwidth cost. The results are still reasonable without it even during crouch or prone because it is not a "brick wall" collision.

It should be possible to add this. At minimum, you will need to add the shape dimensions to `FPushOption` through `IPusheeInstigator::GatherPushOptions`. More work will be required.

> [!WARNING]
> This has not been tested nor attempted in any manner, this is only theory