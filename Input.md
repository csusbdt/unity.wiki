[EventSystem](file:///Applications/Unity/Unity.app/Contents/Documentation/en/Manual/EventSystem.html)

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

