# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Learn how to play visual effects from PushPawn Action Abilities

> [!NOTE]
> PushPawn uses abilities to apply pushing functionality
> <br>Abilities only execute on the local client and on the server
> <br>Abilities do not execute on simulated proxies

# Gameplay Cues

For visuals in a multiplayer game when working with GAS, we use [Gameplay Cues.](https://github.com/tranek/GASDocumentation?tab=readme-ov-file#concepts-gc)

We can trigger the gameplay cue on either the `Pusher` or `Pushee` from the PushPawn Action Ability.

![UnrealEditor_2025-03-22_14-55-29](https://github.com/user-attachments/assets/6030c25c-0dbf-4fe2-a88f-1cd2aebd3a6a)

> [!WARNING]
> You need to supply a `Gameplay Cue Tag` on the Execute node that matches your actual Gameplay Cue's `Gameplay Cue Tag`

Then in our Gameplay Cue we have `Target` which is the actor we executed the gameplay cue on, and `Instigator` which is the other one.

> [!TIP]
> If we executed on `Pushee` then `Pushee` is our `Target` and `Pusher` is our `Instigator` - matching the inputs we provided

![Photoshop_2025-03-22_14-58-23](https://github.com/user-attachments/assets/dd60d6de-9311-4115-bfb6-97d2f9d9bc53)

# Example

In this example we want the pusher to get angry at the pushee.

We have a gameplay cue with `Gameplay Cue Tag` set to `GameplayCue.PushPawn.Angry`:

![image](https://github.com/user-attachments/assets/de8cc205-721a-40ee-8118-de6cabf04481)

We called `Execute GameplayCue On Actor (Burst)` on the pusher with the matching `Gameplay Cue Tag`:

> [!TIP]
> You don't need to provide an `Instigator` if you don't need it!

![image](https://github.com/user-attachments/assets/9f89687c-94cd-4f08-883e-fad59ab69317)

We retrieve the `Pusher` back in the gameplay cue itself:

![image](https://github.com/user-attachments/assets/721dc9d9-f943-4f4c-9144-14c4bac09296)

Cache any data we may need:

![image](https://github.com/user-attachments/assets/1b04eac4-24ca-4b6b-b48b-c81b1c586df7)

And then use it to apply cosmetic effects:

![image](https://github.com/user-attachments/assets/df021b02-9de4-4e12-972f-92847e1d50bc)

# Other Methods

Other methods are not covered here because if you're using PushPawn then you're using GAS, and if you're using GAS then Gameplay Cues are the correct way to apply visuals.

However, it would be possible to use a Multicast RPC and/or basic Replication to send some data describing a visual event if you really don't want to use Gameplay Cues.