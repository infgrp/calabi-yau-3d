# 칼라비–야우 다양체 (three.js)

페르마 곡면 `z₁ⁿ + z₂ⁿ = 1` (ℂ² 안의 복소 곡선, 실 2차원 곡면)을 점 구름으로 그리고, 실 4차원에서 회전시키며 3차원으로 투영합니다.
`index.html` 하나로 동작합니다. ES 모듈과 CDN(three.js, KaTeX)을 쓰므로 로컬 서버로 여세요.

```
python -m http.server 8000
# http://localhost:8000/            칼라비–야우
# http://localhost:8000/?n=3        차수 지정
# http://localhost:8000/?work=medusa  참조 이미지의 "Celestial Medusa" 수식
```

## 계산
- 한 조각: `z₁ = cosh(ξ+iθ)^{2/n}`, `z₂ = (−i sinh(ξ+iθ))^{2/n}` → `z₁ⁿ + z₂ⁿ = cosh² − sinh² = 1`, `0 ≤ θ ≤ π/2`
- 1의 n제곱근 `e^{2πik₁/n}`, `e^{2πik₂/n}` 을 곱한 n² 조각을 이어 붙임 (A. J. Hanson, 1994)
- 투영: `(Re z₁, Re z₂, cos α Im z₁ + sin α Im z₂)`, 그 전에 (Re z₁, Im z₂)·(Im z₁, Re z₂) 평면 4차원 회전
- 모든 계산은 정점 셰이더에서 (n=5, 점 약 14만 개)

## 조작
마우스 회전·확대, **H** 글자/패널 숨기기, 패널에서 n·ξ 범위·밀도·투영각·4D 회전·흐름·색·글로우, **4K PNG 저장**.
