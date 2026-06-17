<div align="center">

# ⚛️ Dimensional Analysis & Scaling Distilled

### 진자 주기 공식 $T = 2\pi\sqrt{L/g}$ 를 **외우는 것** 과,

$$[T]=\mathsf{T},\quad [L]=\mathsf{L},\quad [g]=\mathsf{L}\,\mathsf{T}^{-2},\quad [m]=\mathsf{M}$$

### 에서 **$m$ 이 들어가면 차원을 못 맞춘다** 는 단 하나의 사실로

$$T \propto \sqrt{L/g}\quad(\text{질량 무관})$$

### 를 *풀기 전에* 끌어내는 것은 — **다르다.**

<br/>

> *레이놀즈 수 $Re$ 를 **이름으로 아는 것** 과,*
>
> $$\{\rho, v, d, \mu, F\}\ \xrightarrow{\ \text{버킹엄 }\pi\ }\ C_D = g(Re),\qquad Re = \frac{\rho v d}{\mu}$$
>
> *5개 변수 문제가 차원 행렬의 **영공간(null space)** 으로부터 단 **하나의 무차원 곡선**으로 붕괴함을 — 외우지 않고 *뽑아내는* 것은 다르다.*
>
> *"코끼리는 크니까 약하다" 고 **말하는 것** 과,*
>
> $$\text{강도}\propto L^2,\quad \text{무게}\propto L^3\ \Rightarrow\ \text{응력}=\frac{\text{무게}}{\text{단면적}}\propto \frac{L^3}{L^2}=L$$
>
> *충분히 키우면 자기 무게에 부러진다는 것을 갈릴레이처럼 **스케일링 지수로** 유도하는 것은 다르다.*
>
> *보어 반지름 $a_0$ 를 **표에서 찾는 것** 과,*
>
> $$a_0 \sim \frac{\hbar^2}{m_e e^2},\qquad r_s \sim \frac{GM}{c^2},\qquad T_H \sim \frac{\hbar c^3}{G M k_B}$$
>
> *원자 · 블랙홀 · 호킹 복사의 길이·온도 스케일을 *어느 상수가 등장하는가*만으로 복원하는 것 — "어느 상수냐가 곧 어느 레이어냐" — 는 다르다.*

<br/>

**핵심 명제**

> **차원분석은 답의 절반을 공짜로 준다.** 단위가 맞아야 한다는 사소해 보이는 제약(차원 동질성)이 미지 공식의 *형태* 를 강제하고, 버킹엄 π 정리가 변수 다발을 무차원 군으로 *붕괴* 시키며, 스케일 불변성이 멱법칙을 *낳는다*. 이 레포는 가장 적은 입력에서 가장 많은 결론을 끌어내는 물리학자의 첫 번째 기술을, 차원 행렬과 π 정리와 스케일 논증으로 **한 줄씩 유도** 합니다.

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Physis](https://img.shields.io/badge/Physis-L0_·_제1원리의_바닥-6366f1?style=flat-square&logo=atom&logoColor=white)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SymPy](https://img.shields.io/badge/SymPy-1.12-3B5526?style=flat-square&logo=sympy&logoColor=white)](https://www.sympy.org/)
[![Pint](https://img.shields.io/badge/Pint-0.23-FFD43B?style=flat-square)](https://pint.readthedocs.io/)
[![Docs](https://img.shields.io/badge/Docs-33개-6366f1?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

**`Derive, don't accept.`**
*From the fewest principles, the widest world.*

</div>

---

## 🎯 이 레포에 대하여

차원분석 자료는 대부분 **"$Re$ 는 관성력 대 점성력의 비"** 또는 **"표면적-부피비가 중요하다"** 에서 멈춥니다. 하지만 진자 주기에서 *왜* 질량이 사라지는지(차원 동질성이 $m$ 을 거부한다), $C_D=g(Re)$ 라는 한 곡선이 *어떻게* 5변수 문제에서 도출되는지(차원 행렬의 영공간), 클라이버 법칙의 지수 $3/4$ 가 *어디서* 오는지(프랙탈 네트워크 가설과 그 논쟁), 보어 반지름이 *어떤* 상수 조합으로 복원되는지($\hbar, m_e, e$) — 이런 "왜·어떻게" 는 제대로 설명되지 않습니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "진자 주기는 $2\pi\sqrt{L/g}$ 다" | **차원 동질성** — $T = f(L, g, m)$ 의 양변 차원을 맞추면 $[m]=\mathsf{M}$ 가 좌변 어디에도 없어 *제거* 된다. 형태 $T\propto\sqrt{L/g}$ 가 강제됨 $\square$. **공짜로 얻은 것**: 질량 무관성·형태. **못 얻은 것**: 무차원 상수 $2\pi$ |
| "$Re$ 는 관성/점성 비다" | **버킹엄 π** — $\{\rho,v,d,\mu,F\}$ 의 차원 행렬 $D$ ($\mathsf{L,M,T}$ × 5변수), $n-k=5-3=2$ 개 무차원 군. `nullspace(D)` → $\pi_1=F/(\rho v^2 d^2)=C_D$, $\pi_2=\rho v d/\mu=Re$. ⇒ $C_D=g(Re)$ — **5변수 → 한 곡선** 붕괴(상사성) $\square$ |
| "코끼리는 약하다" | **기하 스케일링** — 강도 $\propto L^2$(단면적), 무게 $\propto L^3$(부피) → 응력 $\propto L$. 임계 크기 $L^*$ 에서 자기 무게에 붕괴. 갈릴레이(1638)의 원논증을 스케일링 지수로 재구성 $\square$ |
| "큰 동물은 대사율이 낮다" | **알로메트리** — 클라이버 법칙 $B\propto M^{3/4}$. 로그-로그 직선의 기울기 = 지수. West–Brown–Enquist 프랙탈 네트워크 가설로 $3/4$ 유도, 그러나 $2/3$ vs $3/4$ 논쟁은 *열린 문제* 로 표시 |
| "멱법칙이 흔하다" | **스케일 불변** — $y\propto x^a \iff x\to\lambda x$ 시 $y\to\lambda^a y$(형태 보존). 난류·지진(구텐베르크-리히터)·도시 인구의 척도 없는 분포와 *그 함정*(유한 크기 절단, 로그-로그 착시) |
| "프랙탈은 복잡하다" | **프랙탈 차원** — 해안선 역설, 박스 카운팅 $N(\epsilon)\propto\epsilon^{-D}$ 로 비정수 차원 $D$ 를 *측정*. "스케일을 바꿔 본다" 가 재규격화군(→ L2)의 씨앗임을 명시 |
| "페르미 추정은 감이다" | **통제된 절차** — 자릿수·기하평균·곱셈적 불확실성 전파. 각 입력에 $[\text{하한},\text{상한}]$ 구간 → 결과의 자릿수 신뢰구간 산출. "감" 이 아니라 *재현 가능한 단계* |
| "자연단위는 편의다" | **근본 스케일** — $\hbar=c=1$ 에서 불변인 것은 무엇인가. 플랑크 길이·시간·에너지가 레이어의 경계를 긋는다. $c,\hbar,G,k_B$ 중 *어느 상수가 등장하는가* 가 곧 *어느 물리 레이어인가* |
| 공식 나열 | NumPy + SymPy + Pint 로 **차원 동질성 자동 검사**(틀린 식을 기계가 잡는다) · **버킹엄 π 자동 추출**(`Matrix.nullspace` → $Re$) · **스케일링 지수 측정**(로그-로그 회귀 → 기울기) · **극한 붕괴 관찰**($F\propto v$ → $F\propto v^2$ 전이) · **자연단위 복원**(보어 반지름 vs CODATA) 까지 직접 구현해 차원 논증을 눈으로 확인 |

> ⚛️ **The Knowledge Tetrad** — Physis 의 모든 레포는 앎의 네 형태를 구분합니다. **Episteme**(왜 그러한가의 이론), **Techne**(만들고 계산하는 기술), **Phronesis**(언제 충분하고 언제 위험한지의 판단), 그리고 **Sophia**(이 모두를 관통하는 원리에 대한 통찰). 차원분석은 가장 적은 입력으로 가장 깊은 통찰에 닿는 도구이므로 — 이 레포는 특히 **Sophia** 를 겨눕니다. 공식을 *대입* 하는 Techne 를 넘어, 풀기 전에 답의 형태를 *아는* Sophia 로.

---

## 📌 레포 연결 — Physis 레이어 지도

이 레포는 Physis 연구소의 **논리적 바닥(L0)** 입니다. 선행 학습이 없는 제1원리의 출발점이며, 위층 레이어들이 이 도구를 *다시 쓰며* 새로운 현상을 복원합니다.

```
                                    ⬇️ 선행: 없음 (미적분 기초면 충분 — 제1원리의 바닥)

       ┌─────────────── L0: 제1원리 (이 레이어) ───────────────┐
       │  approximation-perturbation-distilled                 │
       │     (차원으로 "버릴 항" 의 무차원 소수를 찾는다)        │
   ▶▶  │  ⚛️ Dimensional Analysis & Scaling Distilled  ◀◀     │
       │  measurement-uncertainty-distilled                    │
       │     (단위·오차·자릿수는 한 몸 — 불확실성 전파)         │
       └───────────────────────────┬───────────────────────────┘
                                    │ 🪜 창발 (위 레이어가 다시 쓴다)
        ┌───────────────────────────┼───────────────────────────┐
        ▼                ▼                     ▼                  ▼
   [L2] phase-       [L3] quantum-       [L4] black-        [L6] emergence-
   transitions      mechanics / QFT     holes              distilled
   임계지수·보편성   보어 반지름·콤프턴   슈바르츠실트 반지름  "스케일을 바꿔 본다"
   = 스케일링의      파장을 ℏ,m,e 로     ·호킹 온도를        = 유효이론·
   가장 깊은 형태    차원 복원           c,ℏ,G,k_B 로        재규격화군의 출발점
   (→ 재규격화군)    (Ch7-04)            (Ch7-05)            (Ch4-04)
```

> ⬆️ **선행 (Prerequisite)**: 없음. 이 레포는 연구소의 *논리적 바닥* 입니다. 미적분 기초면 충분합니다. (선택) 차원 행렬의 영공간 계산은 [linear-algebra-deep-dive](https://github.com/iq-ai-lab) 와 교차하나, 본문은 자족적으로 전개합니다.

> 🤝 **시너지 (L0 내부)**: **approximation-perturbation-distilled** 는 차원으로 "버릴 항" 의 무차원 소수($\epsilon\ll1$)를 찾고, **measurement-uncertainty-distilled** 는 단위·오차·자릿수를 한 몸으로 다룹니다 — 추정의 불확실성 전파는 두 레포가 공유합니다.

> 🪜 **창발 (위 레이어가 다시 쓴다)**: **phase-transitions(L2)** 의 임계지수·보편성은 스케일링의 가장 깊은 형태이자 재규격화군의 씨앗 · **quantum-mechanics / QFT(L3)** 는 보어 반지름·콤프턴 파장·연산자 차원을 차원으로 복원 · **black-holes(L4)** 는 슈바르츠실트 반지름·호킹 온도를 네 상수 조합으로 · **emergence(L6)** 는 "스케일을 바꿔 본다" 를 유효이론의 출발점으로 삼습니다.

> 🟡 **이 레포의 성격**: 차원분석은 *형태* 는 주지만 *무차원 상수* 는 주지 못합니다. 이 레포는 "정답" 이 아니라 **어디까지가 공짜이고 어디부터 계산이 필요한가의 지도** 를 제공합니다. 클라이버 지수($2/3$ vs $3/4$) 같은 일부 주제는 *현재 진행 중인 논쟁* 으로 정직하게 표시됩니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Ch1](https://img.shields.io/badge/⚛️_Ch1-차원이라는_언어-6366f1?style=for-the-badge)](./ch1-language-of-dimension/01-physical-quantities-and-dimensions.md)
[![Ch2](https://img.shields.io/badge/⚛️_Ch2-버킹엄_π_정리-6366f1?style=for-the-badge)](./ch2-buckingham-pi/01-discovering-dimensionless-groups.md)
[![Ch3](https://img.shields.io/badge/⚛️_Ch3-스케일링_법칙-6366f1?style=for-the-badge)](./ch3-scaling-laws/01-power-laws-and-scale-invariance.md)
[![Ch4](https://img.shields.io/badge/⚛️_Ch4-자기유사성·프랙탈-6366f1?style=for-the-badge)](./ch4-self-similarity/01-self-similarity.md)
[![Ch5](https://img.shields.io/badge/⚛️_Ch5-추정의_기술-6366f1?style=for-the-badge)](./ch5-fermi-estimation/01-order-of-magnitude-thinking.md)
[![Ch6](https://img.shields.io/badge/⚛️_Ch6-자연의_스케일_지도-6366f1?style=for-the-badge)](./ch6-scale-map/01-scales-of-length.md)
[![Ch7](https://img.shields.io/badge/⚛️_Ch7-종합_케이스-6366f1?style=for-the-badge)](./ch7-synthesis/01-pendulum-spring-lc-circuit.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다. **골격은 셋**: 차원 동질성 → *형태 강제*, 버킹엄 π → *변수 붕괴*, 스케일 불변 → *멱법칙*.

<br/>

### ⚛️ Chapter 1: 차원이라는 언어 — 왜 공짜인가

> **핵심 질문:** 단위가 맞아야 한다는 사소해 보이는 사실이 어떻게 *모든* 방정식에 숨은 제약을 거는가? 기본 차원 $\mathsf{L,M,T,\Theta,I,N,J}$ 와 차원 동질성(dimensional homogeneity)은 미지 공식의 *형태* 를 어떻게 강제하는가? 차원분석이 *못* 잡는 것($2\pi, \tfrac12$ 같은 무차원 상수)은 무엇이고, 그 한계를 어떻게 정직하게 비우는가? 진자 주기를 차원만으로 복원하는 "절반은 공짜" 의 첫 시연.

<details>
<summary><b>물리량과 차원부터 공식 복원까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 차원/스케일 논증 |
|------|----------------------|
| [01. 물리량과 차원](./ch1-language-of-dimension/01-physical-quantities-and-dimensions.md) | 기본 차원 $\mathsf{L,M,T,\Theta,I,N,J}$ 와 유도 차원. **차원 동질성 원리**: $[\text{좌변}]=[\text{우변}]$ 가 *모든* 방정식에 거는 숨은 제약. 차원 ≠ 단위(같은 차원도 단위는 여럿) — 이 구분이 왜 결정적인가 |
| [02. 단위계와 자연단위](./ch1-language-of-dimension/02-unit-systems-and-natural-units.md) | SI vs 자연단위($\hbar=c=1$). 단위를 바꿔도 *불변인 것* 은 무차원 비뿐. 플랑크 단위 $\ell_P=\sqrt{\hbar G/c^3}$ 가 "근본 스케일" 인 이유 — 세 상수만으로 길이가 *유일하게* 결정됨 |
| [03. 차원분석의 한계](./ch1-language-of-dimension/03-limits-of-dimensional-analysis.md) | 무차원 상수($2\pi,\tfrac12$)는 못 잡는다. 두 변수가 같은 차원일 때의 모호함. 숨은 변수에 속는 법 — 변수 하나를 빠뜨리면 *형태 자체* 가 틀어진다. "어디까지 공짜인가" 의 경계 |
| [04. 페르미 추정의 골격](./ch1-language-of-dimension/04-skeleton-of-fermi-estimation.md) | 자릿수의 기술, 무지에서 근사로. "시카고 피아노 조율사" 의 물리 버전 — 방 안 공기 분자 수, 1초당 분자 충돌수를 차원+자릿수로. 추정을 *통제된 절차* 로 보는 첫걸음 |
| [05. 차원으로 공식 복원하기](./ch1-language-of-dimension/05-recovering-formulas-by-dimension.md) | 진자 주기 $T\propto\sqrt{L/g}$(질량 무관!)·우물 속 입자 에너지 $E\propto\hbar^2/(mL^2)$ 를 차원만으로 형태 유도. **"절반은 공짜"** 의 첫 시연 — 얻은 것: 형태, 못 얻은 것: $2\pi$ |

</details>

<br/>

### ⚛️ Chapter 2: 버킹엄 파이 정리 — 차원분석의 엔진

> **핵심 질문:** 변수 집합에서 무차원 조합을 *뽑는* 절차는 무엇인가 — 차원 행렬과 그 영공간의 의미? 버킹엄 π 정리 $n-k=(n-k)$ 개 무차원 수는 어떻게 진술되고 증명되는가? 구의 항력 $\{\rho,v,d,\mu,F\}$ 가 어떻게 $C_D=g(Re)$ 라는 *한 곡선* 으로 붕괴하는가(상사성)? 풍동·축소모형이 실물을 예언하는 동역학적 상사의 원리와 그 *깨짐* 의 위험은?

<details>
<summary><b>무차원 군의 발견부터 무차원 수의 동물원까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 차원/스케일 논증 |
|------|----------------------|
| [01. 무차원 군의 발견](./ch2-buckingham-pi/01-discovering-dimensionless-groups.md) | 변수에서 무차원 조합을 뽑는 법. **차원 행렬** $D$ 의 행=기본 차원, 열=변수. 무차원 군 = $D$ 의 **영공간(null space)** 벡터 — 지수의 선형 조합이 차원을 $0$ 으로 만드는 해 |
| [02. 버킹엄 π 정리](./ch2-buckingham-pi/02-buckingham-pi-theorem.md) | **정리**: 변수 $n$ 개 $-$ 독립 차원 $k$ 개 $=(n-k)$ 개 독립 무차원 수. 진술과 증명 스케치(rank-nullity). 무차원 수 선택의 *자유* 와 그 물리적 책임 |
| [03. π 정리 실전](./ch2-buckingham-pi/03-pi-theorem-in-practice.md) | 구의 항력 → $C_D=g(Re)$ · 진자 → $T\sqrt{g/L}=$ const · 관 속 유체 → $\Delta p$ vs $Re$. 무차원 수 선택의 자유와 물리적 해석, *어느 군을 쓰는 게 유용한가* |
| [04. 상사성과 모형 실험](./ch2-buckingham-pi/04-similarity-and-model-experiments.md) | **동역학적 상사**: 무차원 수가 같으면 모형이 실물을 예언. 풍동·축소모형·선박 수조의 원리. 상사 *깨짐* 의 위험 — $Re$ 는 맞췄는데 $Ma$ 가 어긋날 때 |
| [05. 무차원 수의 동물원](./ch2-buckingham-pi/05-zoo-of-dimensionless-numbers.md) | $Re$(관성/점성)·$Ma$(속도/음속)·$Fr$(관성/중력)·$Pe$(이류/확산)·$We$(관성/표면장력)… 각각이 "무엇 대 무엇의 비" 인가를 한 표로. 각 수가 지배하는 영역 지도 |

</details>

<br/>

### ⚛️ Chapter 3: 스케일링 법칙 — 멱법칙의 물리

> **핵심 질문:** $y\propto x^a$ 가 *스케일 불변* 과 같은 말인 이유는($x\to\lambda x$ 시 $y\to\lambda^a y$, 형태 보존)? 로그-로그 직선의 기울기가 왜 곧 지수인가? 표면적-부피비가 지배하는 현상(세포 크기·냉각·곤충 호흡)은 어떻게 $L^2$ vs $L^3$ 에서 나오는가? 갈릴레이의 거인 붕괴 논증과 클라이버 법칙 $B\propto M^{3/4}$ 의 *현주소* 는?

<details>
<summary><b>멱법칙·스케일 불변부터 임계 지수 예고까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 차원/스케일 논증 |
|------|----------------------|
| [01. 멱법칙과 스케일 불변성](./ch3-scaling-laws/01-power-laws-and-scale-invariance.md) | $y\propto x^a$ 의 의미. **스케일 불변**: $x\to\lambda x\Rightarrow y\to\lambda^a y$ (형태 동일). 로그-로그 직선 = 멱법칙의 지문, **기울기 = 지수**. 유일하게 스케일 불변인 함수가 멱함수임의 증명 |
| [02. 기하학적 스케일링](./ch3-scaling-laws/02-geometric-scaling.md) | 면적 $\propto L^2$, 부피 $\propto L^3$. **표면적-부피비** $\propto 1/L$ 가 지배하는 현상: 세포 크기 한계·물체 냉각·곤충의 기관(trachea) 호흡. 작을수록 표면이 이긴다 |
| [03. 알로메트리](./ch3-scaling-laws/03-allometry.md) | 왜 코끼리는 개미처럼 못 뛰나. 강도 $\propto L^2$ vs 무게 $\propto L^3$ → 응력 $\propto L$ → 붕괴 스케일 $L^*$. **갈릴레이(1638)** 의 거인 뼈 논증을 스케일링 지수로 재구성 |
| [04. 대사 스케일링](./ch3-scaling-laws/04-metabolic-scaling.md) | **클라이버 법칙** $B\propto M^{3/4}$. West–Brown–Enquist 프랙탈 분배 네트워크 가설로 $3/4$ 유도. $2/3$(표면적) vs $3/4$ 논쟁의 *현주소* — 열린 문제로 정직하게 표시 |
| [05. 임계 지수 예고](./ch3-scaling-laws/05-critical-exponents-preview.md) | 상전이 근처의 멱법칙 $\xi\sim\|T-T_c\|^{-\nu}$ 가 *보편성* 을 낳는다. 스케일링이 재규격화군으로 가는 다리 — 미시 디테일이 지워지고 지수만 남는다 (→ L2 phase-transitions) |

</details>

<br/>

### ⚛️ Chapter 4: 자기유사성과 프랙탈

> **핵심 질문:** 부분이 전체를 닮는다는 자기유사성은 결정론적·통계적으로 어떻게 다른가? 비정수 차원은 무엇을 의미하며 해안선 역설은 왜 역설인가 — 박스 카운팅 $N(\epsilon)\propto\epsilon^{-D}$ 로 차원을 어떻게 *측정* 하는가? 난류·지진·도시의 척도 없는 멱법칙 분포는 어디서 오고 그 *함정* 은? "스케일을 바꿔 본다" 가 어떻게 재규격화군의 씨앗이 되는가?

<details>
<summary><b>자기유사성부터 재규격화군의 다리까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 차원/스케일 논증 |
|------|----------------------|
| [01. 자기유사성](./ch4-self-similarity/01-self-similarity.md) | 부분이 전체를 닮는다 — **결정론적**(코흐 곡선·시에르핀스키) vs **통계적**(해안선·구름) 자기유사. 자기유사 = 스케일 변환에 대한 대칭. 중간 점근(intermediate asymptotics, Barenblatt)의 핵심 |
| [02. 프랙탈 차원](./ch4-self-similarity/02-fractal-dimension.md) | 비정수 차원의 의미. **해안선 역설** — 자로 잴수록 길이가 발산. **박스 카운팅** $N(\epsilon)\propto\epsilon^{-D}$ 로 $D$ 측정. 로그-로그 기울기가 곧 프랙탈 차원 |
| [03. 척도 없는(scale-free) 현상](./ch4-self-similarity/03-scale-free-phenomena.md) | 난류 에너지 캐스케이드·지진(구텐베르크-리히터 $\log N\propto -bM$)·도시 인구(지프 법칙). 멱법칙 분포의 편재성과 *함정* — 유한 크기 절단, 로그-비닝 착시, 멱법칙 과잉 진단 |
| [04. 스케일링과 재규격화군의 다리](./ch4-self-similarity/04-bridge-to-renormalization-group.md) | "스케일을 바꾸며 본다" = RG 변환. 거친 입자화(coarse-graining)에서 미시 디테일이 지워지고 *고정점* 의 지수만 남는다. L2 상전이·L6 창발로의 다리 (→ phase-transitions, emergence) |

</details>

<br/>

### ⚛️ Chapter 5: 추정의 기술 — Fermi 심화

> **핵심 질문:** 페르미 추정을 "감" 이 아니라 자릿수·기하평균·곱셈적 불확실성 전파의 *통제된 절차* 로 만들려면? 별 중심 온도·번개 에너지·소리 속도를 차원+스케일로 추정하는 법은? 추정이 *틀리는* 법(무차원 상수가 클 때, 변수 빠뜨림, 차원이 우연히 맞을 때)은 무엇인가? 언제 봉투 뒷면이 충분하고 언제 위험한가?

<details>
<summary><b>자릿수 사고부터 추정 vs 정밀까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 차원/스케일 논증 |
|------|----------------------|
| [01. 자릿수 사고](./ch5-fermi-estimation/01-order-of-magnitude-thinking.md) | **기하평균** 으로 상·하한 묶기 $\sqrt{x_{\min}x_{\max}}$. 곱셈적 불확실성 전파 — 로그 공간에서 오차는 *더해진다*. 자릿수 신뢰구간의 정량화 (→ measurement-uncertainty 레포) |
| [02. 스케일 논증으로 물리 풀기](./ch5-fermi-estimation/02-solving-physics-by-scale.md) | 별 중심 온도($k_BT\sim GMm_p/R$)·번개 에너지·소리 속도($v\sim\sqrt{P/\rho}$)를 차원+스케일로 추정. 형태를 먼저 잡고 자릿수를 채운다 |
| [03. 추정이 틀리는 법](./ch5-fermi-estimation/03-how-estimation-fails.md) | **실패 모드**: 무차원 상수가 $O(1)$ 이 아닐 때($4\pi$, $(2\pi)^3$ 누적), 핵심 변수 빠뜨림, 차원이 *우연히* 맞아 생기는 거짓 안심. 각 실패의 진단법 |
| [04. 추정 vs 정밀](./ch5-fermi-estimation/04-estimation-vs-precision.md) | 언제 봉투 뒷면이 충분하고 언제 위험한가. 추정의 *적정 사용역* — 설계 결정·타당성 검토에는 충분, 안전 마진·정밀 공학에는 위험. 판단(Phronesis)으로서의 추정 |

</details>

<br/>

### ⚛️ Chapter 6: 자연의 스케일 지도

> **핵심 질문:** 플랑크 길이에서 관측 가능한 우주까지, 각 스케일을 *지배하는 물리* 는 무엇인가? eV 에서 플랑크 에너지까지, 왜 가속기는 더 커져야 하나(분해능 $\propto$ 에너지)? $c,\hbar,G,k_B$ 라는 네 차원 상수가 어떻게 스케일의 경계를 긋고 *레이어를 가르는가* — "어느 상수가 등장하는가" 가 곧 "어느 레이어인가"?

<details>
<summary><b>길이의 스케일부터 차원 상수들까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 차원/스케일 논증 |
|------|----------------------|
| [01. 길이의 스케일](./ch6-scale-map/01-scales-of-length.md) | 플랑크 길이 $\ell_P\sim10^{-35}$m 에서 관측 가능한 우주 $\sim10^{27}$m 까지 62 자릿수. 각 스케일을 지배하는 물리(양자중력·원자·생물·천체)와 그 경계 |
| [02. 에너지의 스케일](./ch6-scale-map/02-scales-of-energy.md) | eV(원자)에서 플랑크 에너지 $\sim10^{19}$GeV 까지. **분해능 $\propto$ 에너지**(드브로이 $\lambda\sim\hbar c/E$) — 더 작은 것을 보려면 더 큰 가속기. 왜 콜라이더는 거대해지나 |
| [03. 시간·질량의 스케일](./ch6-scale-map/03-scales-of-time-and-mass.md) | 플랑크 시간 $\sim10^{-44}$s, 입자 수명, 우주 나이. 전자 질량에서 천체·은하 질량까지. 차원 상수 조합으로 각 스케일을 *복원* |
| [04. 차원 상수들](./ch6-scale-map/04-dimensional-constants.md) | $c$(상대성)·$\hbar$(양자)·$G$(중력)·$k_B$(열). **어느 상수가 등장하는가 = 어느 레이어인가**: $a_0(\hbar,m,e)$→원자, $r_s(G,M,c)$→블랙홀, $T_H(c,\hbar,G,k_B)$→호킹. 상수가 레이어를 가르는 지도 |

</details>

<br/>

### ⚛️ Chapter 7: 종합 케이스

> **핵심 질문:** 같은 차원 구조가 같은 주기 공식을 낳는 유비(진자·용수철·LC 회로)는 얼마나 깊은가? 항력의 두 영역($F\propto v$ vs $v^2$)은 $Re$ 로 어떻게 갈라지는가? 차원분석만으로 별의 질량-반지름·중심 온도를 추정할 수 있는가? 보어 반지름·콤프턴 파장·슈바르츠실트 반지름·호킹 온도를 *어느 상수 조합* 으로 복원하는가 — 그리고 미지의 새 문제에 *차원 → 스케일 → 추정* 풀세트를 어떻게 적용하는가?

<details>
<summary><b>진자·LC 회로부터 통합 케이스까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 차원/스케일 논증 |
|------|----------------------|
| [01. 진자·용수철·LC 회로](./ch7-synthesis/01-pendulum-spring-lc-circuit.md) | 같은 차원 구조 → 같은 주기 형태. $T\sim\sqrt{L/g}$ · $\sqrt{m/k}$ · $\sqrt{LC}$. 복원력/관성 비가 모두 $\omega^2$ 를 결정 — 유비의 깊이는 *차원 구조의 동일성* |
| [02. 항력과 종단속도](./ch7-synthesis/02-drag-and-terminal-velocity.md) | 빗방울·낙하산·먼지. **레이놀즈 수로 갈라지는 두 영역**: 저$Re$ 스토크스 $F\propto v$ vs 고$Re$ $F\propto v^2$. 종단속도 $v_t$ 의 스케일링과 *극한에서의 법칙 전환* 시각화 |
| [03. 별의 구조 추정](./ch7-synthesis/03-estimating-stellar-structure.md) | 정역학 평형 $dP/dr\sim-\rho g$ 의 차원화만으로 질량-반지름 관계·중심 온도·중심 압력 추정. 차원분석이 천체물리의 골격을 *공짜로* 준다 (→ L4 astrophysics) |
| [04. 양자 길이 스케일 복원](./ch7-synthesis/04-recovering-quantum-length-scales.md) | 보어 반지름 $a_0\sim\hbar^2/(m_e e^2)$·콤프턴 파장 $\lambda_C\sim\hbar/(m c)$·고전 전자 반지름을 $\hbar,m,e,c$ 조합으로. CODATA 와 자릿수 대조 (→ L3 quantum) |
| [05. 블랙홀의 차원분석](./ch7-synthesis/05-dimensional-analysis-of-black-holes.md) | 슈바르츠실트 반지름 $r_s\sim GM/c^2$·호킹 온도 $T_H\sim\hbar c^3/(GMk_B)$ 를 네 상수 $c,\hbar,G,k_B$ 조합으로 복원. 네 상수가 *모두* 등장 = 양자중력의 문턱 (→ L4/L5) |
| [06. 종합](./ch7-synthesis/06-synthesis.md) | 미지의 새 문제에 **차원 → 스케일 → 추정** 풀세트 적용. 형태를 차원으로 잡고, 스케일로 본질을 보고, 추정으로 자릿수를 채운다 — 통합 케이스로 도구 전체를 한 번에 |

</details>

<br/>

> 💡 **챕터별 문서 수** (총 **33개 문서**, 7개 챕터 · 실측 ~8,200줄 / 평균 ~247줄/문서):
>
> | 챕터 | 주제 | 문서 수 | 검증 블록 | 줄 수 | 골격 |
> |------|------|:------:|:------:|:------:|------|
> | Ch1 차원이라는 언어 | 차원 동질성·자연단위·한계·페르미 골격 | 5 | 5 | 1,196 | 차원 동질성 → 형태 강제 |
> | Ch2 버킹엄 파이 정리 | 무차원 군·π 정리·상사성·무차원 수 동물원 | 5 | 5 | 1,204 | 버킹엄 π → 변수 붕괴 |
> | Ch3 스케일링 법칙 | 멱법칙·기하·알로메트리·대사·임계지수 | 5 | 5 | 1,141 | 스케일 불변 → 멱법칙 |
> | Ch4 자기유사성·프랙탈 | 자기유사·프랙탈 차원·척도 없는 현상·RG 다리 | 4 | 4 | 1,016 | 스케일 불변 → 멱법칙 |
> | Ch5 추정의 기술 (Fermi) | 자릿수·스케일 논증·실패 모드·적정 사용역 | 4 | 4 | 894 | 차원+스케일 → 자릿수 |
> | Ch6 자연의 스케일 지도 | 길이·에너지·시간/질량·차원 상수 | 4 | 4 | 1,247 | 상수 → 레이어 경계 |
> | Ch7 종합 케이스 | 진자/LC·항력·별·양자·블랙홀·통합 | 6 | 6 | 1,457 | 차원 → 스케일 → 추정 |
> | **합계** | | **33** | **33** | **8,155** | |
>
> 각 문서는 **NumPy · SymPy · Pint 검증 블록** 을 최소 1개 포함합니다 (차원 동질성 자동 검사 · 버킹엄 π 영공간 추출 · 로그-로그 스케일링 지수 측정 · 극한 붕괴 관찰 · 자연단위 복원 · 페르미 불확실성 전파). 모든 차원/스케일 논증은 기계가 한 번 더 검산합니다.

---

## 📐 문서 구조 — Principle → Boundary → Emergence

각 문서는 Physis 표준 **10-섹션** 으로 작성되며, 마지막은 세 단으로 닫습니다. 핵심은 **유도 없는 경이는 소음** 이라는 것 — 모든 공식은 차원/스케일에서 *형태를* 끌어낸 뒤 제시합니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 이 문서가 유도/대답하려는 단 하나의 질문 |
| 2 | 🌍 **어디서 나타나나** | 이 원리가 작동하는 자연·기술의 장면 |
| 3 | 🔍 **직관의 함정** | 흔한 오해, 그 오해가 *왜 비싼가* |
| 4 | ⚙️ **제1원리 유도** | 차원 동질성·스케일 불변성에서 형태를 끌어낸다 (**암기 금지**) |
| 5 | 🧪 **실험·관측 증거** | 측정·데이터로 확인, 효과의 크기와 자릿수 |
| 6 | 🔬 **경계** | 어떤 스케일·조건에서 이 차원/스케일 논증이 깨지나 (무차원 상수가 클 때 등) |
| 7 | 🧬 **횡단 원리** | 대칭성·최소작용·엔트로피·정보·창발 중 무엇이 여기서 반복되나 |
| 8 | 🪜 **창발** | 위 레이어에서 이 도구가 무엇을 복원/예언하나 |
| 9 | 📐 **예측·반증** | 이 논증이 내놓는 검증 가능한 예측, 반증 조건 (예: 로그-로그 기울기) |
| 10 | 🤔 **다음 질문** | 미해결 지점, 다음 문서로의 연결 |

각 문서는 다음 세 단으로 끝맺습니다:

```markdown
🧩 Principle — (차원/스케일 메커니즘 한 문단)
🔬 Boundary  — (이 논증이 깨지는 스케일·조건)
🪜 Emergence — (위 레이어에서 새로 나타나는 것 + 그것을 검증할 실험)
```

> **⚙️ 제1원리 유도** 는 *차원 행렬과 π 정리* 또는 *스케일 불변 가정* 에서 형태를 끌어내는 과정을 명시하고, **🔬 경계** 는 "차원분석이 못 잡는 무차원 상수가 $O(1)$ 이 아닐 때" 같은 구체적 실패 조건을, **📐 예측·반증** 은 스케일링 지수의 측정 가능한 예측(로그-로그 기울기)을 담습니다.

---

## 🎨 스타일 가이드

1. **유도 없는 경이는 소음이다** — 모든 공식은 차원/스케일에서 *형태를* 끌어낸 뒤 제시합니다. "이 식은 이렇다" 로 시작하지 않습니다.
2. **무차원 상수는 정직하게 비운다** — 차원분석이 $\tfrac12$ 나 $2\pi$ 를 못 잡는다는 사실을 숨기지 않고, 어디까지가 공짜이고 어디부터 계산이 필요한지 명시합니다.
3. **극한에서 부순다** — 모든 스케일 논증에 "이 멱법칙이 깨지는 스케일"(양자 효과가 끼어드는 길이, 점성이 무시 못 할 $Re$)을 반드시 표시합니다.
4. **로그-로그로 보는 습관** — 멱법칙은 로그-로그 그림으로, **기울기 = 지수** 임을 시각화합니다.
5. **추정은 통제된 절차로** — 페르미 추정은 "감" 이 아니라 자릿수·기하평균·불확실성 전파의 명시적 단계로 적습니다.
6. **다이어그램** — 차원 행렬·스케일 지도·멱법칙 분포는 그림으로 보입니다.

---

## 🔬 검증 프로토콜

> 차원 동질성 자동 점검 · 버킹엄 π 자동 추출 · 스케일링 지수 수치 측정 · 극한 붕괴 관찰. 모든 차원 논증은 기계가 한 번 더 검산합니다.

```bash
# requirements.txt
numpy==1.26.0
sympy==1.12
matplotlib==3.8.0
pint==0.23          # 차원 동질성 자동 검사 (권장)
scipy==1.11.0
jupyter==1.0.0
```

```python
# ─────────────────────────────────────────────────────────────
# ① 차원 동질성 자동 검사 — pint 로 양변 차원 비교
#    차원이 안 맞는 식은 물리적으로 틀렸음을 기계가 잡아낸다
import pint
u = pint.UnitRegistry()
L = 1.0 * u.meter; g = 9.81 * u.meter / u.second**2
T = (L / g)**0.5                      # 진자: √(L/g)
assert T.dimensionality == u.second.dimensionality   # [T] 확인 ✓

# ② 버킹엄 π 자동 추출 — 차원 행렬의 영공간 (sympy)
#    손으로 뽑은 π 와 일치 확인 (항력 문제 → Reynolds 수)
import sympy as sp
#  행: [L, M, T]   열: [rho, v, d, mu]
D = sp.Matrix([[-3, 1, 1, -1],     # L
               [ 1, 0, 0,  1],     # M
               [ 0,-1, 0, -1]])    # T
print(D.nullspace())   # → ρ v d / μ  = Reynolds 수 (무차원 군)

# ③ 스케일링 지수 측정 — 로그-로그 회귀, 기울기 = 지수 a
#    예: 클라이버 법칙(질량 vs 대사율) B ∝ M^0.75
import numpy as np
M = np.logspace(0, 4, 50)
B = 3.0 * M**0.75 * np.exp(0.05*np.random.randn(50))   # 클라이버 모사
a = np.polyfit(np.log(M), np.log(B), 1)[0]
print("측정된 스케일링 지수 a ≈", round(a, 3))            # → 0.75 부근

# ④ 극한 붕괴 관찰 — Re 를 키우며 F∝v (저Re) → F∝v² (고Re) 전이
#    "하나의 스케일 법칙이 깨지고 다른 영역으로 넘어가는 곳" 시각화

# ⑤ 자연단위 변환 검증 — SI ↔ (ℏ=c=1)
#    보어 반지름·콤프턴 파장을 차원 조합으로 재구성 → CODATA 와 자릿수 대조
#    a0 ~ ℏ²/(m_e e²)  →  ≈ 5.29e-11 m 와 자릿수 일치 확인

# ⑥ 페르미 추정 불확실성 전파 — 각 입력 [하한, 상한] → 기하평균·곱셈 전파
#    추정의 자릿수 신뢰구간을 정량화
```

---

## 💡 핵심 분석 대상

```
차원 동질성 = 모든 방정식의 숨은 제약:
  [좌변] = [우변]   (반드시 같은 차원)
        ↓
  미지 공식 f(a,b,c,...) 의 *형태* 가 강제된다
  → 진자: T = f(L, g, m)?
     [T]=T, [L]=L, [g]=L T⁻², [m]=M
     m 이 들어가면 차원을 못 맞춤 → T ∝ √(L/g)  (질량 무관!)
     ※ 공짜로 얻은 것: 형태.  못 얻은 것: 2π.

버킹엄 π 정리:
  변수 n개  −  독립 차원 k개  =  무차원 수 (n−k)개
  ─────────────────────────────────────────────
  항력: {ρ, v, d, μ, F} → n=5, k=3(L,M,T) → π 2개
    π₁ = F/(ρ v² d²)   (항력계수 C_D)
    π₂ = ρ v d/μ       (레이놀즈 수 Re)
  ⇒ C_D = g(Re)   ← 5변수 문제가 "한 곡선" 으로 붕괴 (상사성)

스케일링 = 멱법칙:
   log y
     │          기울기 = 지수 a
     │        ╱
     │      ╱          y ∝ x^a  ⇔  스케일 불변
     │    ╱             (x→λx 하면 y→λ^a y, 형태 동일)
     └────────────────── log x

  기하 스케일링:  강도 ∝ L²,  무게 ∝ L³
    응력 = 무게/단면적 ∝ L³/L² = L  → 충분히 크면 부러진다
    (갈릴레이: 거인은 자기 뼈에 으스러진다)

자연의 스케일 지도 (차원 상수가 경계를 긋는다):
  ℓ_Planck ──ℏ,G,c── 양자중력(L5) ··· 원자(L3) ··· 생물 ··· 별·은하(L4) ── 우주
  보어 반지름   a₀ ~ ℏ²/(m e²)         ← 차원으로 복원 (L3)
  슈바르츠실트  r_s ~ G M/c²            ← 차원으로 복원 (L4)
  호킹 온도    T_H ~ ℏ c³/(G M k_B)    ← c,ℏ,G,k_B 네 상수의 조합 (L4/L5)
  ⇒ "어느 상수가 등장하는가" 가 곧 "어느 레이어인가"
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "차원 감각을 빠르게 익히고 싶다" — 입문 투어 (3~4일)</b></summary>

<br/>

```
Day 1  Ch1-01  물리량과 차원 (차원 동질성)
       Ch1-05  차원으로 공식 복원하기 (진자 — 절반은 공짜)
Day 2  Ch2-02  버킹엄 π 정리
       Ch2-03  π 정리 실전 (항력 → C_D = g(Re))
Day 3  Ch3-01  멱법칙과 스케일 불변성
       Ch3-03  알로메트리 (갈릴레이의 거인)
Day 4  Ch5-01  자릿수 사고 (페르미)
       Ch7-01  진자·용수철·LC 회로 (유비의 깊이)
```

</details>

<details>
<summary><b>🟡 "버킹엄 π 와 스케일링을 정복한다" — 이론 집중 (2주)</b></summary>

<br/>

```
1주차 — 차원 · 버킹엄 π
  Day 1   Ch1-01~03   차원 동질성 + 자연단위 + 한계
  Day 2   Ch1-04~05   페르미 골격 + 공식 복원
  Day 3   Ch2-01~02   무차원 군 + π 정리 (영공간)
  Day 4   Ch2-03~05   실전 + 상사성 + 무차원 수 동물원
  Day 5   Ch3-01~02   멱법칙·스케일 불변 + 기하 스케일링

2주차 — 스케일링 · 프랙탈 · 추정
  Day 1   Ch3-03~05   알로메트리 + 대사 + 임계지수 예고
  Day 2   Ch4-01~02   자기유사성 + 프랙탈 차원
  Day 3   Ch4-03~04   척도 없는 현상 + RG 다리
  Day 4   Ch5-01~04   페르미 심화 전체
  Day 5   Ch6-01~04   스케일 지도 전체
```

</details>

<details>
<summary><b>🔴 "차원 → 스케일 → 추정 풀세트를 완전 정복" — 전체 정복 (5~6주)</b></summary>

<br/>

```
1주차   Chapter 1 — 차원이라는 언어
         → 차원 동질성으로 진자·우물 입자 에너지 형태 손 유도
         → 무차원 상수의 한계 정직하게 비우기
2주차   Chapter 2 — 버킹엄 파이 정리
         → 차원 행렬의 영공간으로 Re·C_D 손 추출 (sympy 검산)
         → 동역학적 상사와 상사 깨짐의 위험 분석
3주차   Chapter 3 — 스케일링 법칙
         → 스케일 불변 → 멱함수 유일성 손 증명
         → 갈릴레이 거인 붕괴 + 클라이버 3/4 논쟁 재구성
4주차   Chapter 4 — 자기유사성·프랙탈
         → 박스 카운팅으로 해안선 프랙탈 차원 측정
         → "스케일을 바꿔 본다" = RG 의 씨앗 (→ L2, L6)
5주차   Chapter 5~6 — 추정 + 스케일 지도
         → 별 중심 온도·소리 속도 차원+스케일 추정
         → 네 상수가 레이어를 가르는 지도 작성
6주차   Chapter 7 — 종합 케이스
         → 보어 반지름·슈바르츠실트·호킹 온도 차원 복원 (CODATA 대조)
         → 미지 문제에 차원 → 스케일 → 추정 풀세트 적용
```

</details>

---

## 📖 Reference

### 🏛️ 차원분석·스케일링의 고전
- **Dimensional Analysis** (Bridgman, 1922) — π 정리의 고전, 차원분석의 토대
- **Scaling, Self-similarity, and Intermediate Asymptotics** (Barenblatt, 1996) — 스케일링·자기유사성의 표준
- **On Being the Right Size** (J.B.S. Haldane, 1926) — 크기의 물리, 짧은 고전

### 🐘 스케일링·알로메트리
- **Scaling: Why is Animal Size So Important?** (Schmidt-Nielsen, 1984) — 알로메트리의 정전
- **A General Model for the Origin of Allometric Scaling Laws in Biology** (West, Brown, Enquist, 1997) — 프랙탈 네트워크 가설(3/4 지수)
- **Scale** (Geoffrey West, 2017) — 대사 스케일링·도시·기업의 멱법칙 (대중서, 비판적으로)

### 🧮 추정·차원 사고
- **Street-Fighting Mathematics** (Sanjoy Mahajan, 2010) — 추정·차원 사고의 교본
- **Guesstimation** (Weinstein & Adam, 2008) — 페르미 추정 문제집

### 🔬 프랙탈·임계현상으로의 다리
- **The Fractal Geometry of Nature** (Mandelbrot, 1982) — 프랙탈 차원·자기유사성
- **Lectures on Phase Transitions and the Renormalization Group** (Goldenfeld, 1992) — 스케일링 → RG (→ L2)

---

<div align="center">

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with ⚛️ by [IQ AI Lab · Physis](https://github.com/iq-ai-lab)

<br/>

*"진자 공식 $2\pi\sqrt{L/g}$ 를 외우는 것과 — 차원 동질성이 질량 $m$ 을 거부해 형태를 강제함을 한 줄로 유도 · 버킹엄 π 가 차원 행렬의 영공간으로 $\{\rho,v,d,\mu,F\}$ 를 $C_D=g(Re)$ 한 곡선으로 붕괴시킴을 sympy 로 검산 · 스케일 불변이 멱함수를 유일하게 낳고 갈릴레이의 거인이 자기 뼈에 으스러짐을 지수 $L^2$ vs $L^3$ 로 환원 · 박스 카운팅이 해안선의 비정수 차원을 측정함을 관찰 · 보어 반지름·슈바르츠실트 반지름·호킹 온도를 $\hbar,m,e,c,G,k_B$ 의 조합으로 복원하며 '어느 상수가 곧 어느 레이어인가' 를 읽어내는 것 — 이 모든 '왜' 를 풀기 전에 직접 유도할 수 있는 것은 다르다."*

**`Derive, don't accept.`** · *From the fewest principles, the widest world.*

</div>
