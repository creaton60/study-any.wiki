## Akka에 대한 정리

### 실무 경험

* 모바일 커뮤니티 SNG 게임 놀이터에 몬스터 서버로 적용해 봄.
* 전체 Contents 를 아우르는 시스템으로 Akka를 선택함.
* Spring - Akka 기반으로 작업을 했음.

### 공부 방향

* 실무에서 해본 경험을 바탕으로 좀 더 깊게 Akka Project를 진행하고자 한다.
* 실무에서는 Akka Actor Model 에 집중하여 Actor Style 을 주로 사용했다.
* Akka는 Future 도 지원해줄 수 있으며 좀 더 다양한 방식으로 Model을 구현할 수 있는 툴킷이다.
* 따라서 이번에 Akka를 이용한 Chatting Server 
* 비동기 처리를 이용한 연산 서버등을 만들어서 좀 필요할 때 꺼내서 써보고자 한다.
* 2018-03-08 기준 Akka의 신규 버전은 2.5.11 
* 아직은 주로 Java 로 개발하고 있는데 , Akka는 Scala로 짰을때 좀 더 깔끔한 맛이 있다고 생각한다.
* 물론 이번에 많은 시행착오를 겪으면서 충분히 깔끔한 모델을 만들어 내긴 했다.
* 빨리 하나 주제 잡고 만들어서 오픈소스로 공개하고 싶다.
* 작업하면서 Akka에 대한 이슈가 발생하면 하나하나 적도록 하겠다.

### Akka in Practice (Scala Night Session Information)

* Key word
  - 뱅크샐러드 ( 광고 )
  - 카드 추천 기능 based in Akka
  - 분산컴퓨팅 + Pattern Matching
  - Actor Model
  - pizza 돌려 먹기 방식으로 설명 