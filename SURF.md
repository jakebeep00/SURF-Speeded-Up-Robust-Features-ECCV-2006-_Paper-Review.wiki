# SURF (Speeded Up Robust Features)

## 1. 한 줄 요약

SURF는 **integral image와 box filter approximation**을 이용해 Hessian 기반 interest point를 빠르게 검출하고,  
주변 Haar wavelet response를 요약한 **64차원 또는 128차원 descriptor**로 특징을 표현하는 방법이다.

핵심 목표는 단순하다.

- SIFT 계열의 강인함을 최대한 유지하고
- 검출, 기술, 매칭 전체 파이프라인을 더 빠르게 만드는 것

---

## 2. Why: 왜 SURF가 필요한가

SURF가 나온 시점에는 강인한 local feature 방법이 이미 존재했지만, 실제 응용에서는 속도가 큰 병목이었다.

주요 문제는 다음과 같았다.

- Gaussian 기반 scale-space 계산 비용이 큼
- descriptor 차원이 커서 매칭 비용이 큼
- 전체 파이프라인을 실시간에 가깝게 돌리기 어려움

SURF는 여기서 방향을 바꿨다.

> Gaussian을 이론적으로 가장 정확하게 계산하는 것보다,  
> **integral image 위에서 매우 빠르게 계산 가능한 box filter approximation**을 쓰는 편이 실용적이다.

즉 SURF의 motivation은 다음으로 정리할 수 있다.

> **조금의 근사 오차를 허용하더라도, detector부터 matcher까지 시스템 전체를 훨씬 빠르게 만들자.**

---

## 3. 전체 파이프라인

SURF의 전체 흐름은 다음과 같다.

1. 입력 이미지
2. Integral image 생성
3. Fast-Hessian detector
4. Box filter 기반 scale-space 탐색
5. Orientation assignment
6. 4x4 subregion descriptor 생성
7. Laplacian sign indexing
8. Feature matching

![SURF pipeline](https://github.com/user-attachments/assets/738407a0-309d-485b-9f17-a474796dddbd)

이 그림에서 중요한 메시지는 두 가지다.

- 속도의 출발점은 `integral image + box filter`
- 매칭 가속의 마지막 장치는 `Laplacian sign indexing`

즉 SURF는 단일 descriptor가 아니라,  
**검출부터 매칭까지 속도를 고려해 설계된 전체 local feature pipeline**이다.

---

## 4. Integral Image: 왜 큰 필터도 빠르게 계산되는가

Integral image는 어떤 좌표 $(x, y)$까지의 누적합을 저장하는 표현이다.

```math
I_\Sigma(x, y) = \sum_{i \le x} \sum_{j \le y} I(i, j)
```

이 표현을 사용하면 임의의 직사각형 영역의 합을 **네 점 참조만으로** 계산할 수 있다.

![Integral image](https://github.com/user-attachments/assets/3838a8a9-f0f5-4630-97a7-16d510b95c7d)

이 구조 덕분에 다음이 가능하다.

- 필터 크기가 커져도
- 연산량이 필터 면적에 비례하지 않고
- 직사각형 합 계산은 `O(1)`로 유지된다

즉 SURF가 여러 스케일에서 큰 box filter를 사용해도 빠른 이유는,  
box filter 자체보다 **integral image와의 결합 방식**에 있다.

---

## 5. 왜 Gaussian 대신 Box Filter를 쓰는가

이 질문이 SURF의 핵심이다.

이론적으로 Gaussian derivative는 scale-space 분석에 적합하다.  
하지만 실제 구현에서는 이미 다음과 같은 근사가 들어간다.

- discretization
- cropping
- 반복적인 필터링 비용

SURF는 Gaussian second-order derivative를 직접 계산하지 않고,  
이를 근사하는 box filter를 사용한다.

- `Dxx`
- `Dyy`
- `Dxy`

![Gaussian vs box filter](https://github.com/user-attachments/assets/3216758a-e5c7-4e6f-8d07-eb9cfbee91bf)

이 선택의 이유는 명확하다.

- integral image와 결합 가능
- 필터가 커져도 매우 빠름
- 실용 성능이 충분히 좋음

SURF는 다음과 같은 Hessian determinant 근사를 사용한다.

```math
\det(H_{\text{approx}}) = D_{xx} D_{yy} - (0.9 D_{xy})^2
```

여기서 `0.9`는 Gaussian derivative와 box filter approximation 사이의 응답 크기를 맞추기 위한 보정 계수다.

따라서 "왜 Gaussian 대신 box filter를 쓰는가?"에 대한 정확한 답은 이렇다.

> **Gaussian의 구현 정확도를 조금 포기하더라도, integral image 위에서 훨씬 빠른 연산을 얻는 편이 실제 응용에서 더 유리하기 때문이다.**

---

## 6. Fast-Hessian Detector: 왜 Hessian determinant를 쓰는가

SURF detector는 Hessian 행렬 기반이다.

```math
H(x, \sigma) =
\begin{bmatrix}
L_{xx}(x,\sigma) & L_{xy}(x,\sigma) \\
L_{xy}(x,\sigma) & L_{yy}(x,\sigma)
\end{bmatrix}
```

SURF는 실제 구현에서 이를 Gaussian derivative 대신 box filter approximation으로 계산하고,  
다음 determinant를 detector score로 사용한다.

```math
\det(H_{\text{approx}}) = D_{xx} D_{yy} - (0.9 D_{xy})^2
```

왜 determinant가 좋은 기준인가?

- blob / corner-like 구조에는 안정적으로 반응하고
- elongated ridge-like 구조에는 trace(Laplacian)보다 덜 반응하며
- 위치와 스케일 선택을 하나의 기준으로 통합할 수 있기 때문이다

![Determinant vs trace](https://github.com/user-attachments/assets/376ff702-e683-4415-8273-de1bd2bf8016)

이 그림은 그 직관을 보여준다.

- 길쭉한 ridge 구조에서는 trace가 쉽게 커질 수 있고
- blob / corner-like 구조에서는 determinant가 더 안정적으로 반응한다

즉 SURF는 단순히 빠르기만 한 detector가 아니라,  
**repeatability와 localization을 함께 고려한 detector**를 택한 것이다.

---

## 7. Scale-Space: 왜 이미지를 줄이지 않고 필터를 키우는가

일반적인 scale-space는 이미지 피라미드를 만든다.

- Gaussian smoothing
- downsampling
- octave 진행

SURF는 다른 선택을 한다.

- 이미지는 고정하고
- box filter 크기만 키운다

예시 필터 크기는 다음과 같다.

- `9x9`
- `15x15`
- `21x21`
- `27x27`

![SURF scale-space](https://github.com/user-attachments/assets/cf5e9fe7-26de-41ea-ad76-7bbf879f0de5)

이 그림이 보여주는 핵심은 다음 두 문장이다.

- `SURF scales the filter, not the image`
- `No image pyramid needed for filtering speed`

즉 scale-space를 만들기 위해 이미지를 반복적으로 줄이는 대신,  
integral image 위에서 큰 필터를 빠르게 계산함으로써 속도를 확보한다.

---

## 8. Orientation Assignment

회전 불변성을 얻기 위해 SURF는 각 keypoint에 dominant orientation을 부여한다.

절차는 다음과 같다.

- 반경 `6s`의 원형 영역에서
- Haar wavelet response `dx`, `dy`를 계산하고
- Gaussian weighting을 적용한 뒤
- `60도` 크기의 sliding orientation window를 움직인다

가장 긴 summed vector의 방향이 최종 orientation이 된다.

![Orientation assignment](https://github.com/user-attachments/assets/2da55fbe-8c51-4be2-99ec-2979e3c49532)

이 그림에서 중요한 점은 다음이다.

- 모든 방향을 균등하게 평균내는 것이 아니라
- **지배적인 방향이 가장 잘 모이는 구간**을 찾는다

또한 그림 하단처럼

> **U-SURF skips this step**

U-SURF는 orientation assignment를 생략하여 더 빠르게 동작한다.

---

## 9. Descriptor: 왜 64차원인가

Orientation이 정해진 뒤, SURF는 keypoint 주변의 `20s × 20s` 영역을 가져와 `4x4` subregion으로 나눈다.

각 subregion에서 다음 네 값을 계산한다.

```math
v = \left( \sum dx,\ \sum dy,\ \sum |dx|,\ \sum |dy| \right)
```

이 네 값은 각각 다음 정보를 담는다.

- $\sum dx, \sum dy$: 방향성과 signed response 정보
- $\sum |dx|, \sum |dy|$: 절대 변화량과 contrast 정보

즉 SURF는 단순 gradient magnitude만 저장하지 않고,  
**방향성과 polarity 정보까지 함께 보존**한다.

### 차원 계산

- subregion 개수: `4x4 = 16`
- subregion당 값 개수: `4`

따라서

```math
16 \times 4 = 64
```

즉 기본 SURF descriptor는 `64차원`이다.

![SURF 64D descriptor](https://github.com/user-attachments/assets/aa606a6a-47c3-4ea5-b9a8-dcf764fe0cfb)

이 그림은 descriptor 구성 과정을 잘 보여준다.

- `20s` 크기의 neighbourhood
- `4x4` subregion 분할
- 한 subregion 내부의 Haar response 예시
- 최종 64D vector 연결

이 설계의 장점은 균형이다.

- SIFT 128D보다 작아서 빠르고
- 너무 거칠지도 않아서 실용적인 강인함을 유지한다

SURF는 descriptor를 unit vector로 정규화해 조명 변화에도 더 강하게 만든다.

---

## 10. U-SURF와 SURF-128은 언제 쓰는가

SURF는 하나의 고정 알고리즘이라기보다, 상황에 따라 선택 가능한 family로 보는 것이 맞다.

![U-SURF vs SURF vs SURF-128](https://github.com/user-attachments/assets/8826f837-a2d9-4374-8f82-ef453689fbc8)

### U-SURF

- orientation assignment 생략
- 회전 불변성 없음
- 가장 빠름

적합한 경우:

- 카메라 방향 변화가 제한적인 환경
- 로봇 네비게이션
- AR / 실시간 처리

### SURF

- 기본 균형형
- 64D descriptor
- 회전 불변성 있음
- 속도와 정확도의 균형이 좋음

적합한 경우:

- 일반적인 기본 local feature matching
- 별도 제약이 없는 기본 선택

### SURF-128

- descriptor를 128D로 확장
- matching은 느리지만 구별력은 더 강함

적합한 경우:

- 오프라인 정밀 매칭
- 속도보다 정확도가 중요한 경우

즉 이 비교 그림은 SURF 계열이  
**speed ↔ distinctiveness trade-off를 조절할 수 있는 구조**임을 보여준다.

---

## 11. 왜 Laplacian Sign를 매칭에 쓰는가

SURF는 detector 단계에서 이미 Hessian 관련 응답을 계산한다.  
여기서 얻는 trace of Hessian의 부호, 즉 **Laplacian sign**을 matching indexing에 재사용한다.

이 부호는 다음을 구분한다.

- 밝은 배경 위의 어두운 blob
- 어두운 배경 위의 밝은 blob

![Laplacian sign indexing](https://github.com/user-attachments/assets/f8c5d9c9-8eb8-4f60-a28a-0e34422175a1)

매칭 규칙은 단순하다.

- sign이 같으면 비교
- sign이 다르면 skip

그 결과:

- 매칭 후보 수 감소
- 오매칭 감소
- 추가 계산 비용은 거의 없음

즉 Laplacian sign indexing은 detector의 부산물이 아니라,  
**거의 공짜에 가까운 matching 가속 장치**다.

---

## 12. Trade-off와 Limit

SURF가 얻는 것:

- 빠른 detector
- 빠른 scale-space
- compact descriptor
- 실용적으로 충분한 강인함

SURF가 포기하거나 약화하는 것:

- 이상적인 Gaussian 정확도 일부
- descriptor distinctiveness 일부
- 완전한 affine invariance

핵심 trade-off는 다음과 같다.

- `U-SURF`: 가장 빠르지만 회전 불변성 없음
- `SURF`: 기본 균형형
- `SURF-128`: 더 구별력 있지만 matching은 느림

즉 SURF는

> **이론적 최적성보다 실시간성과 시스템 효율을 우선한 설계**

라고 이해하는 것이 정확하다.

---

## 13. 중요한 질문

### 왜 Gaussian 대신 box filter를 쓰는가?

Gaussian은 실제 구현에서 이미 discretization과 cropping이 들어가므로 완전히 이상적이지 않다.  
SURF는 integral image와 결합 가능한 box filter approximation을 사용해 필터 크기와 거의 무관한 빠른 연산을 얻는다.  
근사 오차보다 속도 이득이 훨씬 크기 때문에 실시간 응용에 적합하다.

### Hessian determinant가 왜 좋은 detector 기준인가?

Blob / corner-like 구조에는 안정적으로 반응하고, elongated ridge 구조에는 trace보다 덜 반응한다.  
또한 위치와 스케일 선택을 하나의 기준으로 통합할 수 있어 detector 설계가 단순해진다.

### 왜 descriptor가 64차원인가?

`4x4 = 16`개의 subregion 각각에서

- `sum dx`
- `sum dy`
- `sum |dx|`
- `sum |dy|`

를 저장하므로 총 `16 × 4 = 64`가 된다.  
이 구조는 방향성과 polarity 정보를 유지하면서도, SIFT보다 빠른 매칭을 가능하게 한다.

### U-SURF와 SURF-128은 언제 쓰는가?

U-SURF는 회전 불변성을 생략하고 속도를 극대화하는 경우에 적합하다.  
SURF-128은 차원이 커져 matching은 느리지만 구별력이 높아서, 정확도가 중요한 오프라인 매칭에 적합하다.

### 왜 Laplacian sign를 매칭에 쓰는가?

Detector 단계에서 이미 계산된 값을 추가 비용 없이 재사용할 수 있기 때문이다.  
밝은 배경의 어두운 blob과 어두운 배경의 밝은 blob을 구분해 후보를 줄이면, 속도가 올라가고 오매칭도 줄어든다.

---

## 14. 한 장 요약

### 핵심 문장

> **SURF는 Hessian determinant 기반 detector와 Haar-wavelet descriptor를 integral image 위에서 빠르게 계산해, SIFT급 강인함을 더 낮은 비용으로 얻으려는 방법이다.**

### 기억해야 할 숫자

- 초기 box filter: `9x9`
- 초기 scale: `s = 1.2`
- Hessian 보정 계수: `0.9`
- orientation region radius: `6s`
- orientation wavelet size: `4s`
- orientation Gaussian weight: `σ = 2.5s`
- descriptor window size: `20s`
- descriptor subdivision: `4x4`
- 기본 descriptor 차원: `64`
- 확장 descriptor 차원: `128`

### 기억해야 할 메시지

- `integral image + box filter`가 속도의 핵심
- `Fast-Hessian`이 detector의 핵심
- `4x4 subregions × 4 values`가 descriptor의 핵심
- `Laplacian sign indexing`이 matching 가속 장치

---

## 15. 참고

- Herbert Bay, Tinne Tuytelaars, Luc Van Gool, **SURF: Speeded Up Robust Features**, ECCV 2006
