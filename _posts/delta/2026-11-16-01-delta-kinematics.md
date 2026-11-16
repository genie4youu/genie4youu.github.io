---
title: 01. 기구학 — 관절각과 플랫폼 위치를 오가는 두 풀이
date: 2026-11-16 09:01:00 +0900
description: 델타로봇의 역기구학과 순기구학을 다리 하나의 구속식에서 유도하고, 나눗셈 예외가 없는 풀이로 바꿔 Williams(2016)의 수치 예제 4개와 대조한 기록. 논문 PDF 에서 빠진 부호를 확정한 방법과 일부러 심은 결함 3개로 검사를 시험한 결과를 함께 적는다.
categories: [델타로봇, 기구와 모델]
tags: [delta-robot, kinematics, matlab, robotics, 검증]
math: true
image:
  path: /assets/img/delta/02-robot.png
  alt: 모터 하우징, 끝이 가늘어지는 위팔, 평행한 막대 쌍, 흡착 그리퍼로 이루어진 델타로봇
---

> **프로젝트:** [genie4youu/delta_pick_place](https://github.com/genie4youu/delta_pick_place) / MATLAB R2025b Update 5 / 확인일 2026-11-16
> **기준 출처:** [R. L. Williams II, The Delta Parallel Robot: Kinematics Solutions, 2016](https://people.ohio.edu/williams/html/PDF/DeltaKin.pdf)
> **시리즈:** [목차](/posts/00-delta-series/) | 다음 → [02. Simscape Multibody 로 닫힌 고리 기구 짓기](/posts/02-delta-mechanism/)

플랫폼 위치에서 관절각을 구하는 역기구학과 그 반대인 순기구학을 다리 하나의 구속식에서 유도해 MATLAB 함수로 만든다. 두 풀이 모두 논문 방식에서 바꿔 경우 나누기와 나눗셈 예외를 없앴고, 논문의 수치 예제 4개와 반올림 범위 안에서 맞는다. 작업공간 표본 120점에서 `fk(ik(p))` 와 `p` 의 차이는 1e−10 m 미만이다.

이 단계의 목표는 이후 단계가 모두 기대는 기준값을 만드는 것이다. 02편의 Simscape 모델은 플랫폼 위치를 이 순기구학과 비교해 검증하고, 03편의 관절 서보는 목표 위치를 이 역기구학으로 관절 목표로 바꾼다.

## 1. 구조 — 관절각 3개와 위치 3개

![델타로봇](/assets/img/delta/02-robot.png)
_모터와 감속기가 달린 하우징, 끝이 가늘어지는 위팔, 평행한 탄소봉 쌍, 흡착 그리퍼. 02편의 모양 정의로 그린 그림_

베이스에 고정된 회전 모터 셋이 위팔(길이 $$L$$)을 돌린다. 위팔 끝(무릎)에서 평행사변형 아래팔(길이 $$l$$)이 플랫폼으로 내려간다. 평행사변형이 플랫폼을 늘 수평으로 붙잡아 두므로 플랫폼은 회전하지 않고 x, y, z 로만 움직인다. 그래서 관절각 3개와 위치 3개가 서로 대응한다. 평행사변형이 왜 회전을 막는지는 02편에서 다룬다.

기구학 계산에서는 평행사변형을 무릎과 발목을 잇는 가상의 막대 하나로 본다. 두 막대의 가운데 선이 정확히 그 선이기 때문이다.

## 2. 좌표와 치수

치수는 지어내지 않고 논문의 예제 치수를 쓴다. 논문이 ABB IRB 360-1/1600 그림에서 축척해 쓴 값이고, 같은 논문에 역기구학과 순기구학 수치 예제가 있어 구현을 숫자로 대조할 수 있다.

| 기호 | 뜻 | 값 |
| --- | --- | --- |
| $$s_B$$, $$s_P$$ | 베이스 삼각형, 플랫폼 삼각형의 한 변 | 0.567 m, 0.076 m |
| $$L$$, $$l$$ | 위팔 길이, 아래팔(막대) 길이 | 0.524 m, 1.244 m |
| $$h$$ | 평행사변형 폭 | 0.131 m |
| $$w_B$$ | 원점에서 엉덩이(모터 축)까지 | $$\frac{\sqrt{3}}{6} s_B$$ = 0.1637 m |
| $$u_P$$ | 플랫폼 중심에서 발목까지 | $$\frac{\sqrt{3}}{3} s_P$$ = 0.0439 m |
| $$\mathbf{u}_i$$ | 다리 i 의 반지름 방향 단위벡터 | 방위각 −90°, 30°, 150° |
| $$\theta_i$$ | 위팔 각도 | 0 = 수평, 양수 = 아래로 |

기준 좌표 {B} 는 원점이 베이스 삼각형 중심이고 z 가 위쪽이다. 플랫폼은 음의 z 에서 일한다. 논문과 같은 관례다.

## 3. 다리 하나의 구속식

다리 i 의 무릎 $$\mathbf{A}_i$$ 와 발목 $$\mathbf{S}_i$$ 는 플랫폼 중심 $$\mathbf{p}$$ 로 이렇게 쓴다.

$$
\mathbf{A}_i = (w_B + L\cos\theta_i)\,\mathbf{u}_i - L\sin\theta_i\,\mathbf{e}_z,
\qquad
\mathbf{S}_i = \mathbf{p} + u_P\,\mathbf{u}_i
$$

아래팔 길이가 $$l$$ 이어야 하므로 $$\lVert \mathbf{S}_i - \mathbf{A}_i \rVert = l$$ 이다. $$a = w_B - u_P$$, $$\mathbf{d} = \mathbf{p} - a\,\mathbf{u}_i$$ 로 두고 제곱해 정리하면 다리마다 같은 모양의 식 하나가 남는다.

$$
E\cos\theta_i + F\sin\theta_i + G = 0,
\qquad
E = -2L\,(\mathbf{d}\cdot\mathbf{u}_i),\quad F = 2Lz,\quad G = \lVert\mathbf{d}\rVert^2 + L^2 - l^2
$$

다리 1 ($$\mathbf{u}_1 = (0, -1, 0)$$) 에 대입하면 논문의 $$E_1 = 2L(y + a)$$, $$F_1 = 2zL$$, $$G_1 = x^2 + y^2 + z^2 + a^2 + L^2 + 2ya - l^2$$ 가 그대로 나온다. 논문은 다리마다 다른 상수로 식 셋을 따로 쓰는데, 단위벡터 하나로 일반화하면 세 다리가 같은 식이라 코드도 하나다. 오타가 날 자리가 세 곳에서 한 곳으로 준다.

## 4. 역기구학 — 진폭과 위상으로 묶는다

$$E\cos\theta + F\sin\theta$$ 를 $$R\cos(\theta - \psi)$$ 하나로 묶는다.

$$
R = \sqrt{E^2 + F^2},\quad \psi = \operatorname{atan2}(F, E)
\quad\Rightarrow\quad
\theta = \psi \pm \arccos\!\left(-\frac{G}{R}\right)
$$

- $$\lvert G \rvert > R$$ 이면 그 다리가 닿지 않는다. 작업공간 밖이라는 판정이 이 비교 하나로 끝난다
- 해가 둘이다. 무릎이 바깥으로 꺾인 쪽, 즉 $$\cos\theta$$ 가 큰 쪽을 쓴다. 다리마다 둘이니 조합은 8가지다

논문은 탄젠트 반각 $$t = \tan(\theta/2)$$ 로 이차식을 만든다. 이 방법은 $$G - E$$ 로 나누는 과정이 있어서 그 값이 0 이 되는 자세($$\theta = 180°$$ 해)를 따로 처리해야 한다. 위 형태에는 나눗셈이 없다.

## 5. 순기구학 — 세 구의 교점을 이차식 하나로

각도를 알면 무릎을 안다. 플랫폼은 회전하지 않으므로, 무릎을 안쪽으로 $$u_P$$ 만큼 옮긴 점 $$\mathbf{C}_i = \mathbf{A}_i - u_P\,\mathbf{u}_i$$ 에서 플랫폼 중심까지가 정확히 $$l$$ 이다. 순기구학은 세 구의 교점 문제다.

$$
\lVert \mathbf{p} - \mathbf{C}_i \rVert^2 = l^2,\qquad i = 1, 2, 3
$$

1번 식을 2번, 3번 식에서 빼면 $$\lVert\mathbf{p}\rVert^2$$ 항이 사라져 일차식 둘이 남는다.

$$
2\,(\mathbf{C}_j - \mathbf{C}_1)\cdot\mathbf{p} = \lVert\mathbf{C}_j\rVert^2 - \lVert\mathbf{C}_1\rVert^2,\qquad j = 2, 3
$$

이 둘을 x, y 에 대해 풀면 $$[x;\,y] = \mathbf{e} + \mathbf{f}\,z$$, 즉 z 의 일차식이 된다. 1번 구에 대입하면 z 의 이차식 하나가 되고, 두 근 중 베이스 아래쪽(작은 z)을 고른다.

논문의 일반 알고리즘은 세 구 중심의 높이가 같을 때 0 으로 나누기 때문에 그 경우용 알고리즘을 따로 둔다. 위 방법에서 푸는 2×2 행렬은 중심들의 수평 위치로만 이뤄져 있어 높이가 같아도 특이해지지 않는다. 세 θ 가 같은 자세는 델타로봇이 가장 자주 지나가는 자세인데, 여기서 경우를 나눌 필요가 없어진다. 남는 특이 경우는 세 중심의 수평 위치가 한 직선에 놓이는 자세(작업공간 밖)이고, 행렬식으로 판정해 실패를 돌려준다.

## 6. 고른 것과 이유

| 부분 | 대안 | 선택 | 이유 |
| --- | --- | --- | --- |
| 다리별 식 | 논문처럼 다리마다 다른 상수 | 단위벡터 $$\mathbf{u}_i$$ 하나로 일반화 | 세 다리가 같은 함수를 쓴다 |
| 역기구학 | 탄젠트 반각 | 진폭과 위상 합성 | 분모 0 예외가 없다 |
| 순기구학 | 논문 부록 A 와 B 를 바꿔 쓰기 | x, y 를 z 의 일차식으로 | 경우 나누기가 없다 |
| 실패 표현 | 오류(error) 던지기 | `ok` 플래그와 NaN | 다음 단계의 Simulink 와 Stateflow 에서 도달 불가를 신호로 다뤄야 한다 |

코드는 `src/+delta/` 에 함수 여섯 개다.

| 파일 | 하는 일 |
| --- | --- |
| [`params.m`](https://github.com/genie4youu/delta_pick_place/blob/main/src/%2Bdelta/params.m) | 치수와 좌표 관례 (단위 m, rad) |
| [`legCoefficients.m`](https://github.com/genie4youu/delta_pick_place/blob/main/src/%2Bdelta/legCoefficients.m) | 다리 i 의 $$E, F, G$$ |
| [`ik.m`](https://github.com/genie4youu/delta_pick_place/blob/main/src/%2Bdelta/ik.m) | 역기구학, 무릎 바깥 해 선택 → `[theta, ok, branches]` |
| [`knees.m`](https://github.com/genie4youu/delta_pick_place/blob/main/src/%2Bdelta/knees.m) | 무릎 점 (검사와 그림용) |
| [`sphereCentres.m`](https://github.com/genie4youu/delta_pick_place/blob/main/src/%2Bdelta/sphereCentres.m) | 순기구학의 구 중심 $$\mathbf{C}_i$$ |
| [`fk.m`](https://github.com/genie4youu/delta_pick_place/blob/main/src/%2Bdelta/fk.m) | 순기구학 → `[pos, ok]` |

```matlab
p = delta.params();
theta = delta.ik([0.3; 0.5; -1.1], p);   % 플랫폼 위치(m) -> 관절각(rad)
pos   = delta.fk(theta, p);             % 관절각 -> 플랫폼 위치
```

## 7. 논문 수치 예제와 대조

| 예제 | 입력 | 논문 | 이 구현 |
| --- | --- | --- | --- |
| 역기구학, 기준 자세 | p = (0, 0, −0.9) m | 20.5°, 20.5°, 20.5° | −20.547°, −20.547°, −20.547° |
| 역기구학, 일반 자세 | p = (0.3, 0.5, −1.1) m | 47.5°, 11.6°, 21.4° | 47.504°, −11.569°, 21.378° |
| 순기구학, 기준 자세 | θ = (0, 0, 0) | z = 1.065 m | (0, 0, −1.0645) m |
| 순기구학, 일반 자세 | θ = (10°, 20°, 30°) | (0.108, 0.180, 1.244) m | (0.1081, −0.1803, −1.2435) m |

크기는 네 예제 모두 논문 반올림(0.1°, 1 mm) 범위 안에서 맞는다. 허용오차는 반올림의 절반 남짓인 0.06°, 0.6 mm 로 두었다.

> 논문 칸의 부호는 그대로 믿을 수 없다. PDF 에서 `pdftotext -layout` 으로 글자를 뽑는 과정에서 빼기 기호가 전부 빠졌다. 표 값은 정의식($$w_B = \frac{\sqrt{3}}{6}s_B$$ 등)으로 다시 계산해 맞췄다.
{: .prompt-warning }

부호는 예제끼리의 관계로 확정했다.

- θ = 0 에서 z = −1.065 m 다. 플랫폼이 베이스 아래에 있으니 z 는 위쪽이 양수다
- θ = (10°, 20°, 30°) 에서 z = −1.244 m 로 θ = 0 일 때보다 낮다. 그러니 θ 양수는 팔이 아래로 내려가는 방향이다
- 그러면 플랫폼을 θ = 0 높이보다 올린 z = −0.9 m 에서는 팔이 위로 들려야 하고, 실제로 −20.5° 가 나온다. 일반 자세의 둘째 다리(−11.6°)도 같은 이유로 음수다

## 8. 단위검사 9개와 결함 심기

[`DeltaKinematicsTest.m`](https://github.com/genie4youu/delta_pick_place/blob/main/tests/unit/DeltaKinematicsTest.m) 에 9개를 두었다. 표본은 반지름 0, 0.2, 0.4 m × 방위 8개 × 높이 −1.25 ~ −0.85 m 5개 = 120점이다.

| 검사 | 보는 것 | 기준 | 결과 |
| --- | --- | --- | --- |
| 논문 예제 4개 | 위 표 | 0.06°, 0.6 mm | 통과 |
| `ikSatisfiesLowerArmLength` | 역기구학 결과로 무릎과 발목 사이 거리를 직접 재서 $$l$$ 인가. `legCoefficients` 의 유도와 독립인 검사다 | 1e−12 m, 120점 | 통과 |
| `fkInvertsIk` | `fk(ik(p)) = p` | 1e−10 m, 120점 | 통과 |
| `ikReturnsKneeOutBranch` | 바깥 해를 골랐는가 | $$\cos\theta$$ 비교 | 통과 |
| `unreachablePointIsReported` | 닿지 않는 점 | `ok = false`, NaN | 통과 |
| `equalHeightCentresAreSolved` | 논문이 별도 알고리즘을 쓰는 경우 | 세 구까지 거리 = $$l$$ | 통과 |

검사가 통과만 하고 실패를 못 낸다면 검사로서 쓸모가 없다. 일부러 틀린 값을 넣고 역기구학 일반 자세를 다시 계산했다. 허용오차는 0.06° 다.

| 넣은 결함 | 논문과의 최대 차이 | 판정 |
| --- | --- | --- |
| 위팔 길이 $$L$$ +1% | 0.211° | 실패로 잡힘 |
| 다리 방향 +1° | 0.608° | 실패로 잡힘 |
| 발목 오프셋 부호 반전 ($$a = w_B + u_P$$) | 기준 자세 −12.7° (논문 −20.5°) | 실패로 잡힘 |

## 9. 한계

- 점 기구학만 있다. 속도(야코비안)는 03편에서 목표 속도와 가속도를 관절로 옮길 때 경로를 따라 수치 미분하는 방식으로 들어간다
- 작업공간 경계를 그리지 않았다. 표본 120점이 모두 닿는 것만 확인했다
- 논문 PDF 는 글자 추출본으로 읽었다. 그림과 표의 정렬은 정의식으로 다시 계산해 맞춘 값이다

## 10. 정리

- 다리 하나의 구속식은 $$E\cos\theta_i + F\sin\theta_i + G = 0$$ 이고, 단위벡터 $$\mathbf{u}_i$$ 로 쓰면 세 다리가 같은 식이다
- 역기구학은 $$R\cos(\theta - \psi)$$ 로 묶으면 나눗셈이 없고, 도달 가능 여부가 $$\lvert G\rvert \le R$$ 로 판정된다
- 순기구학은 구 방정식의 차로 x, y 를 z 의 일차식으로 만들면 이차식 하나로 끝나고, 세 θ 가 같은 자세에서도 경우를 나누지 않는다
- 논문 예제 4개가 반올림 범위 안에서 맞는다. PDF 추출에서 빠진 부호는 예제끼리의 관계로 확정했다
- 결함 3개를 심어 검사가 실제로 실패를 내는 것을 확인했다

## 참고

- [R. L. Williams II, The Delta Parallel Robot: Kinematics Solutions, Ohio University, 2016](https://people.ohio.edu/williams/html/PDF/DeltaKin.pdf)
- [프로젝트 코드 `src/+delta/`](https://github.com/genie4youu/delta_pick_place/tree/main/src/%2Bdelta)
- [01 단계 문서 (이론, 설계와 구현, 결과)](https://github.com/genie4youu/delta_pick_place/tree/main/docs/stages/01_kinematics)
- [설계 결정 기록](https://github.com/genie4youu/delta_pick_place/blob/main/docs/DECISIONS.md)
