# 로지스틱 회귀 — 내일 비가 올 확률

```{raw} html
<div class="hero-a">
<div class="hero-ghost" aria-hidden="true">로지스틱</div>
<p class="hero-eyebrow"><span class="hero-ai">AI</span> 데이터 분석</p>
<p class="hero-title" aria-hidden="true">오늘 저녁의 날씨로 본<br><em>내일 비의 확률</em></p>
<img class="hero-icon dark-light" src="../_static/hero-logistic-regression.png" alt="">
</div>
```

서울의 10년 날씨 기록으로 오늘 저녁의 날씨가 내일 비가 올 확률과 어떻게 이어지는지 분석한다. 결과가 예(1)와 아니요(0)뿐일 때 직선의 회귀식을 그대로 쓰는 선형확률모형에서 출발해, 로지스틱 곡선, 오즈비와 평균 한계효과, 계수를 구하는 최대가능도 추정, 모형이 예측한 확률을 실제와 비교하는 일과 설명변수의 측정 시점을 차례로 본다.

## 이 장을 읽는 법

이 장은 AI가 만든 1쪽 보고서에서 출발한다. 첫 절에서 보고서 전체를 훑고, 이어지는 다섯 절에서 보고서의 줄을 하나씩 살펴본다. 장 끝의 "직접 해 보기"에서는 같은 보고서를 자기 데이터로 받아 내는 프롬프트와, 이 장의 계산을 파이썬으로 따라 하는 노트북을 다룬다.

## 데이터

기상청 종관기상관측(ASOS) 서울 지점(108)의 2016 ~ 2025년 기록 두 파일. 일별 데이터는 한 행이 하루(3,653행)이고, 시간별 데이터는 한 행이 한 시간(87,672행)이다. 일별 데이터의 일강수량이 빈칸인 날은 비가 오지 않은 날이다. CSV 내려받기: {download}`asos-seoul-daily-2016-2025.csv <../data/asos-seoul-daily-2016-2025.csv>` · {download}`asos-seoul-hourly-2016-2025.csv <../data/asos-seoul-hourly-2016-2025.csv>`

:::{admonition} 데이터 출처와 이용 안내
:class: note
출처: 기상청 종관기상관측(ASOS) 서울 지점 일자료 · 시간자료, 공공데이터포털(<https://www.data.go.kr>) 기상청 API로 2026년 11월에 받음. 공공누리 제1유형(출처표시)에 따라 출처를 밝히고 받은 그대로 제공한다. 다른 지점이나 기간은 기상청 기상자료개방포털(<https://data.kma.go.kr>)에서 받을 수 있다.
:::

## 강의영상

- [1\. 보고서 — 오늘 저녁의 날씨로 본 내일 비의 확률](https://www.youtube.com/watch?v=-rFbmpQG9s4)
- [2\. 0과 1을 회귀하면 — 선형확률모형](https://www.youtube.com/watch?v=27EH2AUW1fw)
- [3\. S자 곡선 — 로지스틱 회귀](https://www.youtube.com/watch?v=5xN-73YvRII)
- [4\. 계수를 어떻게 읽나 — 오즈와 확률의 차이](https://www.youtube.com/watch?v=XV7cQxo5nWU)
- [5\. 가장 그럴듯한 계수 — 최대가능도 추정](https://www.youtube.com/watch?v=p-a_q-0iChU)
- [6\. 30%라고 한 날 열에 셋 — 예측 확률 읽기](https://www.youtube.com/watch?v=UzjAYqxpPHg)
- [직접 해 보기(프롬프트와 파이썬 노트북)](https://www.youtube.com/watch?v=UdcKE_0bbAs)
