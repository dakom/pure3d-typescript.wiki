Animation is not really any different than modifying the Scene via runtime logic.

For this reason, animation data is not baked into the scene, rather it's up to the runtime to create and run animators.

However, there are two mechanisms that make working with animations a breeze:

1. Animation Data _is_ parsed on the data side, into simple interfaces
2. There are provided helpers to make updating the scene from that data a breeze.

It might be worth exploring making the parsed animation something that can be serialised more easily.