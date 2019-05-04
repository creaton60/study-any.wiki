## MQTT

### 개요
***
* Broker 패턴을 이용한 메시징 프로토콜이다.
* Broker 패턴 이란?
* 분리된 컴포넌트들로 이루어진 분산 시스템에서 사용
* 브로커 컴포넌트는 컴포넌트 간의 통신을 조정하는 역할을 함.
* 서버는 자신의 기능들을 브로커에 넘겨주며 (publish) 클라이언트가 브로커에 서비스를 요청
* 브로커는 클라이언트를 자신의 레지스트리에 있는 적합한 서비스로 리디렉션 함.
* 대표적인 활용도 MQ
* 낮은 대역폭 환경에서도 사용할 수 있도록 설계됨.

### 특징
***
* Publish, Subscribe
   * MQTT 는 Topic 을 발행하고 Topic 을 구독하는 모양으로 구성
   * 브로커는 클라이언트의 중개인 역할

* Topic
  * Pub/Sub 은 Topic 을 기준으로 메시지를 발행하거나 구독.

* Message Bus
  * MQTT Broker 가 메시지 버스를 만들고 어플리케이션들은 Message Bus에 연결한다
  * 애플리케이션은 관심있는 Topic을 등록하여 메시지를 Pub/Sub 하여 Message Bus 를 통해 실행

* QoS
  * QoS(Quality Of Service) 란 서비스의 질을 보장해주는 레벨
  * 서비스의 종류에 따라 적당한 QoS 레벨을 선택 
     * QoS 0 : At most once (fire and forget)
     * QoS 1: At least once
     * QoS 2 : Exactly once

  * QoS 0 : Level 0 → At most once
    * 메시지는 한번만 전달됨.
    * Fire and Forget 이라고도 함.
    * 즉 보내고 잊음.
    * 한번만 전달하지만 전달여부는 파악 안되는 레벨

  * QoS 1 : Level 1 → At least once
    * 메시지는 최소 한번은 전달.
    * 헨드셰이킹 같은 연결 여부 확인하지 않고 전달하는 레벨
      > 헨드셰이킹? <br/>
      > 체널에 대한 정상적인 통신이 시작되기 전 하는 동작. <br/>
      > 두 개의 실체 간에 확립된 통신 체널 설정 과정.
      > Ex) <br/>
      > TCP 3방향 핸드셰이크<br/>
      > SMTP<br/>
      > TLS 핸드셰이크<br/>
      > WPA2 무선 → 4방향 핸드셰이크<br/>

  * QoS 2 : Level2 → Exactly once
    * 메시지는 반드시 한번 전달.
    * 핸드셰이킹을 함으로서 메시지가 정확히 한번만 가는 레벨.
    * Broker 가 PUBREC 을 받지 못해 Loss 가 일어날 수 있음.
    * Broker 는 이미 보냈다는 사실을 알고 있어 새로 보내지 않음.
