## Active Notes

- [Basic Concepts](https://github.com/csusbdt/unity/wiki/Concepts)
- [Coding Conventions](https://github.com/csusbdt/unity/wiki/Coding-Convention)
- [Sample project to show how to setup Git repo for Unity projects](https://github.com/csusbdt/lucky)
- [Exercises](https://github.com/csusbdt/unity/wiki/Exercises)
- [[Input]]
- [[Multiplayer]]
- [Event functions](https://docs.unity3d.com/Manual/EventFunctions.html)
  - Use `FixedUpdate` for physics code. Use `Time.fixedDeltaTime` inside the `FixedUpdate` function.
  - Use `LateUpdate` for code that adjusts a camera that points to a moving object.
  - Use `OnGUI` for gui events.
  - `Awake` is called before `Start`.
  - Use `OnCollisionEnter` et al. for physics events.
  - `Time.deltaTime` is the time it took to complete the last frame of animation.  Use inside the `Update` function.

To add game objects to a scene at runtime, use the `Instantiate` function inherited through the Object class.  To destroy them, use the Object's `Destroy` function.  See [Creating and Destroying GameObjects](https://docs.unity3d.com/Manual/CreateDestroyObjects.html) for more information.

[Coroutines](https://docs.unity3d.com/Manual/Coroutines.html) can be used for logic that would otherwise go into an update function.

Use the [Range attribute](https://unity3d.com/learn/tutorials/topics/scripting/attributes) to restrict values entered through the Inspector.

[One extra frame will be issued after `OnApplicationPause` is called to allow the game to show graphics that indicate the paused state.](https://docs.unity3d.com/Manual/ExecutionOrder.html)

- [Open source matchmaker for Unity](https://github.com/fishfred/MatchmakerForUnity)

## Challenge

* Create a game using only the standard assets.

## Unused Notes

- [2D Animation](https://github.com/csusbdt/unity/wiki/2D-Animation) (Old, probably outdated.)
- [Reading Notes](https://github.com/csusbdt/unity/wiki/Reading) (Old material from 2013.)
- [Notes on 3D Animated Characters](https://github.com/csusbdt/unity/wiki/Characters)
- [Blender Notes](https://github.com/csusbdt/unity/wiki/Blender)
