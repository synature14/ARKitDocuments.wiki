## About
하나의 AR 장면에서 물체들을 위치시키는데 사용되는 실세계의 위치 또는 방향

## Declaration
 `class ARAnchor : NSObject`


## Overview
실제 또는 가상의 물체의 상대적인 정적인 위치나 방향을 트래킹하기 위해 anchor 객체들을 생성하여 add(anchor:)메소드로 ARSession에 추가한다
> *Tip*
> anchor를 세션에 추가함으로써 ARKit은 world-tracking의 정확도를 최적화할 수 있다. 따라서 가상 물체는 실세계에서의 상대적인 위치에 놓이게 된다. 가상 물체가 움직이면 이전 위치의 anchor를 삭제하고 새로운 좌표를 넣는다.

ARKit은 자동으로 특별한 anchor를 세션에 추가하기도 한다. 각각 일치하는 특징(ex: face-tracking 세션과 [ARFaceAnchor]() 객체들)을 찾는다면 World-tracking 세션은 [ARPlaneAnchor](), [ARObjectAnchor]() 그리고 [ARImageAnchor]() 객체를 추가할 수 있다.

## Subclassing Notes
실세계에서의 가상 컨텐츠 위치를 트래킹 하기 위해 ARAnchor 객체를 생성하는것 뿐만 아니라, anchor와 데이터를 연관시키기 위해 ARAnchor의 하위 클래스를 만들 수 있다. ARKit이 프레임을 업데이트 하거나 [ARWorldMap]()의 anchors를 로드하고 저장할때 여러분이 생성한 anchor 클래스가 올바르게 동작한다는 것을 명심해야한다. : 

 - Anchor 서브 클래스는 [ARAnchorCopying]() 프로토콜의 요구사항을 만족해야한다. ARKit은 init(anchor:)를 백그라운드 쓰레드로 호출하여 각각의 [ARFrame]()에서 그 다음 프레임으로 anchor클래스를 복사한다. 이 생성자는 여러분이 하위클래스에 추가한 어떠한 커스텀 프로퍼티일지라도 그 값을 복사해야한다.

- Anchor 서브 클래스는 [NSSecureCoding]() 프로토콜을 채택해야한다. encode(with:)와 init(coder:)를 오버라이드함으로써 서브클래스의 커스텀된 프로퍼티의 값을 복구하고 저장한다.

- Anchor는 그것의 identifier 프로퍼티에 기초하여 동등하게 간주된다.

- Only anchors that do not adopt [ARTrackable]() are included when you save a world map.


