# <img align="right" width=128, height=128 src="https://github.com/Vaei/PushPawn/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Push Pawn activates abilities whenever two pawns come into contact, which means that the activation can be numerous

As of 2.0.0 abilities with lightweight implementations and C++ only are available for this purpose.

For the sake of maximizing performance, classes have been marked with `final`

> [!NOTE]
> You may want to fork Push Pawn and remove this yourself, but your final Push Ability should always be `final`

> [!IMPORTANT]
> Using C++ ability classes goes a very long way to improving performance with higher player counts
> <br>Subclass as blueprints only to change properties at no meaningful cost
> <br>Avoid overriding functions and implementing logic to bypass the expensive blueprint virtual machine

> [!TIP]
> The simplest thing you can do to improve performance is reduce the scan rate, which will result in less abilities being fired off, and at a lower rate.

> [!TIP]
> Use varying collision size between character types, so that two overlaps don't occur simultaneously.

> [!TIP]
> Advanced users seeking maximum optimization may consider adding behaviour to `IPusheeInstigator::GetPusheeCollisionShape()` that adds minor variations to collision size for identical characters, but you will need to ensure this is net synced!
