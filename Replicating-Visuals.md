# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> PushPawn uses abilities to apply pushing functionality
> <br>Abilities only execute on the local client and on the server
> <br>Abilities do not execute on simulated proxies

# Gameplay Cues

For visuals in a multiplayer game when working with GAS, we use [Gameplay Cues](https://github.com/tranek/GASDocumentation?tab=readme-ov-file#concepts-gc)

TODO TODO TODO

# Other Methods

Other methods are not covered here because if you're using PushPawn then you're using GAS, and if you're using GAS then Gameplay Cues are the correct way to apply visuals.

However, it would be possible to use a Multicast RPC and/or basic Replication to send some data describing a visual event if you really don't want to use Gameplay Cues.