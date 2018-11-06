ARSCNView
====================================
3D SceneKit 컨텐츠를 카메라 뷰에 담아 AR경험을 보여주는 뷰이다.


## Declaration
> class ARSCNView : SCNView


## OverView
ARSCNView클래스는 가상 3D컨텐츠와 카메라뷰로 비춰지는 실세계를 합침으로써 증강현실 경험을 만들 수 있는 가장 쉬운 방법을 제공한다. [ARSession](https://github.com/synature14/ARKitDocuments/wiki/ARSession)객체를 통해 만든 뷰를 실행시키면 : 
 >* session configuration으로 뷰의 SceneKit scene은 실세계 좌표를 증강현실에서의 좌표로 'directly' 반영시킨다.
 >* 실세계에서 디바이스가 움직이면 뷰도 SceneKit 카메라로 비춰지는것들로 자동적으로 변한다.

ARKit은 자동으로 실세계에 대한 SceneKit의 공간에 맞춰지기 때문에, 실세계에서의 가상의 물체의 위치를 유지하기 위해선 SceneKit 위치만 적절히 세팅하면 된다.[Providing 3D Virtual Content with SceneKit](https://github.com/synature14/ARKitDocuments/wiki/Providing-3D-Virtual-Content-with-SceneKit)

scene에 추가한 물체의 위치를 트래킹하기 위해 [ARAnchor](https://github.com/synature14/ARKitDocuments/wiki/ARAnchor)클래스를 사용할 필요는 없다. 다만 [ARSCNViewDelegate]() 메소드를 실행함으로써, ARKit이 탐지한 모든 anchor에 SceneKit 컨텐츠 추가 가능하다.
