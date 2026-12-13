# VIRT, RES, SHR

- VIRT, RES, SHR는 top이나 htop에서 프로세스의 메모리 사용량을 보여 주는 세 가지 열이다
- 메모리 커밋은 운영체제가 프로세스에 메모리를 쓰겠다고 약속해 준 양을 뜻한다

**가상 메모리**

- 프로세스는 물리 메모리를 직접 보지 않는다
- 운영체제가 프로세스마다 독립된 가상 주소 공간을 주고 실제로 값을 쓰는 순간에 그 주소를 물리 메모리의 한 페이지(보통 4KB)에 연결한다
- VIRT, RES, SHR의 차이는 모두 여기서 나오는 개념이다

</br>

## VIRT, RES, SHR

**VIRT(Virtual)**

- VIRT은 프로세스가 가상 주소 공간에서 예약해 둔 총량을 의미한다
- 여기에는 실제로 쓰는 메모리뿐 아니라 다음 항목도 모두 들어간다
    - 매핑만 해 두고 아직 건드리지 않은 영역
    - 로드된 공유 라이브러리
    - mmap한 파일
    - 스왑으로 밀려난 페이지
- 그래서 VIRT는 보통 매우 크게 나온다
- Node.js 프로세스가 수 GB로 보이는 것도 흔한 일이며, 이 수치만으로는 메모리 문제를 판단하기 어렵다

**RES(Resident)**

- RES는 지금 실제로 물리 메모리에 올라와 있는 양을 의미한다
- 힙에 쓴 데이터, 스택 그리고 실제로 접근해서 올라온 공유 라이브러리 페이지가 모두 포함된다
- 해당 프로세스가 지금 RAM을 얼마나 먹고 있는가에 가장 가까운 지표

**SHR(Shared)**

- SHR은 RES 중에서 다른 프로세스와 공유될 수 있는 부분이다
- 대표적으로 `libc` 같은 공유 라이브러리의 코드 페이지와 공유 메모리가 있다
- SHR은 RES에 포함된 값이므로 VIRT와 RES 에 더하면 안된다

</br>

## 메모리 커밋

- 커밋은 운영체제가 이 프로세스가 이 메모리를 나중에 쓰면 내줄 수 있다고 보장해준 양을 의미한다
- VIRT가 단순히 주소 공간의 크기라면, 커밋은 물리 메모리와 스왑을 합친 한도에 대해 약속한 양에 가깝다
- OS 마다 약속을 다루는 방식이 다르다
    - Linux는 기본적으로 오버커밋(overcommit)을 허용한다, `vm.overcommit_memory` 설정에 따라 물리 메모리보다 많은 양을 약속해 줄 수 있다
    - Windows는 커밋 한도(commit limit = RAM + 페이지 파일)을 엄격히 관리한다, 한도가 넘는 커밋 요청은 실패한다

**페이지 폴트**

- 커밋해도 물리 메모리는 첫 접근때 배정된다
- 폴트는 오류가 아닌 정상 경로이며 커널 문서는 정상 원인으로 Lazy Allocation, Copy-on-Write, 스왑 아웃된 프레임을 이야기한다
- minor fault는 디스크 읽기 없이 해결되는 폴트이다
- major fault는 디스크에서 읽어와야 하는 폴트이다
- 커밋은 한도에 대한 장부를 의미하고 페이지 폴트가 실제 RAM 배정을 의미한다

**페이지 테이블**

- 가상주소를 (페이지 번호, 오프셋)으로 나누고, 페이지 번호만 번역한다, 단위는 4KB이다
- 계층은 PGD -> P4D -> PUD -> PMD -> PTE 이다, 4단계 구성에서는 P4D가 생략된다
- 계층으로 만드는 이유는 안 쓰는 넓은 영역을 상위 엔트리 하나로 없음 표시해서 테이블 메모리를 아끼기 위해서이다
    - 평평한 1단 테이블이면 주소 공간 전체 몫을 다 들고 있어야 한다
- 번역 결과는 TLB에 캐시된다. TLB에 없으면 테이블을 따라 내려가는 page walk가 일어난다
- 페이지 테이블 자체도 메모리를 쓴다

</br>

### 컨테이너 기반

- 컨테이너 기반은 `cgroup` 이 세는 값이 `RSS` 가 아니다
    - RSS: Resident Set Size, 프로세스 하나가 지금 RAM에 올려 둔 양
- `memory.current` 에는 anonymous 메모리(변수, 객체, Buffer 처럼 파일과 연결되지 않는 메모리), page cache, 커널 자료구조가 모두 들어간다
    - memory.current: 커널이 컨테이너 단위로 센 메모리 총량
- `memory.max`에 닿으면 커널이 먼저 회수(캐시를 버리고 자리 만듦)하고, 그래도 안되면 OOM Kill을 한다
- `memory.high`를 넘으면 프로세스를 느리게 만드는 throttle만 하고 OOM은 부르지 않는다
- 한도 512MB 컨테이너에서도 `os.totalmem()`(Node가 알려주는 전체 메모리)은 7852MB 였다. 컨테이너 한도를 모른다는 뜻이며 반면 `process.constrainedMemory()`(Node가 cgroup 한도를 읽어 알려주는 값)는 512로 `memory.max`와 일치했다
- 파일 200MB를 썼을 때는 `memory.current`는 +200MB가 됐고, 프로세스 RSS는 그대로였다
    - 파일 캐시는 프로세스 장부에는 안 잡힌다
- 한도에 닿는 것과 OOM 은 다르다
    - 캐시가 많을 땐 `memory.events` (한도 도달, OOM 횟수를 세는 카운터) 의 max 가 551번 올랐지만 oom은 0이었다
    - 커널이 캐시를 200 -> 97MB 로 줄여 자리를 냈기 때문이다
    - 반면 anonymous 메모리는 원본이 디스크에 없어 버릴 수 없으니, 한도를 넘자 즉시 OOMKilled=true, exit 137(강제 종료 신호 SIGKILL로 끝났다는 종료 코드)로 죽었다
- ECS/Fargate 는 Task 레벨 cpu/memory가 필수이고 hard limit 이다
    - 컨테이너 memory를 넘으면 "the container is killed"라고 나온다

</br>

### Java 기준

- 컨테이너 한도 기준 기본값은 `MaxRAMPercentage=25`(힙 최대를 한도의 몇 % 로 잡을지) 이다
- 그래서 512MB 컨테이너는 힙이 128MB, 2GB 컨테이너는 512MB 만 쓴다
    - `-XX: -UseContainerSupport`(JVM의 컨테이너 한도 인식 기능) 을 끄면 한도를 무시하고 VM RAM 의 25% (1964MB) 로 계산한다
- NMT(Native Memory Tracking, JVM이 자기 메모리를 영역별로 집계해 보여주는 진단 기능)로 보면 reserved(주소만 예약, VIRT 쪽)와 committed 즉 커밋한 양을 보여준다

</br>

### Node 기준

- V8 힙 한도는 컨테이너 한도를 따라가고, 대략 한도의 50% 안팎이다
- Buffer(바이너리 데이터를 담는 Node 객체)를 500MB까지 써도 힙 한도(268MB)와 무관하게 늘어나다 cgroup 한도에서 SIGKILL 을 받는다
    - Buffer는 external 메모리 (V8 힙 바깥에 C++ 쪽이 직접 잡는 메모리)라서 그렇다
- `--max-old-space-size` (V8 힙 상한 옵션)는 JS 객체 힙만 막는다

**메모리가 지나가는 계층**

- `Buffer.allocUnsafeSlow(64KB)` 한 줄이 실제로 RAM을 받기까지 네 계층을 거친다

```text
JS 코드             Buffer.allocUnsafeSlow(65536)
   │
Node / V8          ArrayBuffer 백킹 스토어 요청 → process.memoryUsage().arrayBuffers 에 집계
   │ malloc(65536)
glibc malloc       자기가 이미 받아 둔 메모리에서 잘라 줌, 모자라면 커널에 요청
   │ brk / mmap (시스템 호출)
커널
```

- 이후 마지막 커널은 가상 주소만 배정했다가, 첫 쓰기 때 페이지 폴트가 발생하여 실제 물리 페이지를 배정한다
    - 이때 RSS 에 집계된다
- Node/V8 은 `arrayBuffers`, `external` 을 통해 메모리를 계산하고 이 값이 줄어드는 시점은 JS 객체가 GC되어 `free()`를 부를 때 줄어든다
    - 그 아래에서는 위 계층처럼 `glibc`, `malloc` 이 존재하고 이후 커널이 cgroup, memory.current 값으로 실제 Node 의 메모리 계산에 포함된다
        - `glibc` 가 `munmap`/`brk` 축소, 이 페이지를 더 안 쓴다고 커널에 알리는 호출을 하면 해당 값이 줄어든다
- 핵심은 Node의 값과 커널의 값 사이에 `glibc`가 끼어 있다는 점이다, `free()`가 불렸다고 커널 쪽 값이 줄어든다는 보장은 없다

> mmap 과 munmap 은 시스템 콜
>
> - 둘 다 프로세스의 가상 주소 공간에서 영역을 만들거나 없애는 함수
> - mmap : 주소 공간에 새 영역을 하나 만들어 달라는 요청
>     - 요청 시 커널 VMA(가상 메모리 영역 기록, /proc/self/maps 의 한 줄) 하나 추가
>     - 물리 메모리는 아직 할당하지 않음 → 처음 쓰기 (페이지마다) 시 page fault 가 발생하며 커널이 0으로 채운 4KB 물리 페이지를 붙임
> - munmap : 그 영역을 없애 달라는 요청
>     - 커널 VMA 삭제 + 페이지 테이블 항목 삭제 + 물리 페이지 즉시 해제
>     - munmap을 부르는 순간 RSS가 바로 줄어든다는 것이다

</br>

### 쿠버네티스 기준

- 메모리 limit(컨테이너가 쓸 수 있는 상한)은 커널 OOM Kill 로 나오게된다
- 미리 막는 게 아니라 넘는 순간 죽인다는 뜻이다
- request(이 컨테이너에 최소 이만큼 필요하다는 선언)는 주로 스케줄링(파드를 어느 노드에 놓을지 고르는 일)에 쓰인다
- QoS(request/limit 설정에 따라 붙는 등급)는 Guaranteed(request=limit), Burstable(request < limit), BestEffort(둘 다 없음) 이다
    - 노드가 압박을 받으면 BestEffort -> Burstable -> Guaranteed 순서로 쫓겨나고, request를 넘겨 쓰는 파드만 후보가 된다
- 노드 압박 eviction은 `memory.available = capacity - workingSet` 으로 판단한다
    - workingSet : 쿠버네티스가 "사용 중"으로 보는 메모리이며 `inactive_file`(최근에 안 쓴 파일 캐시)를 뺀 값이다
    - eviction: kubelet 이 파드를 정상 종료시킴, 컨테이너 OOM Kill 과는 다른 경로이다
- `emptyDir: medium: Memory`(RAM 위에 만드는 임시 디렉터리, tmpfs)에 쓴 파일은 컨테이너 메모리로 집계된다

**결국 메모리 한도를 아는 것의 기준은 커널(cgroup)뿐이고, 런타임은 그 한도를 읽고 자기 할당량을 정할 뿐이며, 그 몫 밖의 메모리는 아무도 막지않는다**

```

```
