# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Learn how to play cosmetic animations when pushing

> [!TIP]
> If you want to drive the movement with a montage, [see this section on Custom Action Functionality instead](https://github.com/Vaei/PushPawn/wiki/Custom-Action-Functionality#root-motion-pushed-montage)

> [!WARNING]
> Before continuing you will need a Gameplay Cue setup for [Replicating Visuals](https://github.com/Vaei/PushPawn/wiki/Replicating-Visuals) with both a `Pusher` and `Pushee`

# Setup

You can have a gameplay cue each for getting pushed and for doing the pushing. In this case you'd be playing visuals on the actor you execute the gameplay cue on.

However, we pass in both the Pusher and Pushee when triggering a Gameplay Cue on either, so in theory it might be acceptable to play visuals on the actor the gameplay cue wasn't executed on.

How you approach this is up to you. For the purpose of this guide there will be a gameplay cue executed on each.

# Ability

We derive from an existing push ability and trigger the Gameplay Cue like so:

![image](https://github.com/user-attachments/assets/f3d8c115-4127-4618-97ee-36e9fd3db5b1)

> [!CAUTION]
> Always `IsValid()` check both in case they get destroyed during ability activation

We create two Gameplay Cues with matching `Gameplay Cue Tag`:

![image](https://github.com/user-attachments/assets/b951746a-96d6-4692-83a8-65d0b7136311)

![UnrealEditor-Win64-DebugGame_2025-03-22_18-08-32](https://github.com/user-attachments/assets/9b037de5-6e91-4a11-ae71-d0496f3f96aa)

# Gameplay Cue

> [!NOTE]
> Only `GetPushed` is shown, for `DoPush` you can flip everything around -- swap the `Pusher` and `Pushee`.

We can retrieve and cast our characters during `OnBurst()` like so:

![image](https://github.com/user-attachments/assets/e54ccff3-dd5d-4ff9-bac9-57b92debb1ee)

And now we can play a montage:

![UnrealEditor-Win64-DebugGame_2025-03-22_20-04-35](https://github.com/user-attachments/assets/46e68d51-eb40-4933-8864-e081fc5c89d6)

Of course, you would have to assign actual montages based on the cardinals!

> [!TIP]
> If you are doing DoPush instead, connect `Pusher` to `ToActor` and `Pushee` to `FromActor` for `GetPushDirection()`