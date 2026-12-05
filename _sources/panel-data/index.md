# 패널 데이터 분석 — FTA와 수출

```{raw} html
<div class="hero-a">
<div class="hero-ghost" aria-hidden="true">패널</div>
<p class="hero-eyebrow"><span class="hero-ai">AI</span> 데이터 분석</p>
<p class="hero-title" aria-hidden="true">FTA와<br><em>수출</em></p>
<img class="hero-icon dark-light" src="../_static/hero-panel-data.png" alt="">
</div>
```

한국과 206개국의 26년 무역 데이터로 FTA가 한국의 수출을 늘렸는지 분석한다. 횡단면과 패널, 고정효과, 확률효과, 하우스만 검정과 연도 효과를 차례로 본다.

## 이 장을 읽는 법

이 장은 AI가 만든 1쪽 보고서에서 출발한다. 첫 절에서 보고서 전체를 훑고, 이어지는 네 절에서 보고서의 줄을 하나씩 살펴본다. 장 끝의 "직접 해 보기"에서는 같은 보고서를 자기 데이터로 받아 내는 프롬프트와, 이 장의 계산을 파이썬으로 따라 하는 노트북, 같은 계산을 R로 따라 하는 노트북을 다룬다.

## 데이터

CEPII Gravity 데이터베이스(2022년 11월 판)에서 수출국을 한국으로 고정해 뽑은 상대국 × 연도 패널, 1995~2020년, 206개국, 4,909개 관측. {download}`CSV 내려받기 <../data/korea-exports-panel-1995-2020.csv>`

:::{admonition} 데이터 출처와 이용 안내
:class: note
출처: CEPII Gravity V202211 (Conte, M., Cotterlaz, P., & Mayer, T. (2022). The CEPII Gravity Database. CEPII Working Paper 2022-05). Etalab Open License 2.0에 따라 출처를 밝히고 가공해 제공한다. 이 책은 한국이 수출국인 행만 골라 변수 일곱 개(연도, 상대국코드, 상대국, 수출, 상대국 GDP, 거리, FTA)로 정리했다.
:::

## 강의영상

- [1\. 보고서 — FTA는 한국의 수출을 늘렸나](https://www.youtube.com/watch?v=XF6QIqcy3Nk)
- [2\. 단체 사진과 사진첩 — 횡단면과 패널](https://www.youtube.com/watch?v=8mFLJjo6NlU)
- [3\. 어제의 나와 비교하기 — 고정효과](https://www.youtube.com/watch?v=u2Rn7IfSY78)
- [4\. 두 가지 차이를 섞기 — 확률효과](https://www.youtube.com/watch?v=DkSXHt0azrc)
- [5\. 무엇을 고르나 — 하우스만 검정과 연도 효과](https://www.youtube.com/watch?v=huzfBfOC5ZA)
- [직접 해 보기(프롬프트와 파이썬 노트북)](https://www.youtube.com/watch?v=Z0RH7Fb_3Tc)
