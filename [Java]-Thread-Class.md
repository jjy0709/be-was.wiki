## Java Thread Class

**참고문헌**

[Class Thread](https://docs.oracle.com/en/java/javase/20/docs/api/java.base/java/lang/Thread.html)
[Understanding the Java Thread Model](https://www.developer.com/design/understanding-the-java-thread-model/)

---

### Thread Class

- subset of code, execute simultaneously with other subsets of same program.
- thread Class의 constructor나 Thread.Builder를 통해 생성
- 쓰레드를 start: run 메소드를 실행하도록 예약하는 것. 새 쓰레드는 생성 쓰레드와 병렬적으로 실행된다.
- identifier: 쓰레드가 생성될 때 만들어지며 값을 바꿀 수 없다.
  <br/> name: 쓰레드가 생성될 때 명시할 수 있으며 후에 바꿀 수 있다.

### Platform threads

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

### Virtual threads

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

## Multithreading

### Definition
several sequences of control -> capable of several independent actions at same time.

### Solaris Environment(Earlier Release)
- Java runtime used green threads(user-level threads library)
- green: user-level & Solaris sys: only one green -> many-to-one threading impl
    - Java apps could not interoperate with existing MT apps in Solaris environment
    - Java threads X run in parallel on multiprocessors
    - MT Java app could not harness true OS concurrency

### Benefits
- applications speed up
- full exploitation of parallel HW & effective use of multi-processor subsystem
- also benefits on uniprocessor systems(by improving the overlap of operations)
- Improved throughput, Superior app responsiveness(apps not block or wait, pending the completion of request)
- Minimize system resource usage
- Program structure simplification
- Better communication -> high-bandwidth, low-latency

### Models

***Many-to-One (Green Threads)***

- many user threads: one kernel thread
- App이 어떠한 수의 스레드라도 생성할 수 있다.
- 모든 스레드 활동은 유저 공간으로 제한되고, 한번에 한 스레드만 커널에 접근할 수 있다. -> OS는 only one schedulable entity를 알게 된다.
- limited concurrency & X exploit multiprocessors
![image](https://github.com/jjy0709/be-was/assets/48046928/e202172d-13a5-4069-8a55-78d51dec53f8)
<br/>

***One-to-One***
- one user thread: one kernel thread
- kernel은 App이 만든 모든 user-level thread를 알고 있으며 모든 스레드는 동시에 커널에 접근할 수 있다.
- 가장 큰 문제는 각 추가적인 스레드가 process에 "weight"을 가하기에 조심해야 한다는 것이다. => 대부분 스레드의 수를 제한
![image](https://github.com/jjy0709/be-was/assets/48046928/3f7d6cfa-42d1-48cd-ad65-37c17c4b5d1a)
<br/>

***Many-to-Many (Java on Solaris--Native Threads)***
- many user-level threads: many kernel-level threads
- avoid many of the limitations of 1:1 model & extend MT capabilities
- = two-level model, minimize programming effort / reducing cost & weight of thread
- process가 너무 무겁고 부담을 지지 않는 선 내에서 가능한 많은 스레드를 가질 수 있다.
- 커널은 currently active한 thread들만 관리하면 된다.
![image](https://github.com/jjy0709/be-was/assets/48046928/a73442f9-24e4-4118-9e68-8beeb39613c3)

