### Java Thread Class

---

**참고문헌**

[Class Thread](https://docs.oracle.com/en/java/javase/20/docs/api/java.base/java/lang/Thread.html)

---

**Thread Class**

- thread Class의 constructor나 Thread.Builder를 통해 생성
- 쓰레드를 start: run 메소드를 실행하도록 예약하는 것. 새 쓰레드는 생성 쓰레드와 병렬적으로 실행된다.
- identifier: 쓰레드가 생성될 때 만들어지며 값을 바꿀 수 없다.
  <br/> name: 쓰레드가 생성될 때 명시할 수 있으며 후에 바꿀 수 있다.

**Platform threads**

- 커널 스레드와 1:1로 매핑
- 운영체제에 의해 관리되는 큰 스택과 다른 자원들을 가짐. → 모든 유형의 작업을 실행할 수 있지만, 제한된 자원일 수 있다. (자원의 절대적 양은 한정적이므로)
- 자동으로 생성되는 스레드 이름을 기본으로 가진다.
  - 데몬과 비데몬 스레드로 지정
  <br/> * 데몬 스레드: background에서 실행되는 낮은 우선순위를 가진 스레드, 주로 보조적인 역할 담당 (ex. GC) 사용자 스레드가 모두 종료되면 자동으로 종료.
  <br/> * 비데몬 스레드: 사용자 스레드, foreground에서 실행되는 높은 우선순위를 가진 스레드.
    - JVM 시작: 하나의 비데몬 쓰레드(어플의 메인 메소드를 부르는 쓰레드) 존재
    - 모든 시작된 비데몬 쓰레드가 종료되면 shutdown sequence 시작
    <br/> → 시작되지 않은 비데몬 쓰레드가 shutdown sequence가 시작되는 걸 막는 것은 아님.
- thread priority를 가지고 thread group의 일원

**Virtual threads**

- 일반적으로 user-mode thread(운영체제가 아니라 Java runtime에 의해 스케줄되는 스레드)
- 적은 자원을 요구, 하나의 JVM은 몇 백 만 개의 virtual 스레드를 가질 수 있음.
    - 종종 I/O 작업이 실행되기를 기다리며 block된 상태로 대부분의 시간을 보내는 작업에 적합
    - 장시간 실행되는 CPU intensive 작업에는 적합하지 X.
- 소수의 platform 스레드들을 carrier 스레드로 사용
    - Locking & I/O 작업 등을 통해 하나의 virtual thread에서 다른 것으로 re-schedule된다.
    - virtual thread에서 실행되는 code는 carrier thread에 대해 알지 못함
    - currentThread() 메소드는 항상 virtual thread의 Thread obj return
- default로 thread name을 가지지 않음, 이름이 설정되지 않은 스레드: getName returns empty string
- virtual thread는 데몬 스레드이므로 셧다운 과정이 시작되는 것을 막지 못함.
- 고정된 우선순위를 가짐
