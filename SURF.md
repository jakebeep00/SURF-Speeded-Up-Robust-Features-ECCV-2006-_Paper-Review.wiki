# SURF Architectural Deconstruction: Engineering Logic

**Paper:** *SURF: Speeded Up Robust Features* (ECCV 2006) 

> 이 문서는 SURF 논문을 단순 요약하는 것이 아니라, **Feature Map을 이해하기 위한 관점에서 SURF의 detector, descriptor, invariance, trade-off를 구조적으로 해부**하는 것을 목표로 한다.
> 특히 OpenPCDet, PointPillar, CNN feature map을 공부하는 입장에서, 고전 handcrafted feature가 현대 learned representation과 어떻게 연결되는지를 이해하는 데 초점을 둔다. 원문 기반 7개 질문 정리와 공부하며 추가한 해석을 통합해 재구성했다. 

---

## 1. Motivation: Why was SURF developed?

SURF는 **SIFT 수준의 강건성은 최대한 유지하면서, detection–description–matching 전체 파이프라인을 더 빠르게 만들기 위해** 제안된 방법이다. 고전적인 local feature pipeline은 보통 세 단계로 나뉜다. 먼저 interest point를 찾고, 그 주변을 descriptor로 표현한 뒤, 마지막으로 descriptor를 매칭한다. SURF는 이 세 단계 모두가 실용적인 시스템에서는 충분히 빨라야 한다고 본다. 즉, “좋은 feature를 만드는 것”보다 **실제로 계산 가능하고 매칭까지 빠른 feature system을 만드는 것**이 핵심 문제의식이다. 

기존 방법의 한계는 다음과 같이 정리할 수 있다.

* **Harris corner detector**는 널리 사용되었지만 scale-invariant하지 않다. 같은 물체가 더 크게 혹은 더 작게 보이면 같은 interest point를 안정적으로 찾기 어렵다. 
* **Hessian-Laplace / Harris-Laplace**는 scale-invariant하고 repeatability가 좋지만 계산 비용이 크다. 
* **SIFT**는 practical baseline으로 매우 강력했지만 descriptor가 **128차원**이어서 matching 비용이 크다. 
* **GLOH**는 더 distinctive할 수 있지만 계산 비용이 더 크다. 
* **PCA-SIFT**는 차원을 줄였지만 논문 기준으로는 SIFT보다 덜 distinctive하고 feature computation도 느렸다. 
* **Affine-invariant feature**는 더 큰 viewpoint change에는 유리할 수 있지만, 일반적인 상황에서는 복잡도 증가 대비 실익이 크지 않고 robustness에 부정적일 수 있다. 

이 흐름을 내가 이해한 방식으로 바꾸면 다음과 같다.

* **SIFT의 대략적 취지**
  → 정교하게 계산해서 안정적인 feature를 만들자
* **SURF의 대략적 취지**
  → 정교한 계산을 빠른 근사로 바꾸되, 성능은 최대한 유지하자

즉 SURF는 SIFT를 그대로 빠르게 구현한 버전이라기보다, **Hessian, integral image, Haar wavelet, compact descriptor**를 기반으로 local feature pipeline 전체를 다시 빠르게 설계한 방법으로 보는 편이 더 정확하다.

SURF는 다음 목표를 동시에 노린다.

* repeatability 유지 또는 개선
* distinctiveness 유지 또는 개선
* robustness 유지 또는 개선
* detection, descriptor computation, matching 전체 속도 개선

이를 위해 논문은 다음 설계를 채택한다.

* **integral image**
* **Fast-Hessian detector**
* **Haar-wavelet 기반 descriptor**
* **64차원 descriptor**
* **Laplacian sign 기반 indexing** 

이 장을 feature map 관점에서 보면, 좋은 표현은 단순히 “더 정교한 수학”으로만 만들어지는 것이 아니라는 점이 중요하다. feature는 잘 반응해야 할 뿐 아니라, 계산 가능해야 하고, 전체 파이프라인 비용 안에서 돌아가야 하며, 필요한 invariance만 선별적으로 확보해야 한다. 이 관점은 이후 CNN이나 PointPillar를 볼 때도 그대로 이어진다.

[그림 1 삽입]

**그림 1 배치 위치:** 1장 끝, “SURF가 선택한 해결 전략” 아래
**그림 1 캡션 예시:**
**그림 1. SURF의 동기와 설계 철학**
기존 방법의 한계(Harris, SIFT, GLOH, PCA-SIFT, affine-invariant methods)와 SURF가 선택한 해결 전략(integral image, Fast-Hessian, Haar-wavelet, 64D descriptor, Laplacian sign)을 대응시켜 보여준다.

**그림 1 이미지 프롬프트 (English):**

```text
Create a clean academic infographic on a white background titled "Why SURF was developed". Use a left-to-right engineering logic layout.
Left side: show boxed limitations labeled Harris corner detector, Hessian-Laplace / Harris-Laplace, SIFT, GLOH, PCA-SIFT, Affine-invariant features. Under each, add short labels such as "not scale invariant", "high computation cost", "128D matching cost", "more expensive", "less distinctive / slow", "too complex for common cases".
Center: place a bold arrow labeled "Engineering Goal: preserve robustness, reduce full pipeline cost".
Right side: show boxed SURF solutions labeled Integral Image, Fast-Hessian Detector, Haar-Wavelet Descriptor, 64D Compact Descriptor, Laplacian Sign Indexing.
Use clean vector style, thin black outlines, soft blue accent for solutions, muted red accent for limitations, large legible labels, no blurry text, no photorealism.
Add a footer sentence: "SURF redesigns the local feature pipeline for speed while preserving practical robustness."
```

> **정리:** SURF의 motivation은 “더 복잡한 feature”가 아니라, **실전에서 쓸 수 있을 만큼 빠른 local feature pipeline을 만드는 것**이다.

---

## 2. Feature 정의: What is the core definition of the feature?

SURF에서 feature는 단순한 픽셀 값이 아니다.
SURF feature는 개념적으로 다음 요소를 갖는 **local interest point + local descriptor**이다.

```text
feature = (x, y, scale, orientation, Laplacian sign, descriptor vector)
```

즉 SURF feature는 두 부분으로 나뉜다.

1. **어디가 특징점인가?**
   → detector가 찾는 interest point
2. **그 점 주변은 어떤 패턴인가?**
   → descriptor가 만드는 64차원 벡터

SURF에서 핵심 interest point는 **Hessian determinant가 scale-space에서 local maximum가 되는 지점**이다. 논문에서 detector는 Hessian matrix를 기반으로 정의된다.

[
H(x, \sigma) =
\begin{bmatrix}
L_{xx}(x,\sigma) & L_{xy}(x,\sigma) \
L_{xy}(x,\sigma) & L_{yy}(x,\sigma)
\end{bmatrix}
]

여기서 (L_{xx}, L_{xy}, L_{yy})는 Gaussian second-order derivative와 이미지의 convolution 결과이다. 

그러나 SURF는 이것을 그대로 비싸게 계산하지 않고, box filter를 이용해 다음과 같이 근사한다.

[
det(H_{approx}) = D_{xx}D_{yy} - (0.9D_{xy})^2
]

즉 detector 관점에서 SURF가 찾는 것은 단순히 “밝은 점”이 아니라,

* 주변과 비교해 구조적으로 두드러지고
* blob-like response가 크며
* 여러 scale 중 특정 scale에서 가장 강하게 나타나는

**sparse local keypoint**이다. 

이걸 내가 이해한 방식으로 풀면, 원본 2D 이미지는 밝기를 (z)축으로 올려서 보면 마치 굴곡이 있는 지형처럼 생각할 수 있다. 이 표현은 설명용 시각화이며, 이미지 밝기 구조를 직관적으로 이해하기 위한 것이다. 그 다음 (\sigma)를 바꾸며 여러 scale에서 이미지를 본다.

* (\sigma)가 작으면 원본에 가까운 미세 구조가 보인다
* (\sigma)가 커질수록 blur가 강해져 작은 구조는 사라지고 큰 구조가 상대적으로 남는다

즉 scale-space는 **다양한 크기의 구조를 보기 위한 표현**이다. 각 scale에서 Hessian 성분을 계산하고 determinant를 구하면, 각 위치가 얼마나 blob-like한 구조인지를 나타내는 response map이 만들어진다. 여기서 중요한 점은 detector가 무조건 “큰 blob만” 찾는 것이 아니라, **각 구조가 가장 잘 드러나는 scale에서 response가 크게 나타나는 점**을 찾는다는 것이다. 즉 찾는 것은 밝은가 어두운가 자체가 아니라, 주변과 비교했을 때 구조적으로 두드러지는가, 그리고 blob-like response가 큰가이다.

scale-space는 각 scale에서 계산된 response map들을 (\sigma)축으로 쌓아 놓은 표현으로 이해할 수 있다. 그리고 그 위에서 SURF는 ((x, y, \sigma)) 공간에서 **3D non-maximum suppression**을 수행한다. 즉 각 점을 주변 (3 \times 3 \times 3) 이웃과 비교하여 local maximum인 점만 남긴다. 이 과정은 central difference 계산이 아니라 **peak selection**이다. 최종적으로 선택된 점들은 원본 이미지의 ((x,y)) 위치에 대응되며, 각 점은 위치와 scale 정보를 갖는 sparse keypoint이다. 

Detector가 “어디를 볼지” 정한다면, Descriptor는 “그 지점을 어떻게 숫자로 표현할지” 정한다. 여기서 중요한 점은 Descriptor는 keypoint 그 점 하나를 64차원으로 바꾸는 것이 아니라, **keypoint를 중심으로 한 주변 패치(region)를 64차원 벡터로 요약하는 과정**이라는 점이다.

SURF descriptor 생성 과정은 다음과 같다.

1. detector가 찾은 keypoint ((x, y, s))를 기준으로 한 변 길이 (20s)인 정사각형 patch를 추출한다
2. 주변 Haar-wavelet 응답으로 dominant orientation을 구한다
3. patch를 그 방향에 맞춰 정렬한다
4. patch를 (4 \times 4) subregion으로 나눈다
5. 각 subregion에서 (\sum dx, \sum dy, \sum |dx|, \sum |dy|)를 계산한다
6. 총 (16 \times 4 = 64) 차원의 descriptor vector를 만든다

즉 SURF descriptor는 keypoint 주변의 local intensity structure를 **Haar-wavelet response 분포로 요약한 64차원 local feature**이다. 

[그림 2 삽입]

**그림 2 배치 위치:** 2장 중간, Hessian determinant 설명 뒤
**그림 2 캡션 예시:**
**그림 2. SURF feature의 전체 구성**
위쪽은 detector(Fast-Hessian + scale-space + 3D NMS), 아래쪽은 descriptor(orientation 정렬 + 4×4 subregion + Haar-wavelet 집계) 과정을 보여준다.

**그림 2 이미지 프롬프트 (English):**

```text
Create a white-background technical infographic titled "Core definition of a SURF feature". Use a two-panel vertical layout.
Top panel: detector pipeline. Show a grayscale image, a 3D brightness-surface interpretation, scale-space response maps stacked along sigma, Hessian determinant equation, and a 3D non-maximum suppression box selecting sparse keypoints. Add arrows between each stage.
Bottom panel: descriptor pipeline. Show one selected keypoint, a rotated square patch labeled 20s x 20s, a 4x4 grid subdivision, Haar wavelet dx and dy filters, and a final 64D vector block.
Use clean academic vector style, subtle blue and gray accents, large readable labels, equations rendered sharply, no blurry text.
Add small labels: "sparse keypoint" and "local descriptor".
```

[그림 3 삽입]

**그림 3 배치 위치:** 2장 끝, descriptor 설명 뒤
**그림 3 캡션 예시:**
**그림 3. Descriptor patch extraction 개념**
detector가 선택한 keypoint ((x,y,s))를 중심으로 한 변 길이 (20s)의 정사각형 patch를 추출하고, 이를 (4 \times 4) subregion으로 분할하여 64차원 descriptor를 만든다.

**그림 3 이미지 프롬프트 (English):**

```text
Generate a clean diagram titled "SURF descriptor patch extraction". Show a single grayscale image patch with a highlighted keypoint at the center. Around it, draw a rotated square support window labeled "20s". Next, show the same window subdivided into a 4x4 grid. Then zoom into one subregion with a 5x5 sampling grid and dx, dy Haar response examples. Finally, show a compact 64D vector representation.
Style: white background, academic illustration, vector-style lines, black and blue labels, no blur, large legible text, arrows connecting each step, minimal but precise layout.
```

> **정리:** SURF feature는 **Hessian determinant 기반 sparse keypoint + Haar-wavelet 기반 local descriptor**로 구성된 구조적 local feature이다.

---

## 3. Feature 생성 방식: How are these features generated?

SURF feature 생성은 크게 **검출**, **orientation assignment**, **descriptor 생성**, **matching 보조 정보**로 나뉜다. 

[그림 4 삽입]

**그림 4 배치 위치:** 3장 시작 직후
**그림 4 캡션 예시:**
**그림 4. SURF feature 생성 과정 전체 흐름**
Integral image를 이용해 box filter와 Haar wavelet 계산을 가속하고, Fast-Hessian detector로 keypoint를 찾은 뒤, orientation assignment와 descriptor 생성을 거쳐 최종 local feature를 구성하며, Laplacian sign은 matching 보조 정보로 사용된다.

**그림 4 이미지 프롬프트 (English):**

```text
Create a full pipeline technical infographic titled "How SURF features are generated". Use five connected panels from left to right:
1) Integral Image
2) Fast-Hessian Detector
3) Orientation Assignment
4) Descriptor Generation
5) Laplacian Sign
Show arrows connecting all panels. Use white background, academic slide style, crisp vector graphics, large readable labels, no blurry text.
Panel 1: grayscale patch, integral image table, rectangle sum formula with A B C D corners.
Panel 2: Dxx Dyy Dxy box filters, determinant equation, scale-space stack, 3D NMS box.
Panel 3: circular neighborhood, many small response arrows, one dominant red arrow.
Panel 4: rotated 20s patch, 4x4 grid, Haar dx dy, 64D vector.
Panel 5: bright blob vs dark blob and filtering of candidate matches by sign.
Add a bottom summary ribbon: "Acceleration + detector + orientation + descriptor + fast matching cue".
```

### Integral Image

SURF 속도의 핵심은 **integral image**다. Integral image는 위치 ((x,y))까지의 누적 픽셀 합을 저장한다.

[
I_\Sigma(x,y)=\sum_{i \le x}\sum_{j \le y} I(i,j)
]

이렇게 하면 임의의 upright rectangular region의 intensity sum을 사각형 크기와 무관하게 매우 적은 연산으로 계산할 수 있다. SURF는 detector의 box filter와 descriptor의 Haar wavelet이 모두 사각형 패턴 기반이므로, integral image와 매우 잘 맞는다. 

적분영상을 이해할 때 가장 중요한 것은 사각형 영역을 정의하는 네 꼭짓점 A, B, C, D가 각각 무엇을 뜻하는지 파악하는 것이다.

* **점 A (가장 왼쪽 위 모서리)**
  만약 우리가 구하려는 사각형이 이미지의 아주 구석에서 시작된다면, A는 ((0,0)) 위치의 누적합 자체가 된다. 기하학적으로는 원점부터 A까지의 가장 작은 누적 면적이다.
* **점 B (위쪽 경계선)**
  B가 첫 번째 행 끝에 있다면, ((0,0))부터 ((0,5))까지 가로 한 줄을 모두 더한 값이 저장된다. 즉, 우리가 구하려는 영역의 ‘천장’ 역할을 하는 누적 면적이다.
* **점 C (왼쪽 경계선)**
  C가 첫 번째 열 끝에 있다면, ((0,0), (1,0), (2,0), (3,0), (4,0), (5,0))을 모두 더한 값이 된다. 즉, 우리가 구하려는 영역의 ‘왼쪽 벽’ 역할을 하는 누적 면적이다.
* **점 D (가장 먼 오른쪽 아래 모서리)**
  D는 가장 오른쪽 아래까지의 누적합이므로, 예를 들어 6×6 이미지라면 전체 36개 픽셀 밝기를 모두 더한 값이 된다. 즉 우리가 보고 있는 가장 큰 누적 면적이다.

각 모서리는 단순한 점이 아니라, **원점 ((0,0))에서 그 점까지의 직사각형 전체 합**을 나타낸다. 즉 적분영상의 각 값은 “그 점 하나의 픽셀값”이 아니라, 원점부터 그 점까지 포함되는 직사각형 면적의 총합이다.

적분영상을 이용해 가운데 원하는 사각형 영역의 합만 남기려면 다음과 같이 생각하면 된다.

1. 전체 (D)를 가져온다
   → 원점부터 D까지의 큰 판 전체를 먼저 가져온다.
2. 윗부분 (B)를 뺀다
   → 원하지 않는 위쪽 누적 면적을 제거한다.
3. 왼쪽 (C)를 뺀다
   → 원하지 않는 왼쪽 누적 면적을 제거한다.
4. 겹친 부분 (A)를 다시 더한다
   → B를 뺄 때도 A가 빠지고, C를 뺄 때도 A가 빠지므로, A가 두 번 빠졌기 때문에 한 번 다시 더해줘야 한다.

따라서 원하는 사각형 합은 다음처럼 계산된다.

[
\text{Rect Sum} = D - B - C + A
]

이것은 적분영상 계산의 핵심이며, SURF가 box filter와 Haar wavelet을 매우 빠르게 계산할 수 있는 기하학적 기반이다.

[그림 5 삽입]

**그림 5 배치 위치:** 3.1 Integral Image 설명 뒤
**그림 5 캡션 예시:**
**그림 5. Integral image의 네 꼭짓점 해석과 직사각형 합 계산**
A, B, C, D는 각각 원점부터 해당 점까지의 누적 면적을 의미하며, 원하는 사각형 합은 (D - B - C + A)로 계산된다.

**그림 5 이미지 프롬프트 (English):**

```text
Create a pedagogical technical diagram titled "Integral Image Geometry". Use a white background and split the image into two sections.
Left section: show a small grayscale 6x6 image grid with an overlaid target rectangle. Mark four corners A, B, C, D around the rectangle. Beside it, show an integral image table of cumulative sums.
Right section: show a geometric decomposition explaining Rect Sum = D - B - C + A. Use colored transparent rectangles: D as large blue region, B as top red strip, C as left green strip, A as small yellow overlap. Include arrows and labels explaining that A must be added back because it is subtracted twice.
Style: clean vector academic infographic, crisp typography, large readable labels, no blur, no photorealism.
```

### Fast-Hessian Detector

기존 Hessian detector는 Gaussian second-order derivative를 직접 convolution해야 해서 계산 비용이 크다. SURF는 이를 **box filter**로 근사한다.

* (D_{xx}): x 방향 second derivative 근사
* (D_{yy}): y 방향 second derivative 근사
* (D_{xy}): xy mixed derivative 근사

그리고 근사된 Hessian determinant는 다음처럼 계산한다.

[
det(H_{approx}) = D_{xx}D_{yy} - (0.9D_{xy})^2
]

최소 scale에서는 (9 \times 9) box filter를 사용하며, 논문에서는 이를 (\sigma = 1.2) Gaussian derivative에 대응하는 것으로 본다. SURF의 scale-space 구성은 일반적인 Gaussian pyramid와 다르다. SIFT류는 이미지를 blur하고 downsampling하면서 pyramid를 만들지만, SURF는 원본 이미지를 유지하고 **filter size를 키우는 방식**으로 scale-space를 탐색한다. 예를 들어 (9 \times 9), (15 \times 15), (21 \times 21), (27 \times 27) 같은 필터 크기를 사용한다. 

Interest point는 다음 순서로 선택된다.

1. 각 scale layer에서 Hessian determinant response map 계산
2. ((x,y,\sigma)) 공간에서 (3 \times 3 \times 3) neighborhood non-maximum suppression
3. image space와 scale 방향으로 interpolation하여 localization 정교화 

여기서 feature map 관점으로 중요한 점은 SURF가 이미지 전체를 처음부터 sparse하게 처리하는 것이 아니라, 먼저 **dense한 response map**을 계산한 뒤 그 위에서 peak만 남긴다는 것이다. 즉 dense intermediate response를 거쳐 sparse keypoint representation으로 수축되는 구조다.

[그림 6 삽입]

**그림 6 배치 위치:** 3.2 Fast-Hessian Detector 설명 뒤
**그림 6 캡션 예시:**
**그림 6. Fast-Hessian detector의 계산 구조**
Gaussian second derivative를 box filter로 근사하고, 여러 filter size에서 Hessian determinant response를 계산한 뒤, 3D NMS를 통해 sparse keypoint를 선택한다.

**그림 6 이미지 프롬프트 (English):**

```text
Create a technical infographic titled "Fast-Hessian Detector". White background, academic vector style.
Top row: show three box filters labeled Dxx, Dyy, Dxy, with simple black and gray rectangles indicating positive and negative regions.
Middle row: show the equation det(Happrox) = Dxx Dyy - (0.9 Dxy)^2 in large clear typography.
Bottom row: show a sequence of filter sizes 9x9, 15x15, 21x21, 27x27 applied to the same original image. Then show stacked response maps along scale sigma. On the far right, show a 3D NMS cube selecting one local maximum point.
Use arrows between all stages, blue highlights for selected peaks, large readable labels, no blurry text.
```

### Orientation Assignment

Rotation invariance를 얻기 위해 SURF는 각 interest point에 **dominant orientation**을 부여한다. 방법은 다음과 같다.

* interest point 주변 반경 (6s)의 circular neighborhood를 본다
* (s)는 해당 point가 검출된 scale이다
* Haar wavelet response (d_x, d_y)를 계산한다
* wavelet size는 (4s), sampling step은 (s)
* response에 Gaussian weighting을 적용한다
* angle (\pi/3)의 sliding orientation window를 회전시키며 response vector를 합한다
* 가장 긴 vector가 나오는 방향을 dominant orientation으로 정한다 

U-SURF는 이 단계를 생략하므로 더 빠르지만 rotation-invariant하지 않다. 여기서 중요한 것은 rotation invariance가 “방향 정보를 버리는 것”이 아니라, **비교 기준 좌표계를 맞추는 것**이라는 점이다. SURF는 명시적으로 방향을 정렬한 뒤 descriptor를 계산한다. 반면 현대 CNN은 보통 augmentation과 학습을 통해 이런 변화를 흡수한다.

[그림 7 삽입]

**그림 7 배치 위치:** 3.3 Orientation Assignment 설명 뒤
**그림 7 캡션 예시:**
**그림 7. Dominant orientation assignment**
interest point 주변 Haar response 벡터들을 합산하여 가장 지배적인 방향을 찾고, 이를 descriptor의 기준 좌표계로 사용한다.

**그림 7 이미지 프롬프트 (English):**

```text
Create a diagram titled "Orientation Assignment in SURF". White background, clean academic style.
Show a circular neighborhood around a central keypoint. Inside the circle, draw many small blue arrows representing dx, dy Haar responses at sampled locations. Apply a subtle Gaussian weighting visual cue (stronger near center, lighter near boundary).
Overlay a highlighted angular sector labeled pi/3 sliding window. On the side, show summed vectors from candidate windows, with one longest red vector labeled "dominant orientation".
Add a final arrow showing that the descriptor coordinate frame is aligned to this direction.
Use crisp vector graphics, large labels, no blurry text.
```

### Descriptor 생성

Descriptor는 interest point 주변의 Haar-wavelet response 분포를 요약한다. 과정은 다음과 같다.

* interest point 중심에 orientation-aligned square window를 만든다
* window size는 (20s)
* 이를 (4 \times 4) sub-region으로 나눈다
* 각 sub-region 안에서 (5 \times 5) sample point를 사용한다
* 각 sample에서 Haar response (d_x, d_y)를 계산한다
* (d_x, d_y)는 interest point orientation 기준의 horizontal / vertical response다
* 각 sub-region마다 다음 4개 값을 저장한다

[
v = \left(\sum d_x, \sum d_y, \sum |d_x|, \sum |d_y|\right)
]

sub-region이 16개이고, 각 sub-region마다 4개 값이 있으므로 기본 SURF descriptor는

[
16 \times 4 = 64
]

차원을 가진다. 즉 기본 SURF descriptor는 **64차원**이다. SURF-128은 response를 sign에 따라 더 세분화하여 저장하므로 더 distinctive하지만 matching cost가 증가한다. 

이 구조는 feature map 관점에서 보면, **local patch를 작은 spatial bins로 나누고 그 안의 directional response를 pooling해 compact vector로 만드는 과정**이다. 즉 SURF descriptor는 일종의 handcrafted local pooled embedding으로 볼 수 있다.

[그림 8 삽입]

**그림 8 배치 위치:** 3.4 Descriptor 생성 설명 뒤
**그림 8 캡션 예시:**
**그림 8. SURF descriptor의 공간 분할과 통계 pooling**
정렬된 (20s) patch를 (4 \times 4) subregion으로 나누고, 각 영역에서 Haar response 통계를 집계해 64차원 벡터를 만든다.

**그림 8 이미지 프롬프트 (English):**

```text
Create a technical diagram titled "SURF Descriptor Construction". White background, clean vector infographic style.
Left: show a rotated square patch centered on a keypoint, labeled 20s.
Center: show the same patch subdivided into a 4x4 grid. Zoom into one cell and show a 5x5 sample lattice.
Below the zoomed cell, show two small Haar filters labeled dx and dy.
Right: show the descriptor formula v = (sum dx, sum dy, sum |dx|, sum |dy|), then a block labeled "16 subregions x 4 values = 64D descriptor".
Use arrows from patch to grid to sampled cell to formula to vector. Large readable labels, no blur, academic presentation style.
```

### Laplacian Sign

SURF는 matching을 빠르게 하기 위해 interest point의 **Laplacian sign**도 함께 저장한다.

* 밝은 blob on dark background인지
* 어두운 blob on bright background인지

를 구분하는 보조 정보다. matching할 때 Laplacian sign이 같은 feature끼리만 비교하므로, 추가 비용 없이 candidate를 줄이고 matching 속도와 robustness를 약간 개선할 수 있다. 중요한 점은 Laplacian sign이 descriptor 차원을 늘리는 요소가 아니라, **matching 후보를 줄이는 indexing 정보**라는 점이다. 

[그림 9 삽입]

**그림 9 배치 위치:** 3.5 Laplacian Sign 설명 뒤
**그림 9 캡션 예시:**
**그림 9. Laplacian sign 기반 candidate filtering**
bright-on-dark와 dark-on-bright 구조를 구분하여, 같은 contrast polarity를 가진 feature끼리만 비교함으로써 matching 비용을 줄인다.

**그림 9 이미지 프롬프트 (English):**

```text
Create a simple technical illustration titled "Laplacian Sign for Fast Matching". White background, academic vector style.
Show two small blob examples: one bright blob on dark background labeled "+", one dark blob on bright background labeled "-".
To the right, show feature matching arrows where only plus-to-plus and minus-to-minus comparisons are allowed, while cross-sign matches are blocked with a red X.
Add a small label: "cheap indexing cue, not part of descriptor dimension".
Use crisp large typography, minimal colors (blue and gray with red X), no blurry text.
```

> **정리:** SURF의 feature 생성은 **integral image로 계산을 가속하고, Fast-Hessian으로 sparse keypoint를 찾고, orientation-aligned local pooling으로 64D descriptor를 만드는 과정**이다.

---

## 4. Spatial 구조: Dense or Sparse?

SURF의 최종 feature 구조는 **sparse**하다. SURF는 CNN처럼 이미지 전체의 모든 위치에 대해 descriptor를 만드는 dense feature map 방식이 아니다. 대신 먼저 **Fast-Hessian detector**가 이미지와 scale-space 전체에서 salient interest point 후보를 찾고, 그중 local maximum만 선택한 뒤, **선택된 point 주변에서만 descriptor를 생성**한다. 

즉 SURF의 전체 흐름은 다음처럼 이해할 수 있다.

```text
image
→ scale-wise Hessian response maps
→ 3D non-maximum suppression over x, y, scale
→ sparse interest points
→ local descriptor per interest point
```

SURF는 detector 단계에서 이미지 전체를 무차별적으로 벡터화하지 않는다. 먼저 각 scale layer에서 Hessian determinant response를 위치별로 계산하고, 그 결과를 ((x,y,\sigma)) 공간으로 쌓은 뒤, (3 \times 3 \times 3) neighborhood에서 **3D non-maximum suppression**을 수행한다. 그 결과 response가 약한 위치는 제거되고, 주변보다 강한 local maximum만 남으며, 최종적으로 소수의 interest point만 선택된다. 즉 최종 SURF feature는 이미지 전체에 촘촘히 분포하는 dense descriptor가 아니라, **선택된 keypoint들만 남는 sparse representation**이다. 

다만 SURF가 처음부터 완전히 sparse하게 시작하는 것은 아니다. detector 내부에서는 이미지 전체에 대해 다음과 같은 **dense 또는 semi-dense response 계산**이 먼저 수행된다.

* 각 scale layer에서 Hessian determinant response를 이미지 위치별로 계산
* 각 layer의 response map을 scale 축으로 쌓음
* ((x,y,\sigma)) 공간에서 local maximum 검색

즉 SURF는 **계산 과정에서는 dense한 response map을 거치지만, 결과 표현은 sparse**하다고 볼 수 있다.

한편 각 keypoint 내부의 descriptor 구조는 매우 규칙적인 **local grid structure**를 가진다. SURF descriptor는 다음 spatial organization을 갖는다.

* interest point 중심의 **(20s) square region**
* 이를 **(4 \times 4) sub-region grid**로 분할
* 각 sub-region마다 Haar-wavelet response 통계값 4개 저장
* 전체적으로 (16 \times 4 = 64) 차원 descriptor 구성 

즉 각 feature 내부에서는 단순한 1차원 벡터처럼 보이지만, 실제로는

```text
4 × 4 spatial bins
×
(Σdx, Σdy, Σ|dx|, Σ|dy|)
```

라는 **공간 분할 + 통계 pooling 구조**를 가진다.

결국 SURF의 spatial 구조는 한 문장으로 요약하면 다음과 같다.

> **이미지 전체에 대해서는 sparse feature selection을 수행하고, 각 selected feature 내부에서는 4×4 local spatial pooling structure를 사용한다.**

즉 SURF는:

* **global level**에서는 sparse
* **local descriptor level**에서는 grid-structured

라고 볼 수 있다.

이 구조는 SURF가 왜 효율적인지를 잘 보여준다. 만약 이미지 전체 모든 위치에 descriptor를 만들었다면 계산량이 매우 커지고, matching cost도 급격히 증가하며, noise나 비의미적 영역까지 모두 포함하게 된다. SURF는 detector가 먼저 **볼 가치가 있는 위치만 선택**하고, descriptor는 그 **선택된 위치 주변만 정교하게 요약**한다. 즉 계산 자원을 salient local structure에만 집중하는 구조다.

[그림 10 삽입]

**그림 10 배치 위치:** 4장 끝
**그림 10 캡션 예시:**
**그림 10. SURF의 global sparse / local structured spatial organization**
이미지 전체에 대해서는 sparse keypoint만 남기고, 각 keypoint 내부에서는 (4 \times 4) spatial grid로 local descriptor를 구성한다.

**그림 10 이미지 프롬프트 (English):**

```text
Create an infographic titled "Sparse globally, structured locally". White background, academic vector style.
Left side: show a full image with many candidate response locations, then after 3D NMS only a few highlighted sparse keypoints remain.
Right side: zoom into one selected keypoint and show a rotated 20s patch subdivided into a 4x4 grid, with each cell producing four pooled statistics.
Add a central label: "Global sparse selection -> Local structured descriptor".
Use arrows and clean labeled boxes, large readable text, no blur.
```

> **정리:** SURF는 **전역적으로는 sparse하고, 각 feature 내부에서는 structured grid-based representation**을 갖는 방식이다.

---

## 5. Invariance: What transformations is SURF robust to?

SURF가 직접 목표로 하는 invariance는 **scale**과 **rotation**이다. 다만 photometric 변화에도 일정 수준 robust하도록 설계되어 있다. 여기서 중요한 점은 “invariance”와 “robustness”를 구분하는 것이다. SURF는 scale과 rotation에는 명시적으로 invariant하게 설계되었고, illumination과 viewpoint 변화에 대해서는 주로 robustness 수준에서 대응한다. 

### Scale Invariance

Scale invariance는 Fast-Hessian scale-space로 얻는다.

* 여러 filter size에서 Hessian determinant response를 계산한다
* scale-space에서 local maximum을 찾는다
* descriptor window 크기, Haar wavelet 크기, sampling step을 모두 scale (s)에 맞춰 조정한다

따라서 같은 구조가 이미지에서 크게 보이거나 작게 보이더라도 대응되는 scale에서 검출될 수 있다. 여기서 feature map 관점으로 중요한 점은, **하나의 고정 receptive field로는 모든 크기의 구조를 잘 표현할 수 없다는 것**이다. SURF의 scale-space는 고전적인 multi-scale feature extraction이며, 이는 현대 CNN의 multi-scale feature hierarchy와 직접 연결된다. 

### Rotation Invariance

Rotation invariance는 dominant orientation assignment로 얻는다.

* interest point 주변 Haar response의 dominant direction을 찾는다
* descriptor window를 그 방향에 맞춰 회전 정렬한다
* descriptor의 horizontal, vertical response도 이 orientation 기준으로 계산한다

이 때문에 이미지가 회전되어도 비슷한 descriptor가 생성될 수 있다. 단, U-SURF는 orientation assignment를 생략하므로 rotation-invariant하지 않다. 대신 더 빠르고, 카메라가 거의 수평을 유지하는 응용에서는 오히려 discriminative power가 좋아질 수 있다. 여기서 중요한 건 rotation invariance가 방향 정보를 버리는 것이 아니라, **비교 기준 좌표계를 맞추는 것**이라는 점이다. 

### Illumination Robustness

SURF는 color를 사용하지 않고 intensity 기반으로 동작한다. 논문은 photometric deformation을 단순한 linear model, 즉 scale factor와 offset으로 가정한다.

* Haar wavelet response는 intensity offset, 즉 밝기 bias에 영향을 덜 받는다
* Descriptor를 unit vector로 normalize하여 contrast scale 변화에 대응한다
* Laplacian sign으로 contrast polarity를 구분해 부적절한 matching을 줄인다

즉 SURF는 일반적인 모든 조명 변화에 대해 불변이라기보다, **밝기 bias와 contrast scaling 같은 단순 선형 photometric 변화에 대해 robust하도록 설계된 방법**이다. 

### Viewpoint / Affine Robustness

SURF는 완전한 affine-invariant feature는 아니다. 논문은 skew, anisotropic scaling, perspective effect를 second-order effect로 보고, descriptor의 overall robustness가 어느 정도 처리한다고 본다. 따라서 SURF는 다음 변화에 비교적 강하다.

* scale change
* in-plane rotation
* moderate illumination change
* 어느 정도의 viewpoint change
* localization error와 small deformation

하지만 큰 out-of-plane viewpoint change에 대해서는 affine-invariant detector만큼 명시적으로 강한 구조는 아니다. 따라서 SURF는 **full affine invariance보다 practical operating point를 택한 feature system**으로 이해하는 것이 맞다. 

이 장을 feature map 공부 관점에서 보면 중요한 것은 “무엇에 강한가”를 외우는 것이 아니라, **좋은 feature representation은 입력 변화가 있어도 같은 구조를 다시 비슷하게 표현하도록 설계되어야 한다**는 점이다. scale은 receptive field 문제이고, rotation은 기준 좌표계 문제이며, photometric robustness는 raw intensity 대신 구조적 변화를 안정적으로 뽑아내는 문제다.

[그림 11 삽입]

**그림 11 배치 위치:** 5장 끝
**그림 11 캡션 예시:**
**그림 11. SURF의 invariance와 robustness 범위**
SURF는 scale과 rotation에는 명시적으로 invariant하게 설계되었고, 단순 photometric 변화와 일부 기하학적 왜곡에는 robust하지만, full affine invariance를 목표로 하지는 않는다.

**그림 11 이미지 프롬프트 (English):**

```text
Create a clear academic infographic titled "SURF invariance and robustness". White background, vector style.
Use four columns:
1) Scale invariance: same blob shown at different sizes, detected at corresponding scales.
2) Rotation invariance: same local pattern rotated, then aligned by dominant orientation.
3) Illumination robustness: brightness offset and contrast change with Haar responses and normalization.
4) Limited affine/viewpoint robustness: moderate viewpoint okay, large out-of-plane change marked as limited.
At the bottom add a summary bar: "Explicit invariance: scale, rotation | Robustness: simple photometric changes | Limited: strong affine/viewpoint changes".
Use large sharp labels, clean arrows, no blur.
```

> **정리:** SURF는 **scale과 rotation에는 명시적으로 invariant하고, 단순 photometric 변화와 일부 기하학적 왜곡에는 robust하지만, full affine-invariant feature는 아니다.**

---

## 6. Trade-off: Speed vs Robustness / Accuracy

SURF의 핵심 trade-off는 **정확한 Gaussian 기반 계산을 버리고, box filter와 integral image 기반 근사로 속도를 얻는 것**이다. 이 장에서 중요한 것은 단순히 “SURF가 빠르다”가 아니라, **좋은 feature는 정확도와 강건성뿐 아니라 계산 비용까지 포함해 설계되어야 한다**는 점이다. 

### Speed Gains

논문 실험에서 Fast-Hessian detector는 Graffiti 이미지 기준으로 다음과 같은 속도를 보인다.

```text
Fast-Hessian:      120 ms
DoG:               400 ms
Hessian-Laplace:   650 ms
Harris-Laplace:   1800 ms
```

즉, 논문 기준으로 Fast-Hessian은 DoG보다 3배 이상 빠르고, Hessian-Laplace보다 5배 이상 빠르다. Descriptor까지 포함한 시간도 다음과 같다.

```text
U-SURF:     255 ms
SURF:       354 ms
SURF-128:   391 ms
SIFT:      1036 ms
```

SIFT 대비 SURF는 훨씬 빠르다. 여기서 중요한 것은 속도가 detector만의 문제가 아니라 **detection, description, matching 전체 파이프라인의 비용**이라는 점이다. 

### Accuracy / Robustness Cost

근사화에는 비용이 있다.

* Gaussian second-order derivative를 box filter로 근사하므로 이론적으로는 정확한 scale-space representation이 아니다
* Affine-invariant detector가 아니므로 큰 viewpoint 변화에는 제한이 있다
* 64차원 descriptor는 128차원 descriptor보다 compact하지만, 경우에 따라 discriminative detail이 줄 수 있다

하지만 논문은 실험적으로 이 비용이 크지 않다고 주장한다.

* Fast-Hessian repeatability는 DoG, Hessian-Laplace와 comparable하거나 일부 sequence에서는 더 좋다
* SURF descriptor는 SIFT, PCA-SIFT, GLOH보다 여러 benchmark에서 좋은 recall-precision을 보인다
* Object recognition 실험에서는 SURF-128이 가장 높은 recognition rate를 보인다 

즉 SURF는 “가장 정교한 수학적 표현”을 택한 것이 아니라, **비용 대비 성능이 좋은 operating point**를 택한 것이다.

### SURF Variants Trade-off

SURF 계열의 trade-off는 다음처럼 볼 수 있다.

```text
U-SURF
- 가장 빠름
- rotation invariance 없음
- 카메라 roll 변화가 작으면 실용적

SURF-64
- 기본형
- 속도와 robustness 균형
- SIFT보다 matching 비용 낮음

SURF-128
- 더 distinctive
- matching 비용 증가
- 정확도 중시 응용에 유리
```

여기서 feature map 관점으로 중요한 것은, **표현력을 늘리면 보통 계산량도 늘어난다**는 점이다. 이는 현대 CNN에서도 feature channel 수, backbone width, pyramid depth, head complexity를 결정할 때 반복되는 문제다. 즉 64D descriptor와 128D descriptor의 선택은, 오늘날 CNN에서의 **feature width 설계 문제**와 매우 유사하다.

[그림 12 삽입]

**그림 12 배치 위치:** 6장 끝
**그림 12 캡션 예시:**
**그림 12. SURF의 속도–강건성 trade-off**
정확한 Gaussian 기반 계산 대신 box filter approximation과 integral image를 사용해 속도를 얻고, SURF-64 / SURF-128 / U-SURF의 operating point를 비교한다.

**그림 12 이미지 프롬프트 (English):**

```text
Create a technical infographic titled "Trade-off: Speed vs Robustness / Accuracy". White background, clean academic vector style.
Left side: show a comparison chart with detector timings: Fast-Hessian, DoG, Hessian-Laplace, Harris-Laplace.
Center: show a conceptual trade-off arrow from "Exact Gaussian computation" to "Approximate box filter + integral image".
Right side: compare U-SURF, SURF-64, SURF-128 in three stacked boxes with tags like "fastest", "balanced", "more distinctive but heavier".
Bottom: add a small summary line "Practical operating point, not maximal complexity".
Use large legible labels, blue-gray color palette, no blur.
```

> **정리:** SURF의 핵심 trade-off는 **정확한 계산을 조금 포기하는 대신, 비용 대비 성능이 좋은 practical operating point를 선택한 것**이다.

---

## 7. CNN과의 연결: Classical Feature Engineering to Deep Learning

SURF는 handcrafted local feature pipeline이고, CNN은 learned feature pipeline이다. 하지만 구조적으로 대응되는 부분이 많다. 중요한 점은 구현이 같다는 뜻이 아니라, **좋은 feature를 어떻게 만들 것인가라는 문제를 SURF는 수작업 규칙으로 풀고, CNN은 학습 기반으로 푼다**는 점이다. 

### Hessian-based Blob Detection vs CNN Feature Map Extraction

SURF의 Fast-Hessian detector는 이미지에서 blob-like salient point를 찾는 고정된 filter bank라고 볼 수 있다.

```text
SURF:
image
→ fixed box filters approximating Hessian
→ determinant response map
→ non-maximum suppression
→ sparse keypoints
```

CNN에서는 이 역할이 learned convolution layer와 activation map으로 대체된다.

```text
CNN:
image
→ learned convolution filters
→ multi-channel feature maps
→ pooling / stride / FPN
→ dense semantic or geometric representation
```

차이는 다음과 같다.

* SURF의 filter는 사람이 설계한 Hessian / Haar 기반 고정 필터다
* CNN의 filter는 데이터로부터 학습된다
* SURF는 sparse keypoint를 뽑는다
* CNN backbone은 보통 dense feature map을 유지한다
* SURF의 scale-space는 filter size를 바꾸는 방식이다
* CNN의 multi-scale representation은 stride, pooling, feature pyramid, dilated convolution 등으로 구현된다

즉, SURF의 Hessian response map은 현대 CNN에서의 **objectness map, saliency map, keypoint heatmap, feature activation map**과 개념적으로 연결된다.

### SURF Descriptor vs CNN Local Descriptor

SURF descriptor는 (4 \times 4) grid에서 Haar response를 pooling한다. 이는 CNN 관점에서 보면 다음과 유사하다.

```text
SURF descriptor:
fixed Haar filters
→ local response dx, dy
→ 4x4 spatial pooling
→ normalization
→ 64D vector
```

```text
CNN local feature:
learned convolution filters
→ local activation tensor
→ pooling / normalization
→ embedding vector
```

SURF의 (\sum d_x, \sum d_y, \sum |d_x|, \sum |d_y|)는 HOG/SIFT류처럼 gradient 분포를 요약하는 hand-crafted embedding이다. CNN은 이 요약 방식을 사람이 정하지 않고, loss function에 맞게 convolution filter와 feature aggregation 방식을 학습한다.

### Integral Image vs Efficient CNN Computation

SURF의 integral image는 rectangular filter response를 빠르게 계산하기 위한 acceleration structure다. CNN에서는 비슷한 목적을 다음 방식들이 담당한다.

* convolution 최적화
* separable convolution
* depthwise convolution
* cumulative sum류 연산
* pooling acceleration
* GPU 병렬화
* sparse convolution

즉, SURF는 알고리즘적 trick으로 속도를 얻고, CNN은 대체로 병렬 하드웨어와 학습 가능한 연산 구조로 속도와 표현력을 얻는다.

### Non-Maximum Suppression과 Modern Detection

SURF의 interest point 선택은 scale-space에서 local maximum를 찾는 NMS다. 현대 detection, keypoint estimation, object detection에서도 비슷한 구조가 반복된다.

* heatmap peak selection
* anchor/objectness score NMS
* top-K keypoint selection
* corner/center point detection
* local maximum suppression

다만 CNN에서는 score map 자체가 학습되고, SURF에서는 Hessian determinant라는 hand-crafted score를 사용한다.

### PointPillars와의 연결

PointPillars는 LiDAR point cloud를 pillar 단위로 나누고, 각 pillar의 point feature를 aggregate한 뒤 BEV pseudo-image를 만들어 2D CNN backbone에 넣는다. 개념적으로 비교하면 다음과 같다.

```text
SURF:
2D image
→ sparse salient keypoint detection
→ local patch descriptor
→ descriptor matching
```

```text
PointPillars:
3D point cloud
→ sparse points grouped into pillars
→ local point feature aggregation
→ dense BEV pseudo-image
→ CNN backbone
```

공통점은 다음이다.

* local neighborhood 정보를 모은다
* spatial binning 구조를 사용한다
* local response 또는 local feature를 aggregation한다
* 이후 matching, detection, recognition에 사용할 representation을 만든다

차이는 더 중요하다.

* SURF는 sparse keypoint 중심이다
* PointPillars는 sparse point cloud를 regular BEV grid로 바꾼 뒤 dense CNN 처리를 한다
* SURF의 descriptor는 hand-crafted Haar response다
* PointPillars의 pillar feature와 CNN feature는 learned representation이다
* SURF의 Hessian detector는 “어디를 볼지”를 hand-crafted rule로 정한다
* PointPillars/CNN backbone은 task loss를 통해 유용한 공간 feature를 학습한다

따라서 Hessian-based blob detection은 PointPillars backbone 자체보다는, 현대 네트워크에서의 **learned keypoint, objectness, saliency selection module**에 더 가깝다. 반면 SURF descriptor의 (4 \times 4) pooling 구조는 CNN의 local receptive field, spatial pooling, feature embedding과 연결된다.

이 장에서 중요한 것은 SURF를 “옛날 방법”으로 치우는 것이 아니라, **feature map, multi-scale, local aggregation, sparse representation, invariance 설계**라는 현대 detector의 핵심 개념이 이미 SURF 안에 다 들어 있다는 점이다. 그래서 SURF는 CNN 이전 시대의 방법이지만, 현대 detector를 이해하는 데 좋은 교과서 역할을 한다.

[그림 13 삽입]

**그림 13 배치 위치:** 7장 끝
**그림 13 캡션 예시:**
**그림 13. SURF와 CNN/PointPillars의 구조적 대응 관계**
SURF의 detector–descriptor pipeline은 현대 CNN의 feature map extraction, local aggregation, sparse selection과 개념적으로 대응된다.

**그림 13 이미지 프롬프트 (English):**

```text
Create a comparative academic infographic titled "From SURF to CNN / PointPillars". White background, wide horizontal layout.
Left column: SURF pipeline: image -> fixed box filters approximating Hessian -> determinant response map -> sparse keypoints -> local patch descriptor.
Middle column: CNN pipeline: image -> learned convolution filters -> multi-channel feature maps -> pooling / FPN -> task head.
Right column: PointPillars pipeline: point cloud -> pillars -> local point feature aggregation -> BEV pseudo-image -> 2D CNN backbone.
Add dashed correspondence arrows between SURF detector and CNN feature map extraction, SURF descriptor and CNN local embedding, SURF sparse keypoints and PointPillars sparse input representation.
Use large legible labels, subtle blue/gray palette, clean vector graphics, no blurry text.
```

> **정리:** SURF는 CNN 이전 시대의 방법이지만, **feature map, multi-scale, local aggregation, sparse representation, invariance 설계라는 현대 detector의 핵심 개념을 이미 갖고 있는 교과서적인 구조**다.

---

## 전체 한 줄 결론

> SURF는 SIFT의 강점을 유지하면서 계산 병목을 줄이기 위해 **detector, descriptor, invariance, matching cue를 전체 시스템 관점에서 다시 설계한 빠른 local feature architecture**이며, 이를 이해하는 과정은 곧 **feature map이 무엇인지 이해하는 과정**과 직접 연결된다.