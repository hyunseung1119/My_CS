# 컴퓨터 구조 (Computer Architecture)

컴퓨터가 어떻게 동작하는지, 하드웨어 구성 요소들이 어떻게 협력하는지를 이해하는 영역입니다.

---

## 왜 컴퓨터 구조를 배워야 하는가?

> "소프트웨어를 잘 짜려면 하드웨어를 이해해야 한다."

- 코드가 느린 이유를 근본적으로 이해할 수 있다
- 캐시 미스, 메모리 병목, I/O 지연의 원인을 진단할 수 있다
- 최적화와 성능 튜닝의 방향을 잡을 수 있다
- 운영체제, 컴파일러 동작 방식의 기반이 된다

---

## 학습 로드맵

```
[CPU 구조] ──────────────────────────────────────┐
  ALU, CU, 레지스터                               │
  명령어 사이클 (Fetch-Decode-Execute)             │
  파이프라이닝, 분기 예측                           │
  슈퍼스칼라, CISC vs RISC                         │
                                                  │
[CPU 성능] ──────────────────────────────────────┤
  클럭, IPC, 멀티코어                              │
  하이퍼스레딩, SIMD/MIMD                          │  컴퓨터 구조
  암달의 법칙                                      │
                                                  │
[캐시 메모리] ────────────────────────────────────┤
  L1/L2/L3 계층                                   │
  히트/미스, 지역성                                │
  교체 정책, 일관성                                │
                                                  │
[메모리 계층] ────────────────────────────────────┤
  레지스터 → 캐시 → RAM → SSD → HDD              │
  DRAM vs SRAM, 가상 메모리                       │
                                                  │
[I/O 시스템] ────────────────────────────────────┘
  Polling / Interrupt / DMA
  디스크 구조, SSD vs HDD
  RAID, I/O 스케줄링
```

---

## 목차

| 파일 | 주제 | 핵심 키워드 |
|------|------|-------------|
| [cpu/cpu-architecture.md](cpu/cpu-architecture.md) | CPU 구조 | ALU, CU, 파이프라인, RISC/CISC |
| [cpu/cpu-performance.md](cpu/cpu-performance.md) | CPU 성능 | 클럭, IPC, 멀티코어, 암달의 법칙 |
| [memory/cache-memory.md](memory/cache-memory.md) | 캐시 메모리 | L1/L2/L3, 지역성, LRU |
| [memory/memory-hierarchy.md](memory/memory-hierarchy.md) | 메모리 계층 | DRAM/SRAM, 가상 메모리 |
| [io/io-system.md](io/io-system.md) | I/O 시스템 | DMA, RAID, SSD vs HDD |

---

## 빠른 핵심 요약

```
CPU = ALU (계산) + CU (제어) + 레지스터 (임시 저장)

명령어 사이클:  Fetch → Decode → Execute → Write Back
파이프라인:     여러 명령어를 단계별로 중첩 실행 (조립 라인)
캐시:           느린 RAM을 보완하는 빠른 임시 저장소
메모리 계층:    빠를수록 비싸고 용량이 작다
I/O:            CPU가 직접 vs 인터럽트 vs DMA로 데이터 전송
```

---

## 학습 후 더 깊이 볼 주제

- **운영체제 (Operating Systems)**: 가상 메모리, 스케줄링
- **컴파일러 (Compiler)**: 어셈블리, 최적화
- **임베디드 시스템**: ARM, RISC-V
- **클라우드 인프라**: NUMA 아키텍처, 서버 설계
