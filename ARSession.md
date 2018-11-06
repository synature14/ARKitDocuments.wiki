## ARSession (ARKit > ARSession)
카메라 디바이스와 모션 프로세싱을 관리하는 공유 객체이다.

## Declaration
`class ARSession : NSObject`

## OverView
ARSession 객체는 ARKit이 증강현실 경험을 만들 수 있도록 주요 프로세스를 조정한다. 움직임을 포착하는 HW에서 데이터를 읽어오는것부터 디바이스에 장착된 카메라를 컨트롤 및 캡처된 카메라 이미지 분석
까지담당한다. 세션은 당신이 만든 AR컨텐츠가 위치할 가상공간과 실세계 공간을 일치시키기 위해 이 과정의 모든 결과를 합성한다.

**ARKit을 이용한 모든 AR경험에선 하나의 ARSession 객체가 필요하다** [ARSCNView](https://github.com/synature14/ARKitDocuments/wiki/ARSCNView) 또는 [ARSKView](https://github.com/synature14/ARKitDocuments/wiki/ARSKView) 객체를 시각적인 요소를 만들기 위해 사용한다면, 그 뷰는 ARSession 객체 하나를 포함해야한다는 뜻이다. AR컨텐츠를 렌더링하기 위해선 ARSession 객체를 초기화하여 가지고 있어야한다.

**세션을 실행시키기 위해선 configuration이 필요하다** 가상 클래스인 [ARConfiguration](https://github.com/synature14/ARKitDocuments/wiki/ARConfiguration)의 하위 클래스들은 ARKit이 디바이스의 위치와 모션을 어떻게 실세계에 비례하여 트래킹할지 결정해야한다.
ex) 후면카메라를 이용시, [ARWorldTrackingConfiguration]()를 통해 증강현실을 담을 수 있다.







