# 머신러닝 — 처음 보는 데이터로 채점하기

```{raw} html
<div class="hero-a">
<div class="hero-ghost" aria-hidden="true">머신러닝</div>
<p class="hero-eyebrow"><span class="hero-ai">AI</span> 데이터 분석</p>
<p class="hero-title" aria-hidden="true">처음 보는 데이터로<br><em>채점하기</em></p>
<img class="hero-icon dark-light" src="../_static/hero-machine-learning.png" alt="">
</div>
```

서울 아파트 실거래가를 단지별로 모아, 처음 보는 단지의 전용 84㎡ 가격을 얼마나 잘 맞히는지 채점한다. 닮은 단지 모형과 회귀식, 두 가지 모형으로 오차, 훈련 데이터와 시험 데이터, 과적합, 교차검증, 누출을 차례로 보고, 머신러닝의 여러 모형을 지도 한 장으로 펼친다.

## 이 장을 읽는 법

이 장은 AI가 만든 1쪽 보고서에서 출발한다. 첫 절에서 보고서 전체를 훑고, 이어지는 다섯 절에서 보고서의 줄을 하나씩 살펴본다. 장 끝의 "직접 해 보기"에서는 같은 보고서를 자기 데이터로 받아 내는 프롬프트와, 이 장의 계산을 파이썬으로 따라 하는 노트북을 다룬다.

## 데이터

국토교통부 실거래가 공개시스템의 서울 아파트 매매 1년치(계약일 2025년 10월 ~ 2026년 10월). {download}`CSV 내려받기 <../data/seoul-apt-sales-2025-10-2026-10.csv>`

:::{admonition} 데이터 출처와 이용 안내
:class: note
출처: 국토교통부 실거래가 공개시스템(<https://rt.molit.go.kr>), 서울 아파트 매매, 계약일 2025년 10월 ~ 2026년 10월, 2026년 10월 7일 추출.
이 데이터는 법적 효력이 없는 참고용이며 계약일 기준이라, 신고일 기준으로 집계되는 공식통계(한국부동산원 R-ONE의 부동산거래현황)와 다를 수 있다. 신고 정보가 바뀌거나 해제되면 같은 기간을 다시 받아도 건수가 달라질 수 있다. 이 책은 교육 목적으로 원데이터를 그대로 함께 제공한다.
:::

## 강의영상

- [1\. 보고서 — 처음 보는 단지의 아파트 가격을 얼마나 잘 맞히나](https://www.youtube.com/watch?v=e-f-GpNsaok)
- [2\. 설명하기와 맞히기 — 오차로 채점한다](https://www.youtube.com/watch?v=-CjPiGdYPyY)
- [3\. 외운 것과 배운 것 — 훈련 데이터와 시험 데이터](https://www.youtube.com/watch?v=X5SwKs3pVl4)
- [4\. 알맞은 유연함 — 과적합](https://www.youtube.com/watch?v=lZbPD6MK_E0)
- [5\. 점수를 믿어도 되나 — 누출](https://www.youtube.com/watch?v=JJPia9K1Sjs)
- [6\. 머신러닝의 지도](https://www.youtube.com/watch?v=fLwNDMcG8As)
- [직접 해 보기(프롬프트와 파이썬 노트북)](https://www.youtube.com/watch?v=-2BvIBX5TA0)
