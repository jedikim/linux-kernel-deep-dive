## 일차 자료 {#primary}

- [리눅스 커널 소스 v7.3](https://github.com/torvalds/linux/tree/v7.3): 이 책이 인용한 모든 코드의 출처.
- [docs.kernel.org](https://docs.kernel.org/): 소스 트리의 `Documentation/` 디렉터리를 HTML로 빌드해 공개하는 공식 문서.
- [lore.kernel.org](https://lore.kernel.org/): 리눅스 개발 메일링 리스트 보관소. 대부분의 리스트를 [수십 년 전 메시지부터 모두 보관하므로](https://www.kernel.org/lore.html), 패치와 그 패치를 두고 오간 토론을 찾아 읽을 수 있습니다.
- [man7.org](https://man7.org/linux/man-pages/): 시스템 콜과 커널 인터페이스의 매뉴얼 페이지.
- [elixir.bootlin.com](https://elixir.bootlin.com/linux/v7.3/source): 식별자가 어디에 정의되어 있고 어디에서 쓰이는지 찾아 주는 교차 참조 소스 브라우저.

## 변화를 따라가는 곳 {#news}

- [LWN.net 커널 색인](https://lwn.net/Kernel/Index/): LWN의 커널 기사를 주제별로 모은 색인. 커널 설계에 관한 논의와 그 배경을 알아보기에 가장 좋습니다.
- [Kernel Newbies: LinuxVersions](https://kernelnewbies.org/LinuxVersions): 버전별로 변경 사항을 정리한 페이지 목록. 각 페이지가 그 버전에 추가된 주요 기능을 요약합니다.
- [kernel.org](https://www.kernel.org/): 메인라인, 안정 버전, 장기 지원 버전의 현재 목록.

## 강의와 글 {#articles}

- Kernel of Linux 강의 교안. 공개SW 역량프라자 OLC의 모델 커리큘럼 과정에서 교재로 쓰입니다. CC BY 2.0 KR, © Korea OSS Promotion Forum, NIPA.
- [문c 블로그](http://jake.dothome.co.kr/): 커널 소스를 함수 단위로 읽어 가며 해설한 한국어 글 모음. [선점과 컨텍스트 스위치](http://jake.dothome.co.kr/preemption/), [틱 디바이스](http://jake.dothome.co.kr/tick-device/), [top-half와 bottom-half](http://jake.dothome.co.kr/two-part-interrupt-handler/), [우선순위 역전과 상속](http://jake.dothome.co.kr/priority-inheritance/), [RCU](http://jake.dothome.co.kr/rcu/)를 다룬 글은 이 책의 내용과 관련이 깊습니다.
- [linux-insides](https://github.com/0xAX/linux-insides): 실제 소스 코드를 인용해 부팅, 인터럽트, 시스템 콜, 타이머가 어떻게 동작하는지 설명하는 책.
- [Linux Kernel Labs](https://linux-kernel-labs.github.io/refs/heads/master/): 리눅스 커널 강의 자료와 실습 과제. 그중 [SMP 강의](https://linux-kernel-labs.github.io/refs/heads/master/lectures/smp.html)는 동시성을 처음 공부할 때 읽기 좋습니다.
- Eli Bendersky, [Launching Linux threads and processes with clone](https://eli.thegreenplace.net/2018/launching-linux-threads-and-processes-with-clone/): 스레드와 프로세스가 모두 `clone`으로 만들어지고 넘기는 플래그만 다르다는 것을 예제 코드로 보여 줍니다.
- Jiannan Ouyang, [Kernel Level Concurrency: Locks and Kernel Preemption](http://people.cs.pitt.edu/~ouyang/20150225-kernel-concurreny.html): 커널에서 동시성이 생기는 원인으로 SMP, 커널 선점, 인터럽트 세 가지를 들고, 원인별 보호 수단으로 락, 선점 끄기, 인터럽트 끄기를 하나씩 설명합니다.
- Matt Fleming, [Linux kernel preemption and the latency-throughput tradeoff](https://www.codeblueprint.co.uk/2019/12/23/linux-preemption-latency-throughput.html): 세 가지 선점 모델에서 지연 시간과 처리량을 직접 측정해 비교한 글.
- Alex Dzyoba, [Basic x86 interrupts](https://alex.dzyoba.com/blog/os-interrupts/): 작은 커널에서 IDT와 PIC를 직접 설정해 보는 글.
- [Interactive map of Linux kernel](https://makelinux.github.io/kernel/map/): 커널 서브시스템과 주요 함수를 한 장에 그린 지도.
- Brendan Gregg, [Linux Performance](https://www.brendangregg.com/linuxperf.html): 커널 구성 요소별로 관측 도구를 정리한 지도와 각 도구의 사용법.

## 책 {#books}

- Robert Love, *Linux Kernel Development* (3판, 2010). 커널 전반을 다루는 입문서. [리눅스 2.6 커널](https://www.informit.com/store/linux-kernel-development-9780672329463) 기준이라 코드는 오래되었지만, 개념 설명은 지금 읽어도 좋습니다.
- Daniel P. Bovet, Marco Cesati, *Understanding the Linux Kernel* (3판, 2005).
- Wolfgang Mauerer, *Professional Linux Kernel Architecture* (2008).
- Michael Kerrisk, *The Linux Programming Interface* (2010). 유저 공간에서 본 커널 인터페이스.
- Paul E. McKenney, [*Is Parallel Programming Hard, And, If So, What Can You Do About It?*](https://mirrors.edge.kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.html): [RCU의 공동 고안자](https://github.com/torvalds/linux/blob/v7.3/Documentation/RCU/RTFP.txt#L485-L502)가 쓴 병렬 프로그래밍 책. 무료로 공개되어 있습니다.
- Brendan Gregg, *Systems Performance* (2판, 2020), *BPF Performance Tools* (2019).
