# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!WARNING]
> PushPawn is a very active system, running in a blueprint virtual machine is expensive
> <br>Blueprint vs C++ should be a question of your capability when making the choice

> [!TIP]
> Always use C++ if you are capable of doing so

> [!IMPORTANT]
> It is expected you have completed [Setup New Project](https://github.com/Vaei/PushPawn/wiki/Setup-New-Project) and [PushPawn Setup](https://github.com/Vaei/PushPawn/wiki/PushPawn-Setup)

# Ability Creation

Create a gameplay ability derived from `GA_PushPawn_Scan`

For this guide we will call it `GA_DemoPushPawn_Scan`

![image](https://github.com/user-attachments/assets/68f21341-9969-44e4-b707-fbf80bc9fa64)

Set the `TraceChannel` to `PushPawn`

![image](https://github.com/user-attachments/assets/bb60607f-ae35-475d-a041-1ac6cba90cd4)

# Helper Components

PushPawn typically operates through interfaces `IPusheeInstigator` and `IPusherTarget` but this is only available to C++.

When the interface is not found, it will look for the components `UPusheeComponent` and `UPusherComponent` which both have derived blueprint implementations available. These are mandatory for blueprint implementations.

## Component Setup

There are content derived versions of `UPusheeComponent` and `UPusherComponent` containing a lot of blueprint boiler-plate that should be used.

`UPusheeComponent`: `PushPawn/Blueprints/BP_PusheeComponent`

`UPusherComponent`: `PushPawn/Blueprints/BP_PusherComponent`

Subclass both of these into your project.

Open the your new derived `UPusherComponent` and override `UpdatePawnOwner()`:

![image](https://github.com/user-attachments/assets/ea733bec-fee9-49e5-9e69-8b3465b19447)

> [!NOTE]
> Make sure to cast to your own character! _or Pawn_

Open your character blueprint and add your new components:

![image](https://github.com/user-attachments/assets/69f727d2-31c0-4e08-bb16-5dfa7354ecf6)

Add a `UGameplayAbility` class variable:

![image](https://github.com/user-attachments/assets/de63a3c9-54b7-4c83-9f7e-fbcd01bde717)

![image](https://github.com/user-attachments/assets/46c63f79-0683-4a61-a1a6-7b0312d1019a)

Assign the Default Value as `GA_PushPawn_Action`

> [!TIP]
> Even though we are using Blueprint we can still benefit from this included C++ based action if we don't need to change the behaviour in blueprint

![image](https://github.com/user-attachments/assets/bf197bb2-d309-4e39-961e-58dc003b958f)

Back in your pusher component override `GetPushAbility()`:

![image](https://github.com/user-attachments/assets/80e8acbd-e025-458d-97d6-54ed4a96339c)

# Ability Setup

Open your character blueprint and duplicate the `PushAction` variable you recently created, name this `PushScan`.

![image](https://github.com/user-attachments/assets/5ef75042-e3ff-46a0-b8ec-9b0913cdb6bc)

Assign the Default Value as the ability you created derived from `GA_PushPawn_Scan` that this guide called `GA_DemoPushPawn_Scan`:

![image](https://github.com/user-attachments/assets/4a9d5eca-031f-4c5e-ae37-36944800d669)

In our character blueprint, override the `Possessed()` and `UnPossessed()` functions and handle the granting and removal of ability as follows:

![image](https://github.com/user-attachments/assets/35c7ff16-0412-4d40-a4d4-2e8c6f1a65bf)

> [!CAUTION]
> Never attempt to activate this ability yourself
> <br>PushPawn handles this internally for you

# Testing

You can Play-in-Editor and it should now work! Run into another Pawn and watch as you push each other away.

If not, carry on to the [Troubleshooting](https://github.com/Vaei/PushPawn/wiki/Troubleshooting) section.