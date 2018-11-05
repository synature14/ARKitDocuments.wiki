## About
AR 세션 configuration을 위한 추상 클래스

## Declaration
> `class ARConfiguration: NSObject`

## Overview
ARConfiguration은 추상클래스이므로 이 클래스의 객체를 생성할 수 없다.
ARSession 하나를 실행시키기 위해선 ARConfiguration의 하위클래스를 만들어 그 객체를 사용해야한다. 그리고 물체의 프로퍼티를 세팅한 후, session의 run(_:options:) 메소드에 넘겨줘야한다. ARKit은 다음과 같은 configuration 클래스를 가지고 있다.

1) [ARWorldTrackingConfiguration]()
 - *후면 카메라 이용*
 - *디바이스의 위치를 트래킹*
 - *평평한 곳/이미지/물체를 탐지*
 - *hit 액션 탐지*
 - *실세계의 빛의 방향을 반영한 물체의 반짝임*
###

2) [AROrientationTrackingConfiguration]()
 - *후면 카메라를 이용*
 - *디바이스의 orientation방향일 경우 트래킹*

### 
3) [ARImageTrackingConfiguration]()
 - *후면 카메라 이용*
 - *사용자의 환경에 상관없이 보이는 이미지를 트래킹*

4) [ARFaceTrackingConfiguration]()
 - *전면 카메라를 이용*
 - *사용자의 얼굴에 드러난 표정과 움직임을 트래킹*


5) [ARObjectScanningConfiguration]()
 - *후면 카메라 이용*
 - *고성능 공간 데이터를 수집하고 나중에 동일 물체의 탐지를 위해 3D 물체를 스캐닝함*

