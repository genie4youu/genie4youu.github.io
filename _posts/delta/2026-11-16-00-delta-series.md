---
title: 00. 델타로봇 픽앤플레이스 — 시리즈 목차
date: 2026-11-16 09:00:00 +0900
description: 3자유도 델타로봇이 투입 컨베이어의 부품을 흡착 그리퍼로 집어 배출 컨베이어의 상자에 넣는 셀을 MATLAB, Simulink, Stateflow, Simscape Multibody 로 처음부터 만든 과정을 기구학, 기구 모델, 관절 제어, 감독 제어기, 임피던스 그리핑, 검증 하네스 6편으로 정리한 연재 목차.
categories: [델타로봇, 목차]
tags: [delta-robot, matlab, simulink, stateflow, simscape-multibody, 목차]
mermaid: true
image:
  path: /assets/img/delta/02-scene.png
  alt: 투입 컨베이어의 부품을 집어 배출 컨베이어의 상자에 넣는 델타로봇 작업 셀
---

> **프로젝트:** [genie4youu/delta_pick_place](https://github.com/genie4youu/delta_pick_place) / MATLAB R2025b Update 5 / 확인일 2026-11-16

3자유도 델타 병렬로봇이 투입 컨베이어의 부품을 흡착 그리퍼로 집어 배출 컨베이어의 상자에 넣는 셀을 MATLAB, Simulink, Stateflow, Simscape Multibody 로 처음부터 만들었다. 기구학에서 시작해 관절 제어, Stateflow 감독 제어기, 접촉과 임피던스 그리핑, 검증까지 한 단계씩 쌓는다. 연재의 편 번호는 프로젝트의 단계 번호와 같다.

![작업 셀](/assets/img/delta/02-scene.png)
_앞쪽 투입 컨베이어의 부품을 집어 뒤쪽 배출 컨베이어의 상자에 넣는다. 점선은 집기, 위로, 이동, 내려놓기 경로다_

## 이 연재가 다루는 문제

상위의 순서 제어(Stateflow)와 하위의 연속 제어(관절 제어, 힘 제어)가 한 시스템 안에서 어떻게 맞물리는가를 본다. 특히 흡착 컵이 자유 공간을 움직이다 부품에 닿는 순간, 위치 제어에서 힘 제어로 넘어가는 제어 모드 전환을 실제 모델에서 다룬다.

```mermaid
flowchart TD
    A["01 기구학: 각도와 위치"] --> B["02 기구 모델: Simscape Multibody"]
    B --> C["03 관절 제어: PID 대 ADRC"]
    C --> D["04 감독 제어기: Stateflow"]
    D --> E["05 임피던스 그리핑: 위치에서 힘으로"]
    E --> F["06 검증 하네스: 커버리지"]
```

앞 단계의 결과가 다음 단계의 기준이 된다. 02편의 Simscape 모델은 01편 순기구학과 비교해 검증하고, 03편 서보는 02편 기구를 플랜트로 쓰고, 04편 감독 차트는 03편 서보 위에 얹는다.

## 편 목록

| # | 글 | 다루는 질문 |
| --- | --- | --- |
| 01 | [기구학 — 관절각과 플랫폼 위치를 오가는 두 풀이](/posts/01-delta-kinematics/) | 다리 하나의 구속식에서 역기구학과 순기구학을 경우 나누기 없이 풀 수 있는가 |
| 02 | [Simscape Multibody 로 닫힌 고리 기구 짓기](/posts/02-delta-mechanism/) | 평행사변형 다리를 어떤 조인트로 지어야 이동도가 정확히 3 인가 |
| 03 | [관절 제어 — 식별한 모델로 PID 와 ADRC 비교, 그리고 앞먹임](/posts/03-delta-joint-control/) | 같은 대역폭, 같은 앞먹임에서 두 제어기는 어떻게 다른가 |
| 04 | [Stateflow 감독 제어기 — 순서 제어가 연속 제어와 만나는 곳](/posts/04-delta-supervisor/) | 동작 시작, 도착 판정, 흡착 확인, 이상 정지를 어디서 판정하는가 |
| 05 | [접촉과 임피던스 그리핑 — 닿는 순간 위치 제어에서 힘 제어로](/posts/05-delta-impedance-gripping/) | 부품 높이가 달라도 같은 힘으로 누르고, 전환 순간 지령이 끊기지 않는가 |
| 06 | [검증 하네스 — 커버리지 도구 없이 기록으로 상태와 전이를 센다](/posts/06-delta-coverage-harness/) | 감독 차트의 모든 State 와 Transition 을 시험이 한 번 이상 지나가는가 |

## 단계별 결과

| 단계 | 결과 |
| --- | --- |
| 01 기구학 | 논문 수치 예제 4개와 일치 (관절각 0.06°, 위치 0.6 mm 기준) |
| 02 기구 모델 | Simscape 모델의 플랫폼 위치가 순기구학과 7e−11 m 안에서 같다 (기준 1 µm) |
| 03 관절 제어 | 식별 모델로 설계한 ADRC 는 이동 중 최대 오차 0.64 mm, 놓는 점 0.0001 mm. PID 의 놓는 점 0.199 mm 는 기준(0.1 mm) 미달이고 결과 그대로 기록했다 |
| 04 감독 제어기 | 시나리오 9개(재시도, 낙하, 비상정지, 리셋, 정지, 추종 경고)의 상태 순서가 기대와 같다. 03 서보에 얹으면 사이클 0.97 s |
| 05 임피던스 그리핑 | 부품 높이가 ±5 mm 달라도 같은 10 N 으로 누른다. 위치와 힘 제어 전환 순간 지령 튐은 0.002 mm, 1.7 mm/s (기준 0.1 mm, 5 mm/s) |
| 06 검증 하네스 | 기록으로 센 상태 26/26, 전이 30/30. 빈칸이던 추종 경고는 위치 이탈 시나리오로 메웠다 |

## 쓴 제품과 쓰지 않은 제품

| | 제품 |
| --- | --- |
| 썼다 | MATLAB, Simulink, Stateflow, Simscape, Simscape Multibody, Control System Toolbox, System Identification Toolbox (R2025b) |
| 쓰지 않았다 | Robotics System Toolbox, Simulink Test, Simulink Coverage, Simulink Design Verifier, Embedded Coder |

쓰지 않은 제품은 설치돼 있지 않다. 그래서 기구학은 01편에서 직접 짰고, 시험은 `matlab.unittest` 와 `assert` 로 하며, 커버리지 집계는 06편에서 시뮬레이션 기록으로 직접 센다. Mechanics Explorer 의 3D 화면과 동영상 녹화도 쓰지 않았다. 녹화 중 PC 가 멈춰서, 3D 그림은 시뮬레이션 출력으로 보이지 않는 창에서 정적으로 그렸다.

## 저장소에서 보기

| 폴더 | 내용 |
| --- | --- |
| [`src/+delta/`](https://github.com/genie4youu/delta_pick_place/tree/main/src/%2Bdelta) | 기구학, 동역학, 제어기 파라미터, 시나리오, 커버리지 집계 함수 |
| [`models/`](https://github.com/genie4youu/delta_pick_place/tree/main/models) | Simulink 모델과 단계별 사양 |
| [`scripts/`](https://github.com/genie4youu/delta_pick_place/tree/main/scripts) | 모델 빌드, 식별, 설계, 시험 실행 |
| [`tests/unit/`](https://github.com/genie4youu/delta_pick_place/tree/main/tests/unit) | 단위검사와 시나리오 시험 |
| [`docs/stages/`](https://github.com/genie4youu/delta_pick_place/tree/main/docs/stages) | 단계별 이론, 설계와 구현, 결과 문서 |
| [`docs/DECISIONS.md`](https://github.com/genie4youu/delta_pick_place/blob/main/docs/DECISIONS.md) | 설계 결정과 그 이유 |

프로젝트를 연 뒤 기구학과 단위검사는 이렇게 돌린다.

```matlab
p = delta.params();
theta = delta.ik([0.3; 0.5; -1.1], p);   % 플랫폼 위치(m) -> 관절각(rad)
pos   = delta.fk(theta, p);             % 관절각 -> 플랫폼 위치
runtests('tests/unit')                  % 단위검사
```

## 함께 읽을 연재

| 연재 | 이어지는 곳 |
| --- | --- |
| [ADRC](/posts/00-adrc-series/) | 03편의 확장 상태 관측기와 대역폭 파라미터화 |
| [다축 제어](/posts/00-multiaxis-series/) | 03편의 관절 결합과 다축 동역학 앞먹임 |
| [다중 모드 제어](/posts/00-multimode-series/) | 04편의 감독 제어, 05편의 무충격 전환과 위치, 힘 제어 |
| [Stateflow](/posts/00-stateflow-series/) | 04편의 계층과 병렬 State, 06편의 커버리지 |
| [실내 배송 AMR](/posts/00-amr-series/) | 같은 도구로 만든 다른 프로젝트. Stateflow 감독 제어기를 이동 로봇에 쓴 경우 |

## 참고

- [프로젝트 공개 저장소](https://github.com/genie4youu/delta_pick_place)
- [R. L. Williams II, The Delta Parallel Robot: Kinematics Solutions, Ohio University, 2016](https://people.ohio.edu/williams/html/PDF/DeltaKin.pdf)
- [Adept s650H Quattro User Manual, robot specifications (Adept cycle)](https://www.manualsdir.com/manuals/753805/adept-s650h-quattro.html?page=91)
- [공개 출처 목록](https://github.com/genie4youu/delta_pick_place/blob/main/docs/references/sources.md)
