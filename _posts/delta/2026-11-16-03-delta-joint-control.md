---
title: 03. 관절 제어 — 식별한 모델로 PID 와 ADRC 비교, 그리고 앞먹임
date: 2026-11-16 09:03:00 +0900
description: 어깨 세 축을 모터와 감속기로 구동하고, 시스템 식별로 얻은 관절 모델만으로 PID 와 선형 ADRC 를 같은 대역폭으로 설계해 Adept cycle 에서 비교했다. 되먹임만으로 180 mm 였던 추종 오차를 다축 동역학 앞먹임으로 1 mm 아래까지 줄인 과정과, 기준에 못 미친 두 항목을 함께 적는다.
categories: [델타로봇, 관절 제어]
tags: [delta-robot, adrc, pid, eso, system-identification, feedforward, simulink, matlab]
mermaid: true
math: true
image:
  path: /assets/img/delta/03-tracking-error.png
  alt: 같은 앞먹임을 받는 PID 와 ADRC 의 Adept cycle 추종 오차, 탑재물 0.1 kg 과 1.0 kg
---

> **프로젝트:** [genie4youu/delta_pick_place](https://github.com/genie4youu/delta_pick_place) / MATLAB R2025b, Simscape Multibody, System Identification Toolbox, Control System Toolbox / 확인일 2026-11-16
> **기준 출처:** [Han, From PID to Active Disturbance Rejection Control, 2009](https://www.semanticscholar.org/paper/From-PID-to-Active-Disturbance-Rejection-Control-Han/e18dbe93dc0c0a3b22559b08fb04d94f481aad3a) · [Gao, Scaling and Bandwidth-Parameterization Based Controller Tuning, 2003](https://www.academia.edu/78433285/Scaling_and_bandwidth_parameterization_based_controller_tuning)
> **시리즈:** [목차](/posts/00-delta-series/) | 이전 → [02. Simscape Multibody 로 닫힌 고리 기구 짓기](/posts/02-delta-mechanism/) | 다음 → [04. Stateflow 감독 제어기 — 순서 제어가 연속 제어와 만나는 곳](/posts/04-delta-supervisor/)

02편의 기구에 모터와 감속기를 붙여 어깨 세 축을 토크로 구동하고, 관절 서보를 만든다. 시스템 식별로 얻은 관절 모델만 보고 PID 와 선형 ADRC 를 같은 대역폭으로 설계해 같은 조건에서 비교했다.

결과부터 적는다. 표준 동작(Adept cycle, 0.6 s, 탑재물 0.1 kg)에서 이동 중 최대 오차는 PID 0.914 mm, ADRC 0.638 mm 로 둘 다 기준 1 mm 안이다. 놓는 점 오차는 ADRC 0.0001 mm, PID 0.199 mm 로 PID 가 기준 0.1 mm 에 못 미쳤다. 탑재물을 10배로 늘리고 다시 튜닝하지 않으면 PID 의 이동 중 오차는 10.9배, ADRC 는 2.6배 커진다.

처음부터 이 숫자가 나온 것은 아니다. 첫 시험은 PID 179.7 mm, ADRC 86.7 mm 였고, 다섯 번 고쳐 1 mm 아래로 내려왔다. 그 과정이 이 편의 절반이다.

## 1. 관절 하나를 제어기가 보는 모양

모터 전류 $$i$$ 가 토크 $$K_t i$$ 를 만들고, 감속기가 그것을 $$N$$ 배로 키워 관절에 건다. 관절 쪽에서 보면 이렇다.

$$
J(q)\,\ddot q = K_t N i - b\,\dot q - \tau_g(q) - \tau_c(q, \dot q, \text{다른 관절}) + \tau_{dist}
$$

| 항 | 뜻 |
| --- | --- |
| $$J(q)$$ | 위팔, 막대, 플랫폼, 탑재물이 이 관절에 걸어 놓는 관성과 모터 회전자 관성 $$J_m N^2$$. 자세마다 다르다 |
| $$\tau_g$$ | 중력 |
| $$\tau_c$$ | 다른 두 관절과 평행 기구로 얽힌 힘 |
| $$\tau_{dist}$$ | 외란 (시험에서 일부러 넣는 토크) |

전류 루프(500 Hz)가 위치 루프보다 훨씬 빠르므로, 위치 제어기가 내는 전류 지령이 곧 전류라고 본다. 그러면 제어기 입장에서는 대략 $$\ddot q \approx b\,i + (\text{나머지 전부})$$, $$b = K_t N / J$$ 이다. 식별은 이 $$b$$ 와 느린 극을 찾는 일이다.

질량은 02편의 가정값을 버리고 재료 밀도(알루미늄 2700 kg/m³, 탄소섬유 복합재 약 1600 kg/m³)로 다시 계산했다. 복합재 값은 섬유 함량에 따라 달라 공학 표 수준의 근사다. 모터와 감속비는 Adept cycle 에 필요한 토크와 속도에서 정한 가정값이다.

## 2. PID 와 ADRC 가 「나머지 전부」를 다루는 방식

| | PID | ADRC (선형, Gao 2003) |
| --- | --- | --- |
| 모델 정보 | 식별 모델 전체로 이득을 맞춘다(`pidtune`) | $$b_0$$ (= $$b$$ 의 추정) 하나만 쓴다 |
| 중력, 결합, 외란 | 적분항이 오차가 쌓인 뒤에 밀어낸다 | 확장 상태 관측기(ESO)가 $$\ddot q - b_0 i$$ 를 세 번째 상태로 추정해서 뺀다 |
| 튜닝 노브 | $$K_p, K_i, K_d$$ | 제어기 대역폭 $$\omega_c$$, 관측기 대역폭 $$\omega_o$$, $$b_0$$ |

ESO 는 위치, 속도, 그리고 「나머지 전부」를 상태로 추정한다.

$$
\begin{aligned}
\dot z_1 &= z_2 + \beta_1 (q - z_1) \\
\dot z_2 &= z_3 + \beta_2 (q - z_1) + b_0 u \\
\dot z_3 &= \beta_3 (q - z_1)
\end{aligned}
$$

세 극을 모두 $$-\omega_o$$ 에 두면 $$\beta = [3\omega_o,\ 3\omega_o^2,\ \omega_o^3]$$ 이고, 제어 이득은 $$k_p = \omega_c^2$$, $$k_d = 2\omega_c$$ 다. 관측기가 맞게 추정하면 남는 것은 $$\ddot q \approx k_p(r - q) - k_d \dot q$$ 로, 자세가 바뀌어 $$J$$ 가 달라져도 같은 모양이 된다. 그래서 ADRC 가 탑재물과 자세 변화에 덜 민감하리라는 가설을 세웠고, 10절에서 확인한다. ESO 와 대역폭 파라미터화 자체는 [ADRC 연재 05편](/posts/05-extended-state-observer/)과 [06편](/posts/06-observer-bandwidth/)에서 다뤘다.

## 3. 공정한 비교의 조건

- 둘 다 식별 모델만 보고 설계한다. 전체 비선형 모델로 이득을 맞추지 않는다
- 같은 설계 대역폭 $$\omega_c$$ (처음 60, 최종 100 rad/s)
- 같은 이산 주기 1 ms, 같은 전류 한계
- 루프 여유는 Simulink 블록 안의 이산 식을 그대로 옮겨 계산한다
- 앞먹임(5절)은 두 제어기가 같은 것을 받는다. 비교 대상은 되먹임 부분이다

## 4. 표준 동작 — Adept cycle

위로 25 mm, 옆으로 305 mm, 아래로 25 mm 움직이고 같은 길로 돌아온다. 탑재물은 0.1 kg 이다. 픽앤플레이스 로봇의 속도를 비교할 때 쓰는 동작이다(Adept s650H Quattro 사용 설명서의 사양 항목). 세 동작을 5차 다항식으로 겹쳐 모서리를 둥글게 하고, 정지에서 출발해 정지로 끝나게 했다. 02편에서 본 출발 순간의 토크 튐을 없애려는 것이다.

한 사이클은 0.6 s(분당 100회)로 정했다. Omron X-Delta 제품 페이지는 같은 동작을 분당 200회 안팎으로 소개하므로, 그 절반 속도다. 그래도 최고 속도 2.7 m/s, 가속도 40 m/s² 의 목표를 따라가야 한다.

## 5. 되먹임만으로는 움직이는 목표를 못 따라간다

PID 와 ADRC 는 정지 목표(계단, 외란)를 기준으로 세운 구조다. 되먹임 제어기는 오차가 생긴 뒤에야 힘을 낸다. 2.7 m/s 로 움직이는 목표를 1 mm 안에서 따라가려면 그 힘을 미리 알아야 한다. 이것이 앞먹임(feedforward)이고, 앞먹임 전류는 「이 궤적을 그대로 따라가려면 필요한 토크 ÷ $$K_t N$$」이다.

첫 시험은 앞먹임 없이 돌렸다. 거기에 PID 의 미분항이 측정값에 걸려 비례항의 효과를 지우고 있었다. 결과는 PID 179.7 mm, ADRC 86.7 mm 였다. 고친 순서와 그때마다 잰 이동 중 최대 오차는 아래와 같다.

| 순서 | 바꾼 것 | PID (mm) | ADRC (mm) |
| --- | --- | --- | --- |
| 처음 | 되먹임만, PID 미분이 측정값에 | 179.7 | 86.7 |
| 1 | 목표 속도와 가속도 앞먹임 (관절별 식별 모델의 역) | 6.8 | 3.2 |
| 2 | 대역폭 60 → 100 rad/s, 다시 식별 | 2.4 | 2.9 |
| 3 | 전류 루프에 역기전력 보상 | 2.6 | — |
| 4 | 다축 역동역학 앞먹임 (식별한 상수) | 0.71 | 2.9 |
| 5 | ADRC 관측기의 한 샘플 어긋남 수정 | — | 0.61 |

「—」는 그 순서에서 따로 재지 않은 칸이다. 이 값들은 고치는 도중의 기록이고, 최종 구조에서 다시 식별하고 설계한 뒤의 값은 9절 표에 있다.

각 순서에서 무엇이 문제였는지 정리한다.

- **1. 목표의 속도와 가속도.** 두 제어기 모두 목표의 속도와 가속도를 몰랐고, PID 미분항은 측정값에 걸려 비례항의 효과를 지웠다. 목표 위치, 속도, 가속도를 받아 관절 목표로 옮기고, PID 미분은 오차에 걸었다. 관절 속도와 가속도는 `delta.ik` 를 경로를 따라 중심 차분으로 미분해 얻는다
- **3. 역기전력 보상.** 전류 PI 만으로는 가속 중 전류 추종 오차가 0.5 A 남았다. 전압 지령에 $$K_t N \dot q$$ 를 더했다
- **4. 다축 동역학.** 관절마다 따로 식별한 2차 모델의 역은 세 관절이 같이 움직일 때의 관성과 결합을 담지 못한다. 델타로봇 간이 동역학으로 바꿨다(아래)
- **5. 관측기의 한 샘플.** 이산 관측기는 갱신 뒤의 $$z_1$$ 이 다음 샘플의 추정이다. 지금 목표와 비교하면 한 샘플(1 ms × 2.7 m/s = 2.7 mm) 늦게 따라간다. 목표도 한 샘플 앞 값 $$r^+ = r + T_s \dot r$$ 와 비교하게 했다

4번의 간이 동역학은 위팔 관성 $$I_a \ddot\theta$$, 위팔 중력 $$G_a \cos\theta$$, 플랫폼을 점질량 $$m_P$$ 로 보고 관절로 옮긴 $$J^\mathsf{T} m_P (a - g)$$, 그리고 모터 회전자 관성과 마찰로 이뤄진다. 이 모델 구조는 Codourey(1998, Int. J. Robotics Research 17(12))의 계산 토크 제어용 모델을 따랐는데, 서지 정보만 확인했고 원문은 다시 읽지 않았다.

세 상수 $$I_a, G_a, m_P$$ 에 대해 선형이라 토크 기록에서 최소제곱으로 식별할 수 있다. 02편 모델(관절이 지령각을 정확히 따르는 모션 구동)에 Adept 모양을 수평으로 돌리고 높이, 길이, 속도를 바꾼 들뜸 동작 2개를 돌려 관절 토크를 기록해 맞췄다. 검증은 맞출 때 쓰지 않은 Adept cycle 자체로 했다. CAD 질량을 그대로 쓰고 막대 질량을 양 끝에 반씩 나누는 근사는 Adept cycle 토크 오차가 rms 2.5 N·m 였고, 식별한 상수는 0.6 N·m 였다.

앞먹임 상수는 기준 탑재물 0.1 kg 으로 고정했다. 탑재물이 바뀌어도 제어기는 그것을 모른다. 앞먹임은 목표에만 의존하므로 되먹임 루프의 여유를 바꾸지 않는다.

## 6. 모델 구조와 최종 제어 법칙

```mermaid
flowchart TD
    A["목표 위치, 속도, 가속도"] --> B["Reference: 관절 목표와 앞먹임 전류"]
    B --> C["Controller: PID 또는 ADRC, 1 kHz"]
    C --> D["전류 한계"]
    D --> E["Drives: 전류 PI 500 Hz와 역기전력 보상"]
    E --> F["Plant: 02편 기구, 토크 구동"]
    F -- "관절각 q" --> C
```

| 블록 | 하는 일 | 코드 |
| --- | --- | --- |
| Reference | 목표 → 관절 목표 $$\theta, \dot\theta, \ddot\theta$$ 와 앞먹임 전류 $$i_{ff} = \tau / (K_t N)$$ | `delta.ikRates`, `delta.inverseDynamics`, `delta.dynParams` |
| Controller | PID 와 ADRC 를 매 샘플 둘 다 계산하고 하나를 내보낸다. 앞먹임을 끌 수 있다(식별용) | 블록 안 MATLAB 코드 |
| Drives | 전류 PI, 모터 R-L, 토크 $$K_t N i$$ 와 외란 | Simulink Gain, Integrator |
| Plant | 02편 기구를 어깨 토크 입력으로. 회전자 관성 $$J_m N^2$$ 는 위팔 관성에, 모터 마찰은 관절 감쇠에 | `delta_plant.slx` (Model 블록) |

최종 제어 법칙은 이렇다. $$e = r - q$$ 다.

$$
\text{PID:}\quad i = i_{ff} + K_p e + K_i \textstyle\int e\,dt + K_d \dot e_f
$$

$$
\text{ADRC:}\quad i = i_{ff} + \frac{k_p (r^+ - z_1) + k_d (\dot r^+ - z_2) - z_3}{b_0},
\qquad r^+ = r + T_s \dot r,\ \ \dot r^+ = \dot r + T_s \ddot r
$$

PID 의 미분은 오차에 걸고 300 rad/s 로 거른다. ADRC 의 관측기에는 모델이 기대하는 가속도 차 $$\ddot r - b_0 i_{ff}$$ 를 알려서, $$z_3$$ 가 모델이 놓친 부분만 추정하게 했다. 이산 ESO 의 갱신 형태는 Miklosovic, Radke, Gao(ACC 2006)를 따랐는데 이것도 원문은 확인하지 못했다. 갱신 뒤 추정치가 다음 샘플 값이라는 점은 블록 식에서 직접 풀었다. 이산화 일반은 [ADRC 연재 11편](/posts/11-discretization/)에 있다.

## 7. 관절 식별

- 대상 관절에 전류 chirp(2~40 Hz, 0.15 A) 3 s 와 무작위 이진 신호 1.5 s 를 넣는다. 다른 두 관절은 단단한 PD 로 붙잡는다
- 들뜬 기록 전체에 대역통과 필터를 한 번 걸고 나서 추정 구간과 검증 구간으로 나눈다. 구간마다 따로 걸면 필터 과도 응답이 검증 구간을 덮었다
- 모델 $$b_0 / (s^2 + a_1 s + a_0)$$ 를 `tfest` 로 추정한다. 자세 3곳 × 관절 3개 = 9회

## 8. 제어기 설계

가운데 자세의 식별 모델만 쓴다. 두 제어기의 루프 여유는 Controller 블록의 이산 식으로 계산하고, 세 자세의 측정 주파수 응답(`spa`)에서도 다시 잰다.

| | PID | ADRC |
| --- | --- | --- |
| 설계 | `pidtune(G, 'PID', 100 rad/s)`, 위상여유 60° 목표 | $$b_0$$ = 식별값, $$k_p = \omega_c^2$$, $$k_d = 2\omega_c$$, 관측기 극 −300 rad/s |
| 구현 | 미분은 오차에, 필터 300 rad/s, 적분 클램프 | 3차 ESO, 갱신 뒤 추정치를 한 샘플 앞 목표와 비교 |

관측기 극은 처음에 $$5\omega_c$$ (60 rad/s 일 때 300) 였다. 대역폭을 100 rad/s 로 올리면서 $$3\omega_c$$ 로 바꿔 절댓값 300 rad/s 를 유지했다. 측정 응답 대역 안에서 여유를 확인할 수 있는 범위다.

## 9. 결과

| # | 시험 | 기준 | PID | ADRC | 판정 |
| --- | --- | --- | --- | --- | --- |
| T1 | 식별 9회 검증 적합도 | 각각 ≥ 90 % | 7/9 통과 (96.6~98.2 %), 미달 84.1 %, 86.9 % | (같은 식별) | 미달 |
| T2 | 설계 대역폭, 위상여유 (식별 모델 / 측정 응답 최소) | ω_c 일치, ≥ 45° | 100 rad/s, 58.9° / 61.5° | 100 rad/s, 47.4° / 52.0° | 통과 |
| T3 | Adept cycle 0.6 s, 0.1 kg, 이동 중 최대 | ≤ 1 mm | 0.914 mm | 0.638 mm | 둘 다 통과 |
| T3 | 놓는 점, 도착 0.1 s 뒤 | ≤ 0.1 mm | 0.199 mm | 0.0001 mm | PID 미달 |
| T4 | 1.0 kg, 다시 튜닝 안 함 — 이동 중 / 놓는 점 | 안정, 증가량 비교 | 9.98 / 1.86 mm (× 10.9) | 1.68 / 0.016 mm (× 2.6) | 둘 다 안정 |
| T5 | 관절 1 에 5 N·m 계단 — 최대 이탈 / 0.1 mm 안 복귀 | 비교 | 1.29 mm / 0.427 s | 0.20 mm / 0.039 s | — |
| T6 | 출발 20 ms 최대 전류 vs 이동 중 최대 | 출발 ≤ 이동 중 | 0.75 / 1.90 A | 0.75 / 1.91 A | 둘 다 통과 |

전압은 한계 150 V 에 대해 최대 89 V 로 한계에 닿은 시간이 없다. 02편의 수용 시험을 포함한 단위검사 16개도 그대로 통과한다. T6 은 02편에서 본 출발 순간의 튐이 부드러운 궤적으로 사라졌는지 보는 시험이고, 출발 전류가 이동 중 최대보다 작다.

![추종 오차](/assets/img/delta/03-tracking-error.png)
_같은 앞먹임을 받고 되먹임만 다른 두 제어기의 추종 오차. 왼쪽 T3, 오른쪽 T4(탑재물 10배, 제어기는 모름). 세로축 눈금이 10배 다르다_

- T3 에서는 두 제어기 모두 가속과 감속 구간에서 오차가 솟는다. 남는 앞먹임 오차를 되먹임이 메우는 모양이다. PID 는 놓는 점에서 0.2 mm 가 천천히 빠진다(적분 시간 0.17 s)
- T4 에서는 앞먹임이 0.1 kg 기준이라 탑재물 0.9 kg 만큼의 관성과 중력이 통째로 모르는 외란이 된다. ADRC 는 관측기가 그것을 추정해 빼서 1.7 mm 에 머물고, PID 는 10 mm 까지 벌어진다

## 10. 미달 두 항목과 가설 확인

**T1 식별 적합도 — 자세 2 관절 2 84.1 %, 자세 3 관절 3 86.9 %**

- 원인: 둘 다 가장자리 자세에서 팔을 든 다리다(대칭으로 같은 배치). 다른 두 관절이 결합으로 끌려와 저차 선형 모델로 설명되지 않는 부분이 남는다
- 처리: 결과 그대로 둔다. 설계는 가운데 자세 모델만 쓰고, 가장자리 자세는 측정 응답으로 여유를 확인했다

**T3 PID 놓는 점 — 0.199 mm (기준 0.1 mm)**

- 원인: 정지 하중(중력 등)의 작은 차이를 적분항이 천천히 지운다
- 처리: 결과 그대로 둔다. 비선형 모델로 이득을 다시 맞추면 「식별 모델만 보고 설계한다」는 비교 조건을 어긴다

PID 놓는 점은 감독 제어 단계에서 놓는 점 정밀도가 실제로 문제가 되면 적분 이득과 anti-windup 을 다시 설계하기로 했다.

「ADRC 가 탑재물 변화에 덜 나빠진다」는 가설은 맞았다. 이동 중 오차가 PID 는 10.9배, ADRC 는 2.6배 커졌다. 외란 계단(T5)에서도 ADRC 의 이탈이 6배 작고 복귀가 11배 빠르다.

> 이 비교는 같은 대역폭 $$\omega_c$$ 와 같은 앞먹임이라는 조건에서다. PID 에 적분 이득을 더 주거나 외란 관측기를 붙이면 차이는 줄어든다.
{: .prompt-info }

관절을 독립 루프로 다루는 방식이 언제 통하고 언제 깨지는지는 [다축 제어 03편](/posts/03-independent-joint-control/)에 정리해 두었다. Adept cycle 처럼 속도와 가속도 요구가 큰 동작은 그 글이 드는 깨지는 조건에 해당하고, 4번 수정에서 관절별 모델의 역을 다축 동역학으로 바꾼 이유도 거기에 있다.

## 11. 정리

- 관절 하나는 대략 $$\ddot q \approx b\,i + (\text{나머지 전부})$$ 이고, PID 는 나머지를 적분항으로, ADRC 는 ESO 로 추정해 뺀다
- 되먹임만으로는 움직이는 목표를 못 따라간다. 첫 시험 180 mm 가 목표 미분 앞먹임, 대역폭, 역기전력 보상, 다축 동역학 앞먹임, 관측기 한 샘플 보정을 거쳐 1 mm 아래가 됐다
- 다축 동역학 상수 셋($$I_a, G_a, m_P$$)은 최소제곱으로 식별하면 CAD 근사보다 토크 오차가 1/4 이다
- 같은 앞먹임, 같은 대역폭에서 ADRC 가 탑재물 변화와 외란에 덜 민감하다
- 식별 적합도 2개와 PID 놓는 점은 기준 미달이고, 이유와 함께 결과 그대로 둔다

## 참고

- [J. Han, From PID to Active Disturbance Rejection Control, IEEE Trans. Industrial Electronics 56(3), 2009](https://www.semanticscholar.org/paper/From-PID-to-Active-Disturbance-Rejection-Control-Han/e18dbe93dc0c0a3b22559b08fb04d94f481aad3a)
- [Z. Gao, Scaling and Bandwidth-Parameterization Based Controller Tuning, ACC 2003](https://www.academia.edu/78433285/Scaling_and_bandwidth_parameterization_based_controller_tuning)
- [Adept s650H Quattro User Manual, robot specifications (Adept cycle)](https://www.manualsdir.com/manuals/753805/adept-s650h-quattro.html?page=91)
- [Omron X-Delta 제품 페이지](https://industrial.omron.eu/en/products/x-delta)
- A. Codourey, Dynamic Modeling of Parallel Robots for Computed-Torque Control Implementation, Int. J. Robotics Research 17(12), 1998 (서지만 확인)
- R. Miklosovic, A. Radke, Z. Gao, Discrete Implementation and Generalization of the Extended State Observer, ACC 2006 (서지만 확인)
- [관절 서보 사양](https://github.com/genie4youu/delta_pick_place/blob/main/models/delta_servo_%EC%82%AC%EC%96%91.md)
- [시험 스크립트 `run_stage03_tests.m`](https://github.com/genie4youu/delta_pick_place/blob/main/scripts/run_stage03_tests.m)
- [03 단계 문서 (이론, 설계와 구현, 결과)](https://github.com/genie4youu/delta_pick_place/tree/main/docs/stages/03_joint_control)
