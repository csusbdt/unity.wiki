[EventSystem](file:///Applications/Unity/Unity.app/Contents/Documentation/en/Manual/EventSystem.html)

The roles of the event system include the following:

* Manage which game objects are considered to be selected
* Manage which input module is to be used
* Manage raycasting
* Update all input modules

The purpose of an input module is to convert hardware specific input into events (eg. left mouse button click) into events that propagate through the messaging system.

There are 2 built-in input modules, the Standalone Input Module and the Touch Input Module, which support common game configurations for keyboard, mouse, touch and controller input. 

## How to make a 3D object respond to mouse clicks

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

