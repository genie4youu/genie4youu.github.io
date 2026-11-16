---
title: 06. 검증 하네스 — 커버리지 도구 없이 기록으로 상태와 전이를 센다
date: 2026-11-16 09:06:00 +0900
description: Simulink Coverage 없이, 모델이 이미 내보내는 상태 번호 기록만으로 04편과 05편 감독 차트의 State 와 Transition 이 시험에서 지나갔는지 센다. 전이 목록은 차트에서 자동으로 뽑고, 맞지 않거나 모호한 쌍은 멈춘다. 처음 집계가 찾은 빈칸 하나(추종 경고)를 메운 과정과, 빈칸 0 이 말하지 않는 것을 함께 적는다.
categories: [델타로봇, 검증 하네스]
tags: [delta-robot, stateflow, coverage, verification, simulink, matlab]
mermaid: true
image:
  path: /assets/img/delta/05-chart-cycle.png
  alt: 05편 Cycle 서브차트. 이 편은 이 차트와 04편 차트의 상태와 전이를 기록으로 센다
---

> **프로젝트:** [genie4youu/delta_pick_place](https://github.com/genie4youu/delta_pick_place) / MATLAB R2025b, Simulink, Stateflow, Simscape Multibody / 확인일 2026-11-16
> **기준 출처:** [MathWorks, Types of Coverage for Stateflow Charts](https://www.mathworks.com/help/slcoverage/ug/types-of-coverage-stateflow.html)
> **시리즈:** [목차](/posts/00-delta-series/) | 이전 → [05. 접촉과 임피던스 그리핑 — 닿는 순간 위치 제어에서 힘 제어로](/posts/05-delta-impedance-gripping/)

04편과 05편의 시험은 시나리오마다 「기대한 순서로 갔는가」를 판정한다. 이 편은 반대 방향에서 묻는다. 차트의 모든 State 와 Transition 이 시험에서 한 번 이상 지나갔는가. Simulink Coverage 가 설치돼 있지 않아서, 모델이 이미 내보내는 상태 번호 기록으로 직접 센다. 조건 커버리지(MC/DC), 신호 범위, CI 는 하지 않는 가벼운 판이다.

결과부터 적는다. 04편 차트는 State 26/26, Transition 30/30 을 모두 직접 지나갔다. 05편 차트는 State 28개 중 24개를 직접, 4개를 04편에서 물려받았고, Transition 32개 중 24개를 직접, 8개를 물려받아 남은 것이 없다. 처음 집계에서는 빈칸이 하나 있었다. 추종 경고(Warning)다. 이 빈칸을 04편에 시나리오 하나를 더해 메웠다. 단위검사는 57개가 모두 통과한다.

## 1. 커버리지는 「시험이 무엇을 건드렸나」의 목록이다

- **State 커버리지**: 각 State 에 한 번이라도 들어갔는가
- **Transition 커버리지**: 각 전이가 한 번이라도 일어났는가. State 를 다 지나가도 전이는 빠질 수 있다. Grip 과 GripRetry 에 둘 다 들어가도 GripRetry → Grip(재시도 성공)은 따로다
- 조건과 결정 커버리지(MC/DC, 전이 조건의 각 항이 결과를 바꾸는 경우를 모두 보았나)는 더 엄격하지만 이번 범위 밖이다

MathWorks 문서에 따르면 Simulink Coverage 는 State 에 결정 커버리지를, 전이에 결정, 조건, MC/DC 커버리지를 준다. 이 프로젝트에는 그 제품이 없어 「State 에 들어갔나, 전이가 일어났나」만 직접 센다.

커버리지 100 % 가 「맞다」는 뜻은 아니다. 지나간 곳의 판정은 각 시나리오 시험이 한다. 커버리지가 알려 주는 것은 **판정을 한 번도 받지 않은 경로**다.

## 2. 기록만으로 전이를 알아내는 방법

모델은 이미 1 ms 마다 `state_id` (Operation 쪽 잎 State 번호)와 `safety_id` (Safety 쪽)를 내보낸다. 같은 값이 이어지는 것을 하나로 줄이면 지나간 잎 State 의 순서 `seq` 가 된다.

- **잎 State**: 들어갈 때 `state_id = N` 을 쓰는 State. 부모 State(Cycle, Carry, Active 등)는 번호가 없고, 자기 아래 잎 번호의 묶음으로 본다
- **전이** (출발 → 도착): 출발이 부모면 그 아래 어느 잎에서든 떠날 수 있고, 도착이 부모면 기본 전이를 따라 처음 들어가는 잎에 닿는다. 그래서 전이 하나는 (출발 잎 묶음, 도착 잎 하나)다
- `seq` 에서 이웃한 두 값 (a, b) 가 어떤 전이의 (묶음, 도착)에 맞으면 그 전이가 일어난 것이다
- **기본 전이**: 그 기본 전이를 가진 부모 State 에 바깥에서 들어온 순간(또는 시작 순간)의 잎이 기본 전이의 도착이면 일어난 것이다

예를 들어 04편 정상 사이클의 `seq` 는 `11 12 13 15 16 17 18 19 20 3` 이다(ToPick, Descend, Grip, Lift, Transfer, Lower, Release, Retract, Done, Ready). 쌍 (13, 15) 는 Grip → Carry 다. Carry 는 부모라 기본 전이를 따라 Lift(15)에 닿는다. 쌍 (17, 18) 은 Carry → Release 이고, 출발 묶음 {15, 16, 17} 에 17 이 들어 있다.

이 방법이 성립하려면 네 가지가 맞아야 한다.

1. 한 샘플(1 ms)에 한 영역은 전이를 하나만 한다. Stateflow 의 super step 이 꺼져 있으면(기본) 차트는 시간 단계마다 한 번 실행되고, 04편과 05편 차트는 꺼져 있다. 그래서 기록에서 중간 State 를 놓치지 않는다
2. 바깥에서 부모 State 안쪽 잎으로 바로 들어가는 전이가 없다. 04편과 05편 차트가 그렇다. 그래서 「부모에 들어감 = 기본 전이」다
3. 한 쌍이 두 전이에 맞으면 구별할 수 없다. 집계가 오류를 낸다. 04편과 05편 차트에서는 생기지 않음을 집계가 매번 확인한다
4. 차트에 없는 쌍이 기록에 나오면 차트와 기록이 어긋난 것이다. 오류를 낸다. 조용히 무시하지 않는다

## 3. 같은 논리는 한 번만 시험해도 되는가

05편 차트는 04편 차트에서 Cycle 안쪽만 바꾼 것이다. 그런데 05편의 셀 환경에는 비상정지, 정지 버튼, 운반 중 낙하가 없어 Safety 영역, Stopping, Dropped 는 05편 시나리오로 지나갈 수 없다. 그래서 **글자까지 같은** 항목은 04편에서 지나간 것을 물려받게 했다.

- State: 이름과 라벨(동작 포함)이 같다
- Transition: 출발과 도착 이름, 라벨이 같고, **출발과 도착 State 의 라벨도 같다**

GripRetry → GripFailed 는 전이 글자는 같지만 GripRetry 가 05편에서 바뀌었으므로(누름 유지) 물려받지 못하고 05편에서 직접 지나가야 한다.

이 규칙도 「차트의 다른 부분이 같은 State 의 동작에 영향을 줄 수 있다」는 가능성을 완전히 막지는 못한다. 공유 변수 `fault_code`, `vac_cmd` 를 통한 길이 그렇다. 그래서 상속은 별도로 표시하고 직접 지나간 것과 섞지 않는다.

버린 방법은 셋이다.

- 05편 셀 환경에 비상정지와 낙하를 더하기: 실행이 5분 늘고 05편 환경을 바꾼다
- 차트에 계측 출력을 붙이기: 모델이 바뀐다
- 손으로 쓴 전이 목록: 차트와 어긋나도 모른다

## 4. 구현

```mermaid
flowchart TD
    M["모델 파일: 04편, 05편"] --> T["delta.chartTransitions: State 와 전이 목록"]
    S["시나리오 14회 시뮬레이션"] --> R["state_id, safety_id 기록에서 seq"]
    T --> C["delta.chartCoverage"]
    R --> C
    C --> O["표와 안 지나간 목록, 05편은 상속 따로 표시"]
```

- **`delta.chartTransitions`**: 모델 파일을 열어 State 마다 자기 번호(라벨의 `state_id = N;`, `safety_id = N;`), 부모, 아래 잎 묶음을 읽고, 전이마다 출발 묶음과 도착 잎을 만든다. 이름이나 번호가 겹치거나, 번호를 쓰는 State 에 자식이 있거나, 접합점(junction)에서 나가는 전이가 있으면 오류로 멈춘다
- **`delta.chartCoverage`**: 시나리오마다 State, 기본 전이, 이웃 쌍을 센다. 맞지 않는 쌍과 두 전이에 맞는 쌍은 오류다. 05편 집계에는 04편 결과를 넘겨 상속 규칙을 적용한다
- **`run_stage06_coverage`**: 시뮬레이션 14회를 한 번에 하나씩 돌리고(약 8분) 집계해 표를 낸다. 저장된 기록만 다시 셀 수도 있다
- **05편 시나리오 C7, C8**: 05편의 한계였던 흡착 재시도 경로를 지나가게 더했다. C7 은 첫 흡착이 실패하고 재시도에서 밀착, C8 은 두 번 다 실패한다. 05편 셀 환경이 이미 지원해서 환경 코드는 그대로다

설계에서 고른 것은 이렇다.

- **번호는 모델 출력에서만 읽는다.** 모델 파일이 바뀌지 않고, 시험이 보는 신호와 집계가 보는 신호가 같다
- **목록은 차트에서 자동으로 뽑는다.** 차트가 바뀌면 목록이 따라 바뀐다
- **기본 전이의 부모는 도착 State 의 부모로 정한다.** Stateflow API 는 Carry 안의 기본 전이 `→ Lift` 의 부모를 Cycle 로 돌려준다. 도착 State 의 부모는 정확하다
- **모호하면 세지 않고 멈춘다.** 쌍이 두 전이에 맞을 때 하나를 고르면 커버리지가 거짓으로 올라갈 수 있다

집계 규칙은 손으로 만든 기록으로 시험한다(`DeltaCoverageTest` 7개, 약 10 s). 차트에 없는 쌍과 모호한 쌍이 오류를 내는지, 상속이 글자까지 같은 것에만 적용되는지 본다. 집계가 시나리오 누락을 알아채는지도 매번 확인한다. 흡착 두 번 실패 시나리오를 빼고 다시 세면 GripFailed 와 GripRetry → GripFailed, 정확히 그 둘만 「안 지나감」으로 바뀐다.

## 5. 결과

실행일은 2026-11-16 이다. 추종 경고 시나리오를 더한 뒤의 값이고, 괄호 안은 처음 집계다.

- **04편 차트**: State 26/26, Transition 30/30 모두 직접. 예외 0 (처음 25/26, 28/30)
- **05편 차트**: State 24 직접 + 4 상속 / 28, Transition 24 직접 + 8 상속 / 32, 남은 것 0 (처음 24 + 3, 24 + 6). Approach, Touch, Press, NoPart, GripRetry 와 거기 닿는 전이 8개는 모두 05편 시나리오로 직접 지나갔다
- **모델 파일**: 이 편의 작업에서는 바뀌지 않았다. 추종 경고 시나리오는 승인된 사양 변경으로 04편 모델 하나만 바꿨고, 나머지 모델 파일 5개는 전체 단위검사 뒤에도 SHA-256 이 작업 전과 같다
- **단위검사**: 57/57 (처음 56/56)

시나리오별로 지나간 잎 State 의 순서는 이렇다. 굵은 글씨가 그 시나리오에서만 나오는 부분이다.

| 편 | 시나리오 | `seq` (state_id) |
| --- | --- | --- |
| 04 | 1 정상 3개 | 1 2 3 [11 12 13 15 16 17 18 19 20 3] × 3 |
| 04 | 2 늦은 부품 | 1 2 3 11 12 13 15 16 17 18 19 20 3 |
| 04 | 3 재시도 성공 | 1 2 3 11 12 13 **14 13** 15 … 20 3 |
| 04 | 4 흡착 두 번 실패 | 1 2 3 11 12 13 **14 13 14 21** 9 |
| 04 | 5 운반 중 낙하 | 1 2 3 11 12 13 15 16 **22** 9 |
| 04 | 6 비상정지 | 1 2 3 11 12 13 15 16 **9** (safety 1 → 3) |
| 04 | 7 해제와 리셋 | … 15 16 9 **1 2 3** 11 … 20 3 (safety 1 → 3 → 1) |
| 04 | 8 정지 버튼 | … 20 3 11 … 20 **4** 3 |
| 04 | 9 추종 경고 | 1 2 3 [11 12 13 15 16 17 18 19 20 3] × 2 (safety 1 → **2** → 1) |
| 05 | C1 공칭 높이 | 1 2 3 11 23 24 25 15 16 17 18 19 20 3 |
| 05 | C5 부품 없음 | 1 2 3 11 23 24 **26** 9 |
| 05 | C6 부품 3개 | 1 2 3 [11 23 24 25 15 16 17 18 19 20 3] × 3 |
| 05 | C7 재시도 성공 | 1 2 3 11 23 24 25 **14 25** 15 … 20 3 |
| 05 | C8 재시도 실패 | 1 2 3 11 23 24 25 **14 25 14 21** 9 |

번호는 1 Off, 2 Homing, 3 Ready, 4 Stopping, 9 Faulted, 11 ToPick, 12 Descend, 13 Grip, 14 GripRetry, 15 Lift, 16 Transfer, 17 Lower, 18 Release, 19 Retract, 20 Done, 21 GripFailed, 22 Dropped, 23 Approach, 24 Touch, 25 Press, 26 NoPart 이다. `safety_id` 는 1 Normal, 2 Warning, 3 Tripped 다.

05편 차트가 04편에서 물려받은 것과 그 이유는 이렇다. 모두 라벨과 양 끝 State 의 라벨까지 04편과 같음을 집계가 확인했다.

- **Tripped, Monitoring → Tripped, Tripped → Monitoring**: 04편 시나리오 6, 7 에서 지나감. 05편 셀 환경에 비상정지가 없다
- **Stopping, Cycle → Stopping, Stopping → Ready**: 시나리오 8. 정지 버튼이 없다
- **Faulted → Active**: 시나리오 7. 리셋이 없다
- **Dropped, Carry → Dropped**: 시나리오 5. 운반 중 낙하가 없다
- **Warning, Normal → Warning, Warning → Normal**: 시나리오 9. 위치 이탈 입력은 04편 모델에만 더했다

## 6. 처음 집계가 찾은 것

- **빈칸은 하나였다. 추종 경고(Warning)다.** 처음 집계에서 04편과 05편의 모든 시나리오가 경고 없이 돌았다. 가벼운 플랜트는 오차가 0 이고, 03편 서보로 돈 04편 통합 시험의 최대 추종 오차도 0.62 mm 로 경고 문턱(3 mm)의 1/5 이다. 그래서 Warning 으로 가는 전이와 돌아오는 전이(`duration` 조건)는 한 번도 판정을 받지 않았다. 처음에는 사양대로 예외로 남겼고, 같은 날 [04편](/posts/04-delta-supervisor/) 9절의 추종 경고 시나리오로 메웠다. 짧은 이탈에는 경고하지 않고, 긴 이탈에는 51 ms 뒤 Warning, 201 ms 뒤 Normal 로 돌아와 시간 조건의 양쪽이 모두 판정을 받았다
- **05편의 새 경로는 전부 직접 지나갔다.** [05편](/posts/05-delta-impedance-gripping/)의 한계였던 「흡착 재시도 경로를 지나가지 않는다」는 C7, C8 로 메웠다. 재시도 중에도 누름을 유지한다는 05편의 설계(GripRetry 에서 mode 2)가 처음으로 판정을 받았다. C7 은 재시도 내내 mode 2 와 10 N ± 10 % 를 지키고 밀착 뒤 운반해 1개를 놓았다. C8 은 `fault_code` 2 로 멈추고, 실패 뒤 mode 0 으로 돌아가 0.1 s 안에 정지했다
- **한 시나리오에만 기대는 경로가 많다.** 04편에서 Stopping 은 시나리오 8, Dropped 는 5, 리셋 복귀는 7, GripFailed 는 4, Warning 은 9 하나뿐이다. 그 시나리오 하나가 빠지면 바로 빈칸이 된다. 집계를 회귀검사 옆에 두는 이유다
- **상속은 직접 시험이 아니다.** 05편에서 Safety 영역과 Stopping, Dropped 는 「04편과 같은 논리」라는 논증에 기댄다. 공유 변수를 통해 Cycle 안의 변화가 영향을 줄 수 있는 길은 이 집계로는 닫지 못한다

시나리오 중심의 회귀검증을 AMR 에 적용한 예는 [AMR 18편](/posts/18-amr-verification/)에, 모드 전환을 도달성과 deadlock 관점에서 검증하는 일반론은 [다중 모드 제어 10편](/posts/10-mode-switch-verification/)에 있다.

## 7. 빈칸 0 이 말하지 않는 것

> 빈칸 0 은 「모든 상태와 전이를 지나갔다」는 뜻이지 「모든 원인을 시험했다」는 뜻이 아니다.
{: .prompt-warning }

- **전이를 어떤 원인으로 지나갔는지는 세지 않는다.** `Monitoring → Tripped` 는 비상정지(시나리오 6, 7)로 지나갔지만, 같은 전이로 가는 추종 오차, 과전류, 작업영역 정지(trip 코드 4~6)는 시나리오가 없다
- **조건 커버리지(MC/DC)는 세지 않는다.** 예를 들어 `[vac_ok && abs(v_cmd(3)) < V_SETTLE]` 에서 두 번째 항이 결과를 바꾸는 경우는 05편의 결함 심기로만 보았다
- **같은 샘플에 두 영역이 함께 바뀌는 순서**(Operation 과 Safety)는 영역별로 따로 센다
- **자기 전이는 기록에 나타나지 않는다.** 같은 State 로 돌아오는 전이가 생기면 `seq` 에 흔적이 없어 늘 「안 지나감」으로 나온다. 거짓으로 통과하지는 않는다. 지금 차트에는 자기 전이가 없다

## 8. 정리

- 커버리지는 판정을 한 번도 받지 않은 경로를 찾는 도구다. 지나간 곳이 맞는지는 시나리오 시험이 판정한다
- Simulink Coverage 없이도 모델이 내보내는 상태 번호 기록과 차트에서 뽑은 전이 목록으로 State 와 Transition 을 셀 수 있다. 맞지 않거나 모호한 쌍은 세지 않고 멈춘다
- 05편 차트에서 04편과 글자까지 같은 항목은 04편 결과를 물려받되, 직접 지나간 것과 섞지 않는다
- 처음 집계가 찾은 빈칸 하나(추종 경고)를 04편 시나리오로 메워, 04편 차트 26/26, 30/30, 05편 차트는 상속 포함 남은 것 0 이 됐다
- 빈칸 0 은 모든 원인을 시험했다는 뜻이 아니다. trip 코드 4~6 의 정지는 아직 시나리오가 없다

이 편으로 연재를 마친다. 기구학(01편)에서 시작해 기구 모델, 관절 서보, 감독 차트, 임피던스 그리핑을 쌓고, 마지막으로 그 차트를 시험이 얼마나 건드렸는지 셌다. 계획에 있던 C 재구현 단계는 하지 않기로 했다. 전체 흐름은 [목차](/posts/00-delta-series/)에서 다시 볼 수 있다.

## 참고

- [MathWorks, Types of Model Coverage](https://www.mathworks.com/help/slcoverage/ug/types-of-model-coverage.html)
- [MathWorks, Types of Coverage for Stateflow Charts](https://www.mathworks.com/help/slcoverage/ug/types-of-coverage-stateflow.html)
- [MathWorks, Super Step Semantics](https://www.mathworks.com/help/stateflow/ug/super-step-semantics.html)
- [MathWorks, Chart Execution](https://www.mathworks.com/help/stateflow/chart-execution-semantics.html)
- [전이 목록 `delta.chartTransitions`](https://github.com/genie4youu/delta_pick_place/blob/main/src/+delta/chartTransitions.m), [집계 `delta.chartCoverage`](https://github.com/genie4youu/delta_pick_place/blob/main/src/+delta/chartCoverage.m)
- [집계 스크립트 `run_stage06_coverage.m`](https://github.com/genie4youu/delta_pick_place/blob/main/scripts/run_stage06_coverage.m)
- [06 단계 사양](https://github.com/genie4youu/delta_pick_place/blob/main/docs/stages/06_verification_harness/%EC%82%AC%EC%96%91.md)
- [06 단계 문서 (이론, 설계와 구현, 결과)](https://github.com/genie4youu/delta_pick_place/tree/main/docs/stages/06_verification_harness)
