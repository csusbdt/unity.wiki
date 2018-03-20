[EventSystem](https://docs.unity3d.com/Manual/EventSystem.html)

## How to make a 3D object respond to mouse clicks

> Note that I developed this procedure before learning that simply adding `OnMouseDown` to a script attached to a game object does the same thing. But I'll leave the following solution here until I discover more about how this works.

To configure for selecting objects, add the Standalone Input Module as a component to some game object in the scene. This causes the EventSystem script to be added as a component.

Add a PhysicsRaycaster to the main camera.

The following script shows how to handle click events on an object.

~~~
using UnityEngine;
using UnityEngine.EventSystems;

public class Script : MonoBehaviour, IPointerDownHandler {
	public void OnPointerDown(PointerEventData eventData) {
		Debug.Log ("clicked");
	}
}
~~~

