---
title: 04. Stateflow 감독 제어기 — 순서 제어가 연속 제어와 만나는 곳
date: 2026-11-16 09:04:00 +0900
description: 픽앤플레이스 한 사이클의 이산 판단을 Stateflow 차트 하나에 모으고, 차트와 연속 제어 사이의 약속을 몇 개의 신호로 좁혔다. 계층, 병렬, 시간 논리, 충격 없는 정지 궤적을 쓰고, 시나리오 9개는 가벼운 플랜트로, 통합 시험 한 번은 03편 서보로 확인했다. 그래픽 배치가 논리를 바꾸는 경우와 나중에 더한 추종 경고 시나리오도 적는다.
categories: [델타로봇, 감독 제어]
tags: [delta-robot, stateflow, supervisory-control, simulink, matlab]
mermaid: true
image:
  path: /assets/img/delta/04-chart-top.png
  alt: 감독 차트 최상위. 왼쪽 Operation 영역에 Active 와 Faulted, 오른쪽 Safety 영역에 Monitoring 과 Tripped 가 병렬로 있다
---

> **프로젝트:** [genie4youu/delta_pick_place](https://github.com/genie4youu/delta_pick_place) / MATLAB R2025b, Simulink, Stateflow, Simscape Multibody / 확인일 2026-11-16
> **시리즈:** [목차](/posts/00-delta-series/) | 이전 → [03. 관절 제어 — 식별한 모델로 PID 와 ADRC 비교, 그리고 앞먹임](/posts/03-delta-joint-control/) | 다음 → [05. 접촉과 임피던스 그리핑 — 닿는 순간 위치 제어에서 힘 제어로](/posts/05-delta-impedance-gripping/)

03편의 서보는 「주어진 궤적을 1 mm 안에서 따라간다」까지만 한다. 언제 어디로 갈지, 부품을 집었는지, 문제가 생기면 어떻게 멈출지는 이산적인 판단이다. 이 편은 그 판단을 Stateflow 차트 하나에 모으고, 차트와 연속 세계 사이의 약속을 몇 개의 신호로 좁힌다.

결과부터 적는다. 시나리오 9개에서 상태 순서가 모두 기대와 같았다. 같은 차트를 03편 서보에 얹으면 한 사이클이 0.968 s 이고, 추종 오차는 최대 0.62 mm 로 경고 문턱 3 mm 의 1/5 이다. 그래픽 배치 검사는 위반 0 이다.

## 1. 순서 제어와 연속 제어를 나누는 선

차트와 연속 블록이 주고받는 신호는 다섯 묶음이다.

| 방향 | 신호 | 뜻 |
| --- | --- | --- |
| 차트 → 연속 | `move_id`, `p_tgt`, `T_move`, `profile` | 이번에는 여기로 이 시간에 가라. `move_id` 가 바뀌는 순간 새 동작 |
| 차트 → 연속 | `stop_req` | 지금 속도에서 부드럽게 멈춰라 |
| 연속 → 차트 | `at_target` | 궤적이 끝났고 오차 ≤ 0.1 mm, 속도 ≤ 1 mm/s |
| 연속 → 차트 | `phase` | 운반 동작의 1/3 지점들 (올림, 옆으로, 내림) |
| 연속 → 차트 | `trip` | 비상정지, 추종 오차, 과전류, 작업영역 이탈 중 하나의 코드 |

`at_target` 의 기준은 03편 서보의 정착 기준이다. 규칙은 하나다. **차트 안에는 식이 없다.** 5차 다항식, 기구학, 오차 계산, trip 분류는 모두 차트 밖 블록이 하고, 차트는 그 결과로 상태를 옮기기만 한다. 그래서 차트를 읽으면 순서만 보인다.

## 2. 계층과 병렬

```
Supervisor (병렬)
├─ Operation   순서 — Active (Off → Homing → Ready ⇄ Cycle → Stopping) ⇄ Faulted
│              Cycle(서브차트): ToPick → Descend → Grip → Carry → Release → Retract → Done
└─ Safety      감시 — Monitoring (Normal ⇄ Warning) ⇄ Tripped
```

- **계층**은 「어디서든 같은 일」을 한 번에 쓰게 해 준다. `Active → Faulted [fault_code ~= 0]` 하나가 Active 안의 모든 상태에서, 서브차트 Cycle 안쪽까지 작동한다. `Carry → Dropped [~vac_ok]` 도 같다. Lift, Transfer, Lower 중 어디서 떨어뜨려도 전이 하나로 잡힌다
- **병렬**은 감시를 순서와 떼어 놓는다. Safety 는 Operation 이 무엇을 하든 1 ms 마다 돈다. 실행 순서를 Safety 먼저로 정해, 같은 단계 안에서 Safety 가 쓴 `fault_code` 를 Operation 이 바로 읽는다
- **래치**: Tripped 는 원인이 사라져도 `cmd_reset` 전에는 풀리지 않는다. 비상정지 버튼을 놓았다고 로봇이 다시 움직이지 않는다

![차트 최상위](/assets/img/delta/04-chart-top.png)
_차트 최상위. 왼쪽 Operation, 오른쪽 Safety 가 병렬이다. Cycle 은 서브차트로 접혀 있다_

계층, 병렬, history 로 모드를 표현하는 일반론은 [다중 모드 제어 09편](/posts/09-stateflow-modes/)에, 같은 구조로 AMR 을 감독한 예는 [AMR 15편](/posts/15-amr-stateflow-supervisor/)에 있다.

## 3. 시간 논리

- `after(T, sec)`: 상태에 들어온 지 T 초. 흡착을 기다리는 시간(0.2 s), 놓은 뒤 기다림(0.05 s)에 쓴다
- `duration(조건)`: 조건이 연속으로 참이었던 시간. 경고는 「오차 3 mm 넘은 상태가 50 ms」, 해제는 「1 mm 밑이 200 ms」다

`duration` 덕에 순간적인 튐에는 반응하지 않고, 경고와 해제 사이에 문턱 차이(히스테리시스)를 둘 수 있다. 문턱과 체류시간으로 채터링을 막는 일반론은 [다중 모드 제어 04편](/posts/04-chattering-hysteresis-dwell/)에 있고, 시간 연산자 문법은 [Stateflow 문법 06편](/posts/06-sf-temporal-operators/)에 정리해 두었다.

## 4. 멈추는 법

Faulted 에 들어가면 궤적 생성기가 현재 위치, 속도, 가속도에서 시작해 0.1 s 안에 정지하는 5차 다항식을 만든다. 출발점의 속도와 가속도가 이어지므로 정지 명령 자체가 충격을 만들지 않는다. 흡착은 그대로 둬서 운반 중이던 부품을 떨어뜨리지 않는다. 사양에서 정한 방침이다.

## 5. 모델

```mermaid
flowchart TD
    ENV["Environment: 부품, 흡착 센서, 버튼, 고장 주입"] --> SUP["Supervisor: Stateflow 차트"]
    SUP --> TRJ["Trajectory: 5차 다항식, 운반, 정지"]
    TRJ --> PLT["Plant: 가벼운 플랜트 또는 03편 서보"]
    PLT --> MON["Monitor: 추종 오차, 도착, trip"]
    MON -- "at_target, phase, e_track, trip, 1 ms 뒤" --> SUP
    SUP -- "vac_cmd, 1 ms 뒤" --> ENV
    PLT -- "p_meas, 1 ms 뒤" --> ENV
```

| 블록 | 하는 일 |
| --- | --- |
| Environment | 시험 하네스. 부품 공급, 흡착 센서, 운전자 버튼, 시나리오의 고장 주입 |
| Supervisor | 차트 |
| Trajectory | 5차 다항식 이동, 운반(세 획을 겹친 03편 Adept cycle 모양), 정지 |
| Plant | Model 블록. 시나리오는 가벼운 플랜트, 통합 시험은 03편 서보 |
| Monitor | 추종 오차, 도착 판정, trip 코드 |

되먹임 네 신호와 Environment 입력 둘에 1 ms 지연을 둔다. 차트가 새 동작을 낸 단계에서 생성기는 이미 그 동작을 시작했으므로, 다음 단계의 차트가 보는 `at_target` 은 반드시 새 동작의 값이다. 이전 동작의 「도착」을 잘못 읽지 않는다.

**가벼운 플랜트를 따로 만든 이유.** 03편 서보는 한 번 돌리는 데 1분 남짓 걸려 시나리오를 반복하기에 무겁다. 그래서 03편 `delta_servo` 와 입력 5개, 출력 10개가 순서와 크기까지 같은 `delta_ideal_servo` 를 만들고, Plant 블록의 ModelName 만 바꾼다. 시나리오는 가벼운 플랜트로(한 번 10 s 남짓), 통합 시험은 03편 서보로(90 s) 한 번 돌린다. 대가는 있다. 가벼운 플랜트는 추종 오차가 0 이라 Safety 경고와 추종 오차 정지가 시나리오에서 나오지 않는다. 이 빈칸은 9절에서 다시 나온다.

## 6. 그래픽 배치가 논리를 바꾼다

Stateflow 에서 전이의 **모양**은 의미가 있다. 전이선이 부모 상태 밖으로 나가면 공통 조상이 바뀌어, 그 전이가 부모 상태를 나갔다 다시 들어가게 된다. 빌드 중 실제로 이 경고가 났다. 그래서 배치를 별도 단계로 두고, 배치 전후의 논리 서명(상태 라벨, 전이의 출발과 도착, 조건, 실행 순서, 데이터)을 비교한다.

초안에는 대각선 전이가 셋 있었다(Lift, Transfer, Lower → Dropped, Grip → GripFailed, Warning → Tripped). 그래픽 표준의 전이 종류(수평, 수직, 양방향, 외곽, 기본)에는 대각선이 들어갈 자리가 없다. 동작은 그대로 두고 구조를 바꿨다.

- Lift, Transfer, Lower 를 부모 상태 `Carry` 로, Normal 과 Warning 을 `Monitoring` 으로 묶었다
- 흡착 실패는 GripRetry 를 거쳐 GripFailed 로 간다
- Stopping 은 윗줄 끝에 두고 외곽 lane 으로 Ready 에 돌아간다

전이 30개가 모두 다섯 종류 중 하나가 됐고, 검사기 위반은 0 이다. 차트도 읽기 쉬워졌다. 「운반 중 어디서든 떨어뜨리면」이 전이 하나로 보인다.

![Cycle 서브차트](/assets/img/delta/04-chart-cycle.png)
_Cycle 서브차트. 윗줄이 정상 흐름이고, 아래에 GripFailed, GripRetry, Dropped 가 있다_

배치는 함수 하나(`delta.supervisorChartLayout`)에 표로 적혀 있다. 상태 크기는 라벨에서 정한다(높이 = 16 × 줄 수 + 16, 너비 ≥ 글자당 6.6 px + 30). 한쪽 끝을 옮기면 Stateflow 가 다른 끝을 다시 놓는 일이 있어, 실제 끝점이 요청 위치 1.5 px 안에 올 때까지 반복하고 안 되면 오류로 멈춘다. 검사기 `study.stateflow.inspectGraphicalLayout` 은 상태 겹침, 라벨 잘림과 겹침, 관계없는 상태를 지나는 전이, 부모 밖으로 나가는 전이 같은 표준의 완료 기준을 코드로 옮긴 것이다. 배치 자동화를 시작한 과정은 [Stateflow 레이아웃 자동화 01편](/posts/01-sflayout-why-graphics/)에 있다.

## 7. 시나리오 시험

가벼운 플랜트 위에서 시나리오 8개를 돌렸다(실행일 2026-11-13, 그 시점 단위검사 30개 통과).

- **시나리오 1, 정상 3개**: Homing → Ready → Cycle × 3 → Ready. 사이클 0.882 s (기준 ≤ 1.0 s), 3개 놓음, 경고 0
- **시나리오 2, 부품 늦게 도착**: Ready 에서 기다렸다가 부품이 온 1.500 s 에 ToPick
- **시나리오 3, 첫 흡착 실패**: Grip → GripRetry → Grip → Lift 로 재시도 1회 뒤 계속, 놓음 1
- **시나리오 4, 흡착 두 번 실패**: GripRetry → GripFailed → Faulted, `fault_code` 2, 집는 점에서 1 mm 안에 정지
- **시나리오 5, 운반 중 부품 떨어짐**: 1 ms 뒤 Faulted, `fault_code` 3. 2.72 m/s 에서 0.099 s 에 정지
- **시나리오 6, 운반 중 비상정지**: 1 ms 뒤 Faulted, 0.099 s 에 정지, 흡착 유지. 그 뒤 기준 위치 변화 0
- **시나리오 7, 비상정지 해제(0.3 s)와 리셋(0.1 s 뒤)**: Faulted → Off → Homing → Ready → Cycle → Ready. 들고 있던 부품은 제거하고 다음 부품은 놓는다
- **시나리오 8, 두 번째 운반 중 정지 버튼**: 그 사이클을 끝낸 뒤 Stopping → Ready. 세 번째 부품은 시작하지 않는다

![시나리오별 활성 상태](/assets/img/delta/04-scenario-timelines.png)
_시나리오 1~8 의 활성 상태(가벼운 플랜트). 위쪽이 정상 흐름, 아래쪽 주황 구간이 고장과 복구다_

시험이 결함을 잡는지도 확인했다. 차트의 재시도 한도를 2 에서 3 으로 바꾸면(메모리에서만, 저장하지 않음) 시나리오 4 가 순서, 원인 코드, 멈춘 위치 세 군데에서 실패한다. 그래픽 시험은 Release 를 Carry 위로 옮긴 차트에서 위반을 잡는지 본다. 운반 중(Lift, Transfer, Lower) 흡착이 꺼진 샘플은 모든 시나리오에서 0 이다.

## 8. 03편 서보에 얹기

시나리오 1 을 Plant 만 03편 서보(ADRC)로 바꿔 돌렸다. 상태 순서가 같고, 도착 판정이 모두 성립했고, 경고 없이 3개를 놓았다. 사이클은 0.968 s, 0.970 s 다. 가벼운 플랜트(0.882 s)보다 긴 것은 도착 판정(0.1 mm)을 기다리기 때문이다. 03편 서보 파일은 바뀌지 않았다. ModelName 은 메모리에서만 바꾸고 저장 없이 닫았다.

![통합 시험](/assets/img/delta/04-integration.png)
_같은 차트를 03편 서보로. 위는 상태 순서, 아래는 추종 오차다. 최대 0.62 mm 로 경고 문턱(3 mm)의 1/5 이다_

## 9. 나중에 더한 추종 경고 시나리오

5절의 대가가 06편에서 빈칸으로 드러났다. [06편](/posts/06-delta-coverage-harness/)의 커버리지 집계가 모든 시나리오를 세어 보니 Warning 상태와 그 두 전이가 한 번도 판정을 받지 않았다. 가벼운 플랜트는 오차가 0 이고, 03편 서보의 정상 운전도 문턱의 1/5 이다. 그래서 2026-11-16 에 사양을 바꿔(「변경 1」) 시나리오 9 를 더했다.

오차를 만드는 방법은 이렇게 골랐다. 시나리오의 Environment 가 위치 이탈 `p_dev` 를 내고, Sum 블록 `Deviation` 이 그것을 **서보에 들어가는 기준에만** 더한다. Monitor 는 원래 기준과 비교하므로 추종 오차는 이탈 크기와 같다. 이탈은 다른 고장처럼 위치(운반 중 y = 0 통과)로 건다. 짧은 이탈(경고하면 안 된다)과 긴 이탈(경고했다가 복귀)을 둘 다 넣어 `duration` 조건의 양쪽을 본다. 차트는 바뀌지 않았다.

버린 방법도 적어 둔다.

- 서보 출력에 더하기: 관절각과 위치가 어긋나고 Environment 의 위치 판정까지 흔들린다
- 03편 서보의 외란 입력에 힘 넣기: 가벼운 플랜트를 바꿔야 하고, 한 번에 1분 남짓 걸리고, ADRC 가 외란을 지워 힘 크기를 따로 맞춰야 한다

결과는 이렇다.

- **짧은 이탈**: 최대 5.000 mm, 3 mm 위에 17 ms (< 50 ms). 경고 없음
- **긴 이탈**: 1.985 s 에 3 mm 를 넘고 2.036 s 에 Warning (51 ms). 2.088 s 에 1 mm 아래로 내려가고 2.289 s 에 Normal (201 ms)
- **운전은 계속된다**: 정상 2 사이클, 고장과 정지 없음, 사이클 0.881 s (시나리오 1 도 같은 잣대로 0.881 s)
- **결함 심기**: `T_WARN` 을 0 으로 바꾸면 경고가 14번 켜졌다 꺼지고, 0.01 로 바꾸면 짧은 이탈에도 경고한다. 둘 다 시험이 실패한다

1 ms 차이(51, 201 ms)는 차트가 추종 오차를 한 샘플 늦게 읽어서 생긴다(5절의 지연).

![추종 경고 시나리오](/assets/img/delta/04-s9-tracking-warning.png)
_왼쪽 짧은 이탈은 3 mm 위에 17 ms 있다 내려와 경고가 없다. 오른쪽 긴 이탈은 51 ms 뒤 Warning, 1 mm 아래로 내려간 뒤 201 ms 에 Normal 로 돌아온다_

바뀐 것이 의도한 것뿐인지도 확인했다. 시나리오 1~8 의 출력 16개를 고치기 전과 샘플 단위로 비교해 모두 같았고, 통합 시험도 다시 돌려 사이클 0.968 s, 0.970 s, 최대 오차 0.616 mm 로 같았다. 모델 구조는 블록 38 → 39 (`Deviation`), 연결 58 → 60, 선 묶음 44 → 46, Environment 출력 8 → 9 만 달라졌다.

이탈은 일부러 만든 것이다. 충돌, 걸림, 무거운 부품 같은 원인과 서보가 그 외란에 어떻게 반응하는지는 이 시나리오가 보지 않는다. 확인하는 것은 「오차가 이렇게 생기면 차트가 이렇게 판정한다」까지다.

## 10. 남은 한계

- Cycle 서브차트가 가로로 길다(2 385 px). 정상 흐름을 한 줄에 두는 규칙을 지키느라 화면 맞춤 배율이 0.35 라, 편집기에서는 확대해 읽어야 한다
- 추종 오차, 과전류, 작업영역으로 인한 **정지**(trip 코드 4~6)는 시나리오가 없다. 차트에서는 비상정지와 같은 `Monitoring → Tripped` 전이라 06편 커버리지에는 빈칸으로 나오지 않는다
- 전이 경로 검사는 「출발 → 경유점 → 도착」 두 선분으로 근사한다. 실제 곡선과의 차이는 그림으로 확인했다
- 흡착은 켬과 끔 두 값이다. 접촉력은 05편에서 다룬다

## 11. 정리

- 이산 판단은 차트에, 식은 차트 밖에 둔다. 차트와 연속 블록의 약속은 신호 다섯 묶음이다
- 계층은 「어디서든 고장이면 Faulted」를 전이 하나로, 병렬은 감시를 순서와 떼어 놓는다
- 정지는 현재 속도와 가속도에서 시작하는 5차 다항식이라 충격이 없다
- 전이의 모양이 논리를 바꿀 수 있어 배치 전후 논리 서명을 비교한다. 대각선 전이를 없애려고 부모 상태로 묶었더니 차트가 더 읽기 쉬워졌다
- 시나리오 9개와 통합 시험 한 번이 통과했다. 추종 경고 시나리오는 06편이 빈칸을 찾은 뒤 더했다

## 참고

- [감독 제어기 사양 (「변경 1」 포함)](https://github.com/genie4youu/delta_pick_place/blob/main/models/delta_supervisor_%EC%82%AC%EC%96%91.md)
- [Stateflow 그래픽 표준](https://github.com/genie4youu/delta_pick_place/blob/main/docs/STATEFLOW_GRAPHICAL_STANDARD.md)
- [빌더 `build_delta_supervisor.m`](https://github.com/genie4youu/delta_pick_place/blob/main/scripts/build_delta_supervisor.m)
- [시나리오 시험 `DeltaSupervisorScenarioTest.m`](https://github.com/genie4youu/delta_pick_place/blob/main/tests/unit/DeltaSupervisorScenarioTest.m)
- [MathWorks, Chart Execution (Stateflow 실행 의미)](https://www.mathworks.com/help/stateflow/chart-execution-semantics.html)
- [04 단계 문서 (이론, 설계와 구현, 결과)](https://github.com/genie4youu/delta_pick_place/tree/main/docs/stages/04_supervisor)
