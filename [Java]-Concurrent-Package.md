### Java Thread 변화

---

**참고문헌**

[[Java] Thread와 Runnable에 대한 이해 및 사용법](https://mangkyu.tistory.com/258)

[[Java] Callable, Future 및 Executors, Executor, ExecutorService, ScheduledExecutorService에 대한 이해 및 사용법](https://mangkyu.tistory.com/259)

[[Java] CompletableFuture에 대한 이해 및 사용법](https://mangkyu.tistory.com/263)

[Guide to the Fork/Join Framework in Java](https://www.baeldung.com/java-fork-join)

---

**Java Thread Class**

![image](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/31107554-ebd9-4c58-a84d-2d2d647b0c7d/Untitled.png)

**Runnable과 Thread**

- 쓰레드 호출
    - start()로 호출: 새로운 쓰레드를 생성하여 task 실행
    - run()으로 호출: 별도의 쓰레드를 생성 X, 실행중인 쓰레드에서 메소드를 실행하는 것과 같다.
- Runnable: run() 메소드 하나만을 갖는 함수형 인터페이스, 익명 객체 및 람다로도 사용 가능.
- Thread: 별도의 클래스를 정의해야 함, 다른 클래스를 상속받을 수 없음, 더 많은 자원을 필요로 함.

![image](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/09686313-1d4f-4d6a-b743-4376da289750/Untitled.png)

- Runnable과 Thread의 한계
    - 지나치게 저수준의 API에 의존 → 쓰레드를 직접 생성 종료?
    - 값의 반환 불가, Runnable: cannot throw checked Exception
    - 매번 쓰레드 생성/종료 오버헤드 발생
    - 쓰레드 관리의 어려움

**Callable과 Future 및 Executor, ExecutorService, Executors**

- Callable
    - 결과 반환 가능(제네릭을 사용), 예외 throw 가능, call() 메소드 하나만 가짐.
- Future
    - Callable Task는 작업이 미뤄질 수 있음 → 실행 결과를 바로 받지 못하고 미래에 받게 되는데 이를 위한 것이 Future
        - get: 블로킹 방식으로 결과를 가져옴, 타임아웃 설정
        - cancel: 작업을 취소, 취소 여부를 반환

쓰레드 풀: 쓰레드를 그때그때 생성/종료하지 않고 미리 만들어 둔 뒤 재사용

![image](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5996188a-150f-42cb-87e0-592e24191cb4/Untitled.png)

- Executor
    - 쓰레드 풀의 구현을 위한 인터페이스
        - 등록된 작업을 실행(등록&실행 중 실행에만 관여)
    - 작업의 실행과 쓰레드의 사용 및 스케줄링을 해줌
- ExecutorService
    - 작업(Runnable, Callable) 등록을 위한 인터페이스
    - Executor 상속, 작업 등록 외 실행의 책임도 가짐
    - 라이프 사이클 관리 관련 기능: Executor의 상태 확인과 작업 종료 등
        - shutdown: 새로운 작업 받아들이지 X, 호출 전 작업들은 실행 후 종료(Graceful Shutdown)
        - shutdownNow: 이미 제출된 작업 interrupt, 대기중인 작업 목록 반환
        - shutdown(Now) - 실행중인 작업들에서 인터럽트 여부에 따른 처리 코드 X → 계속 실행
        - awaitTermination: shutdown 실행 후 지정한 시간동안 모든 작업이 종료될 때까지 대기, 모든 작업이 종료되었는지 여부 반환
    - 비동기 작업 관련 기능: 작업 진행을 추적할 수 있도록 Future 반환
        - submit: 실행할 작업 추가, 작업의 상태와 결과(Future)를 반환
        - invokeAll: 모든 결과가 나올 때까지 대기, 동시에 주어진 작업 모두 실행 → 끝나면 각각의 상태와 결과 List<Future> 반환
        - invokeAny: 동시에 주어진 작업 모두 실행 → 가장 빨리 완료된 작업의 결과 반환, 나머지 작업들은 cancel 처리?
- Executors
    - Executor, ExecutorService, Callable 등을 위한 factory 클래스
        - newFixedThreadPool: 고정된 쓰레드 개수를 갖는 쓰레드 풀 생성
        - newCachedThreadPool: 필요할 때 필요한 만큼의 쓰레드를 생성, 이미 생성된 쓰레드가 있다면 재활용 가능
        - newScheduledThreadPool: 일정 시간 뒤 또는 주기적으로 실행되어야 하는 작업을 위한 쓰레드 풀 생성
        - newSingleThread(Scheduled)Executor: 1개의 쓰레드만을 갖는 쓰레드 풀 생성


**Fork/Join 및 RecursiveTask**

- 사용 가능한 모든 프로세서를 사용하여 병렬 처리 속도를 높이는 프레임워크
    - Fork: 작업을 비동기식으로 실행할 수 있을 만큼 단순해질 때까지 더 작은 독립 하위 작업으로 재귀적으로 나누는 것
    - Join: 모든 하위 작업의 결과를 단일 결과로 결합
- ForkJoinPool
    - 쓰레드 풀의 상태와 성능에 대한 정보 제공, 작업 쓰레드 관리
    - 모든 하위 작업을 별도의 쓰레드로 생성 X
    - 각 쓰레드는 task를 저장하는 deque를 가짐 → 쓰레드의 workload balancing with work-stealing algorithm.
    - ***Work-Stealing 알고리즘***: free thread가 busy thread의 deque로부터 work를 steal하도록 하는 것. 쓰레드는 자신의 deque가 비었을 경우 다른 쓰레드의 deque의 tail 또는 global entry queue로 부터 task를 가져간다.
    - ***commonPool():*** default thread pool for every ForkJoinTask
- fork(): submits a task to a pool, but doesn’t trigger its execution
- join(): returns the result of the computation when it is done, allowing a task to wait for the completion of another one
- RecursiveTask: subclass of ForkJoinTask(ForkJoinPool에서 실행되는 task의 기본 type) which returns a value, task 로직을 정의한 compute 메소드를 가지고 있다.

**CompletableFuture**

- Future의 단점 및 한계
    - 외부에서 완료시킬 수 없음. get의 타임아웃 설정으로만 완료 가능
    - 블로킹 코드(get)를 통해서만 이후의 결과 처리 가능
    - 여러 Future 조합 불가 & 예외 처리 불가
- Completable Future
    - 기존의 Future 기반으로 외부에서 완료 가능.
    - 비동기 작업 실행
        - runAsync: 반환값 X
        - supplyAsync: 반환값 O
    - 작업 콜백
        - thenApply: 반환 값 받아 다른 값 반환
        - thenAccept: 반환 값 받아 값 반환 X
        - thenRun: 반환 값 받지 않고 다른 작업 실행
    - 작업 조합
        - thenCompose: 두 작업이 이어서 실행되도록 조합, 앞선 작업의 결과 받아서 사용 가능
        - thenCombine: 두 작업 독립 실행, 둘 다 완료되었을 때 콜백
        - allOf: 여러 작업 동시 실행, 모든 작업 결과에 콜백
        - anyOf: 여러 작업들 중 가장 빨리 끝난 하나의 결과에 콜백
    - 예외 처리
        - exeptionally: 발생한 에러를 받아서 예외 처리
        - handle, handleAsync: 결과값이나 에러를 받아서 처리 → 에러가 아닌 경우도 처리 가능