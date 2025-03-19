# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

## Changing Collision Size

> [!IMPORTANT]
> If the collision dimensions change between prediction frames it can de-sync

For most use-cases sending this data would be an unnecessary bandwidth cost. The results are still reasonable without it even during crouch or prone because it is not a "brick wall" collision.

It should be possible to add this. At minimum, you will need to add the shape dimensions to `FPushOption` through `IPusheeInstigator::GatherPushOptions`. More work will be required.

> [!WARNING]
> This has not been tested nor attempted in any manner, this is only theory