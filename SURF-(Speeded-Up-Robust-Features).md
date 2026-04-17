# SURF (Speeded Up Robust Features)

## 1. 한 줄 요약

SURF는 **적분 이미지(integral image)와 박스 필터(box filter)를 이용해 Hessian 기반 interest point를 빠르게 검출하고, Haar wavelet 응답의 분포를 64차원 또는 128차원 descriptor로 요약하는 지역 특징점 기법**이다.  
핵심 목표는 SIFT급의 강인성을 최대한 유지하면서도, **검출·기술·매칭 전 과정을 더 빠르게 만드는 것**이다.

---

## 2. Why: 왜 SURF가 필요했는가

### 2.1 문제 배경

SURF 논문이 겨냥한 문제는 명확하다.

- 지역 특징점 검출과 기술은 이미 잘 되는 방법들이 있었다.
- 하지만 실제 응용, 특히 온라인 응용에서는 **속도**가 병목이었다.
- 검출기, descriptor, matching 전부가 빨라야 전체 시스템이 돌아간다.

논문은 서두에서 correspondence pipeline을 다음 세 단계로 정리한다.

1. interest point detection
2. descriptor extraction
3. descriptor matching

여기서 descriptor 차원은 matching 시간에 직접적인 영향을 주므로, **차원을 낮추면서도 판별력을 유지하는 것**이 중요하다고 본다.

### 2.2 기존 방법의 한계

논문이 출발점으로 삼은 기존 강력한 기준선은 다음과 같다.

- Harris / Hessian 계열 detector
- LoG / DoG 계열 scale-space detector
- SIFT, PCA-SIFT, GLOH 같은 local descriptor

이들의 문제는 대체로 다음으로 요약된다.

1. **검출과 기술은 강하지만 계산량이 크다.**
2. **SIFT는 강력하지만 128차원 descriptor라 matching 비용이 크다.**
3. **scale-space 구현에서 Gaussian pyramid는 계산량이 적지 않다.**

결국 SURF의 motivation은 한 문장으로 정리할 수 있다.

> **속도 이득이 실전 응용의 핵심 병목이므로, Gaussian과 고차원 descriptor를 더 단순한 근사로 바꾸되 성능 손실은 작게 유지하는 방법이 필요했다.**

---

## 3. How: 전체 파이프라인

SURF의 전체 흐름은 다음과 같다.

```text
Input Image
→ Integral Image Construction
→ Fast-Hessian Detector
→ Scale-space search with box filters
→ Orientation Assignment (optional)
→ Descriptor extraction from 4×4 subregions
→ Laplacian sign indexing
→ Descriptor matching
```

이 파이프라인을 이해하면 SURF는 거의 끝난다.  
핵심은 **Gaussian convolution을 직접 하지 않고, integral image + box filter로 대체한다**는 점이다.

> 사진: SURF 전체 파이프라인  
> Input → Integral Image → Fast-Hessian → Orientation Assignment → Descriptor → Laplacian Sign Indexing → Matching 흐름이 한눈에 보이는 플로우차트

---

## 4. Integral Image: 왜 SURF가 빠른가

적분 이미지 \(I_\Sigma(x, y)\)는 좌상단 원점부터 현재 위치까지의 누적합이다.

```text
IΣ(x, y) = Σi≤x Σj≤y I(i, j)
```

이 표현을 쓰면, 임의의 직사각형 영역 합을 **네 번의 참조와 덧셈/뺄셈만으로** 계산할 수 있다.

즉,

- 필터 크기가 커져도
- 이미지 피라미드를 반복해서 만들지 않아도
- 큰 box filter 응답을 매우 빠르게 계산할 수 있다.

논문은 upright rectangular area 합을 **크기와 무관하게 빠르게 계산할 수 있다**는 점을 SURF 전체 속도의 기반으로 둔다.

> 사진: Integral Image와 O(1) 직사각형 합 계산  
> 원본 이미지 → 적분 이미지 → 네 점 참조로 직사각형 합 계산 과정을 보여주는 그림

---

## 5. 왜 Gaussian 대신 Box Filter를 쓰는가

이 질문은 SURF를 이해하는 핵심이다.

### 5.1 논문의 논리

논문은 Gaussian이 scale-space에서 이론적으로는 좋다고 인정한다.  
하지만 실제 구현에서는 다음 문제가 있다고 말한다.

- Gaussian은 결국 **이산화(discretization)** 되어야 한다.
- 필터는 **cropping** 되어야 한다.
- sub-sampling이 들어가면 aliasing도 생긴다.
- 2D에서는 "새 구조가 생기지 않는다"는 scale-space의 이상적 성질이 엄밀하게 유지되지 않는다.

즉 논문의 입장은 이거다.

> **Gaussian은 구현 단계에 오면 이미 이상적이지 않다.**

### 5.2 SURF의 선택

그래서 SURF는 Gaussian 2차 미분을 직접 쓰지 않고, 이를 근사하는 **box filters**를 쓴다.

이 선택의 장점:

- integral image와 결합 가능
- 필터 크기와 무관하게 매우 빠름
- 성능은 discretised and cropped Gaussian과 비교해도 비슷함

논문은 실제로 다음처럼 쓴다.

> these approximate second order Gaussian derivatives, and can be evaluated very fast using integral images, independently of size.

즉,

- Gaussian 근사 오차는 감수하지만
- 속도 이득은 매우 크고
- 결과 성능도 충분히 유지된다

는 것이 SURF의 판단이다.

### 5.3 0.9 계수 보정

박스 필터로 Hessian을 근사할 때는 항들의 상대 크기가 달라지므로 보정이 필요하다.  
논문은 Frobenius norm 비율을 이용해 약 `0.912 ≈ 0.9`를 얻고, 최종적으로 다음 식을 사용한다.

```text
det(Happrox) = Dxx Dyy - (0.9 Dxy)^2
```

이 0.9는 단순한 경험값이 아니라, **Gaussian 2차 미분과 box approximation의 상대 스케일을 맞추는 보정 계수**다.

> 사진: Gaussian second derivatives vs box filter approximation  
> Lxx, Lyy, Lxy의 Gaussian 모양과 SURF의 Dxx, Dyy, Dxy 박스 필터 근사를 나란히 보여주는 그림

---

## 6. Fast-Hessian Detector

### 6.1 왜 Hessian 기반인가

논문은 기존 비교 연구를 근거로 다음을 요약한다.

1. Hessian-based detector가 Harris-based detector보다 더 stable하고 repeatable하다.
2. determinant of Hessian이 trace(Laplacian)보다 elongated structure에 덜 반응한다.

즉 SURF는 detector 기준으로 Hessian을 택한 뒤, 이를 빠르게 만든다.

### 6.2 Hessian 행렬

점 \(x = (x, y)\), scale \(\sigma\)에서 Hessian은 다음과 같다.

```text
H(x, σ) =
[ Lxx(x,σ)   Lxy(x,σ) ]
[ Lxy(x,σ)   Lyy(x,σ) ]
```

SURF는 Gaussian 2차 미분 대신 box filter 근사 \(Dxx, Dyy, Dxy\)를 사용한다.

### 6.3 왜 determinant가 좋은 기준인가

determinant는 다음과 같다.

```text
det(Happrox) = Dxx Dyy - (0.9 Dxy)^2
```

이 값이 좋은 이유:

- blob와 corner에 안정적으로 반응
- elongated, ill-localised structure에는 trace보다 덜 반응
- location과 scale 선택을 같은 기준으로 처리 가능

즉 SURF는 Hessian-Laplace처럼 `location은 Hessian`, `scale은 Laplacian`으로 나누지 않고,  
**determinant of Hessian 하나로 위치와 스케일을 함께 선택**한다.

이게 SURF detector의 단순성과 속도에 직접 기여한다.

> 사진: Trace vs Determinant 비교  
> 길쭉한 구조에서는 trace가 과반응하고, determinant는 blob/코너에 더 안정적으로 반응하는 비교 그림

---

## 7. Scale Space: 왜 이미지를 줄이지 않고 필터를 키우는가

일반적인 scale-space는 보통 이미지 피라미드를 만든다.

- Gaussian smoothing
- downsampling
- 다음 octave

SURF는 반대로 간다.

- 원본 이미지 위에서
- box filter 크기만 키운다

적분 이미지를 쓰기 때문에 큰 필터도 빠르게 계산할 수 있기 때문이다.

논문은 예시로 다음 필터 크기를 든다.

- `9×9`
- `15×15`
- `21×21`
- `27×27`

필터가 커질수록 더 큰 scale을 본다.

즉 SURF scale-space의 핵심은:

> **이미지 해상도를 줄이는 대신, 필터 크기를 키워 scale을 표현한다.**

이 방식은 integral image와 매우 잘 맞는다.

> 사진: SURF scale-space  
> 이미지 pyramid 대신 box filter가 9×9 → 15×15 → 21×21 → 27×27로 커지는 구조를 보여주는 그림

---

## 8. Orientation Assignment

회전 불변성을 위해 SURF는 각 interest point에 재현 가능한 방향을 부여한다.

### 8.1 어떻게 계산하는가

- interest point 주변 반경 `6s` 원형 영역에서
- Haar wavelet response \(dx, dy\)를 계산한다
- wavelet side length는 `4s`
- Gaussian \(\sigma = 2.5s\)로 가중한다

그 다음 response를 벡터 공간에 놓고,  
`π/3` 크기의 sliding orientation window 안에 들어오는 응답들을 합한다.

가장 긴 summed vector의 방향이 최종 orientation이다.

### 8.2 왜 이렇게 하는가

목표는 모든 wavelet 응답을 정밀하게 쓰는 것이 아니라,  
**주변 gradient 흐름 중 가장 지배적인 방향을 안정적으로 뽑는 것**이다.

논문은 window가 너무 작으면 single dominant response에 흔들리고,  
너무 크면 최대 방향이 덜 분명해진다고 설명한다.

### 8.3 U-SURF는 무엇이 다른가

U-SURF는 이 단계를 아예 생략한다.

- 회전 불변성은 포기
- 대신 속도와 판별력은 더 좋아질 수 있음

이 선택은 카메라가 크게 roll하지 않는 응용에서 매우 실용적이다.

> 사진: Orientation assignment  
> 반경 6s 원형 영역, Haar wavelet response 벡터, 60도 sliding window, 최장 summed vector 방향을 보여주는 그림

---

## 9. Descriptor: 왜 64차원인가

### 9.1 구성

orientation이 정해지면, interest point 중심의 정사각형 window를 잡는다.

- window size: `20s`
- 이를 `4×4` subregion으로 나눈다

각 subregion에서 `5×5` sample point의 Haar wavelet 응답을 모은다.

### 9.2 각 subregion의 4개 값

각 subregion에 대해 다음 네 값을 저장한다.

```text
v = ( Σdx, Σdy, Σ|dx|, Σ|dy| )
```

의미는 다음과 같다.

- `Σdx`, `Σdy`: 기울기 방향성과 순방향/역방향 누적 경향
- `Σ|dx|`, `Σ|dy|`: 절대적인 변화량 크기

즉 SURF는 단순 gradient magnitude만 쓰는 것이 아니라,  
**부호가 있는 합과 절대값 합을 같이 저장해 polarity 정보를 보존**한다.

### 9.3 왜 64차원인가

- subregion 개수: `4×4 = 16`
- 각 subregion feature: `4차원`

따라서,

```text
16 × 4 = 64 dimensions
```

이 64차원이 좋은 이유:

- SIFT 128차원보다 matching이 빠르다
- 차원이 낮아져 노이즈와 위치 오차에 더 robust할 수 있다
- 그래도 subregion 분할 덕분에 공간 정보는 유지한다

논문도 finer subdivision은 덜 robust하고 matching time을 늘린다고 보고한다.

### 9.4 조명 변화에 대한 강인성

논문은 다음처럼 설명한다.

- wavelet response는 illumination bias(offset)에 invariant
- contrast(scale factor)는 descriptor를 unit vector로 정규화해 처리

즉 SURF descriptor는 photometric 변화까지 고려해 설계되어 있다.

> 사진: SURF descriptor 구성  
> 20s window → 4×4 subregion → 각 subregion에서 `(Σdx, Σdy, Σ|dx|, Σ|dy|)`를 계산해 64D vector가 되는 흐름 그림

---

## 10. U-SURF와 SURF-128은 언제 쓰는가

### 10.1 U-SURF

U-SURF는 orientation assignment를 생략한 버전이다.

장점:

- 가장 빠르다
- 회전 정렬 비용이 없다
- 경우에 따라 판별력도 좋아질 수 있다

적합한 경우:

- mobile robot navigation
- visual guiding
- 카메라가 주로 수직축 기준으로 움직이는 상황
- 완전한 회전 불변성이 과한 경우

즉 U-SURF는 **회전 불변성이 꼭 필요하지 않은 실시간 응용**에 맞다.

### 10.2 SURF-128

SURF-128은 기본 SURF를 더 구분 가능하게 만든 확장판이다.

논문 설명:

- `Σdx`와 `Σ|dx|`를 `dy < 0`, `dy ≥ 0`에 따라 분리
- `Σdy`와 `Σ|dy|`를 `dx < 0`, `dx ≥ 0`에 따라 분리

이로써 feature 수가 두 배가 된다.

```text
64 → 128 dimensions
```

장점:

- 더 distinctive
- 논문 실험에서도 SURF-128이 가장 좋은 경우가 많음

단점:

- matching이 느려짐

즉 SURF-128은 **정확도가 더 중요하고 matching 시간 비용을 감수할 수 있을 때** 적합하다.

> 사진: SURF / U-SURF / SURF-128 비교  
> 회전 정렬 유무, 차원 수, 속도, 판별력 trade-off를 표 형태로 비교하는 그림

---

## 11. 라플라시안 부호는 왜 매칭에 쓰는가

SURF는 detector 단계에서 이미 Hessian 관련 값을 계산하고 있다.  
그래서 trace of Hessian, 즉 Laplacian sign을 거의 공짜로 얻을 수 있다.

이 부호는 다음을 구분한다.

- 밝은 배경 위 어두운 blob
- 어두운 배경 위 밝은 blob

논문은 이 값을 descriptor matching 시 indexing 정보로 쓴다.

즉,

- 같은 contrast type끼리만 비교
- 후보를 절반 수준으로 줄일 수 있음
- 속도 향상
- slight performance gain

중요한 점은 이 정보가 **추가 계산 비용 없이** detector 단계에서 이미 얻어진다는 것이다.

> 사진: Sign of Laplacian matching  
> bright-on-dark blob vs dark-on-bright blob를 구분하고, 같은 부호끼리만 매칭하는 indexing 과정을 보여주는 그림

---

## 12. Trade-off: 무엇을 얻고 무엇을 포기했는가

SURF가 얻은 것:

- 빠른 detector
- 빠른 descriptor
- 빠른 matching
- 좋은 repeatability와 distinctiveness

SURF가 포기하거나 완화한 것:

- Gaussian의 이상적인 형태를 box filter로 근사
- full affine invariance는 포기
- U-SURF는 rotation invariance도 포기
- 64D는 빠르지만 128D보다 덜 distinctive할 수 있음

즉 SURF는 **이론적 이상성보다 실전 속도와 충분한 정확성의 균형을 택한 방법**이다.

---

## 13. 발표/면접에서 바로 답해야 하는 질문

### 13.1 왜 Gaussian 대신 box filter를 쓰는가

> Gaussian은 실제 구현에서 이미 discretization과 cropping이 들어가므로 이상적이지 않다. SURF는 integral image와 결합 가능한 box filter를 써서, 필터 크기와 무관하게 매우 빠르게 2차 미분 근사를 계산한다. 논문은 성능이 discretised and cropped Gaussian과 비슷하다고 보고한다. 즉 약간의 근사 오차보다 속도 이득이 훨씬 중요하다.

### 13.2 왜 determinant of Hessian이 좋은가

> Hessian determinant는 blob와 corner에 안정적으로 반응하고, trace(Laplacian)보다 elongated structure에 덜 반응한다. SURF는 location과 scale 선택을 이 determinant 하나로 통합해 detector를 단순화하고 가속한다.

### 13.3 왜 descriptor가 64차원인가

> 4×4 subregion 각각에서 `(Σdx, Σdy, Σ|dx|, Σ|dy|)` 네 값을 저장하므로 총 64차원이 된다. 이 구성은 방향성, 변화량, polarity 정보를 동시에 보존하면서도 SIFT보다 훨씬 빠르게 매칭할 수 있게 해 준다.

### 13.4 U-SURF와 SURF-128은 언제 쓰는가

> U-SURF는 회전 불변성이 과한 응용에서 속도를 극대화할 때 유리하고, SURF-128은 차원이 늘어 매칭은 느리지만 판별력이 높아 정확도가 중요한 경우에 더 적합하다.

### 13.5 왜 Laplacian sign을 매칭에 쓰는가

> detector에서 이미 계산된 값을 공짜로 재사용할 수 있기 때문이다. bright-on-dark와 dark-on-bright blob를 구분해서 후보를 줄이면 매칭 속도가 올라가고 오매칭도 줄어든다.

---

## 14. 한 장 요약

### 14.1 핵심 문장

> **SURF는 Hessian determinant 기반 detector와 Haar-wavelet distribution descriptor를 integral image 위에서 매우 빠르게 계산해, SIFT급 강인성을 더 낮은 비용으로 달성하려는 방법이다.**

### 14.2 기억해야 할 숫자

- 초기 박스 필터: `9×9`
- 초기 scale: `s = 1.2`
- Hessian determinant 보정: `0.9`
- orientation region radius: `6s`
- orientation wavelet size: `4s`
- orientation Gaussian weight: `σ = 2.5s`
- descriptor window size: `20s`
- descriptor subdivision: `4×4`
- 기본 descriptor 차원: `64`
- 확장 descriptor 차원: `128`

### 14.3 기억해야 할 논문 메시지

- Hessian determinant는 빠르고 안정적인 detector 기준이다.
- Gaussian을 box filter로 근사해도 충분히 강력하다.
- integral image가 속도 향상의 핵심이다.
- 64D descriptor는 속도와 강인성의 균형점이다.
- Laplacian sign indexing은 거의 공짜로 속도를 더 높여준다.

---

## 15. 참고

- Herbert Bay, Tinne Tuytelaars, Luc Van Gool, **SURF: Speeded Up Robust Features**, ECCV 2006
- 본 문서는 SURF 원 논문과 개인 정리 메모를 바탕으로 재구성함
