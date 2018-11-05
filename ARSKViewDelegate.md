## About
ARSession으로 SpriteKit 컨텐츠의 자동적인 동기화를 수행할 수 있는 메소드이다.


## Declaration
> `protocol ARSKViewDelegate`

## Overview
(1)뷰의 세션이 트래킹하는 [ARAnchor]() 오브젝트와 SpriteKit 컨텐츠를 일치시키기 위해 또는 (2)뷰에서 이러한 컨텐츠의 업데이트를 관리하기위해 이 프로토콜을 실행해야 한다.
이러한 프로토콜은 [ARSessionObserver]() 프로토콜로 확장되며 세션 delegate는 세션의 상태에 따른 변화에 응답하는 메소드도 실행할 수 있다.

