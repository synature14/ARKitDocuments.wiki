## About
2D SpriteKit 컨텐트로 AR 경험을 보여주는 뷰이다.

## Declaration
> `class ARSKView: SKView`

## Overview
3D 공간(실세계)에 2D 요소를 위치시키는 ARSKView 클래스를 사용해야한다. [ARSession](https://github.com/synature14/ARKitDocuments/wiki/ARSession)이 제공하는 뷰를 실행할때,

- 뷰는 scene의 배경으로서 디바이스 카메라로부터 자동으로 라이브 비디오 피드를 뿌려준다
- 실세계에서의 좌표로 SpriteKit 컨텐츠를 매핑하기 위해 [ARSKViewDelegate]()메소드를 실행할때, 뷰는 자동으로 SpriteKit 노드들을 확대 및 회전하여 카메라에 비춰진 실세계를 트래킹하는 것처럼 보이게 한다



