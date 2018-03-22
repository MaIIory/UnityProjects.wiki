https://docs.unity3d.com/Manual/CollidersOverview.html

Types of colliders:
* Static - if it has a collider but NO rigidbody
* Rigidbody - if it's got a rigidbody component
* Kinematic - if "Kinematic" ticked on rigidbody

Moving static colliders is inefficent. If an object is going to move it should have rigidbody component.

If object will be handled by physics engine use non-kinematic rigidbody (e.g. ball). If object will be controlled by apllication it should be marked by    

//Oncollisionenter
//ontriggerenter

![CollisionTableImage](https://github.com/MaIIory/UnityProjects/blob/master/GitHubMaterials/CollisionTable.png)