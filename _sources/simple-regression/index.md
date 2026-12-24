# 단순회귀분석 — 직선 하나로 관계 읽기

```{raw} html
<div class="hero-a hero-cover">

<p class="hero-eyebrow"><span class="hero-ai">AI</span> 데이터 분석</p>
<p class="hero-title" aria-hidden="true">단순회귀분석<br><em>직선 하나로 관계 읽기</em></p>
<img class="hero-icon dark-light" src="../_static/hero-simple-regression.png" alt="">
</div>
```

노원구 아파트 실거래가로 면적과 가격의 관계를 분석한다. AI가 만든 1쪽 보고서의 모든 줄(기울기, 표준오차, 신뢰구간, 𝑝값, 𝑅², 로그)을 차례로 본다.

## 이 장을 읽는 법

이 장은 AI가 만든 1쪽 보고서에서 출발한다. 첫 절에서 보고서 전체를 훑고, 이어지는 네 절에서 보고서의 줄을 하나씩 살펴본다. 장 끝의 "직접 해 보기"에서는 같은 보고서를 자기 데이터로 받아 내는 프롬프트와, 이 장의 계산을 파이썬으로 따라 하는 노트북을 다룬다.

## 데이터

국토교통부 실거래가 공개시스템의 서울 아파트 매매 1년치(계약일 2025년 10월 ~ 2026년 10월). {download}`CSV 내려받기 <../data/seoul-apt-sales-2025-10-2026-10.csv>`

:::{admonition} 데이터 출처와 이용 안내
:class: note
출처: 국토교통부 실거래가 공개시스템(<https://rt.molit.go.kr>), 서울 아파트 매매, 계약일 2025년 10월 ~ 2026년 10월, 2026년 10월 7일 추출. 공개시스템의 "조건별 자료제공" 화면에서 사람이 직접 내려받은 파일이다.
이 데이터는 법적 효력이 없는 참고용이며 계약일 기준이라, 신고일 기준으로 집계되는 공식통계(한국부동산원 R-ONE의 부동산거래현황)와 다를 수 있다. 신고 정보가 바뀌거나 해제되면 같은 기간을 다시 받아도 건수가 달라질 수 있다. 이 책은 교육 목적으로 원데이터를 그대로 함께 제공한다.
:::

## 강의영상

- [1\. 보고서 — 노원구에서 1㎡는 얼마인가](https://www.youtube.com/watch?v=d3FlH7kHDGg)
- [2\. 직선은 어떻게 정해지나 — 잔차와 최소제곱](https://www.youtube.com/watch?v=JOC4HLk1q48)
- [3\. 이 기울기를 믿어도 되나 — 표준오차, 신뢰구간, $p$값](https://www.youtube.com/watch?v=XMpkoIUgKfU)
- [4\. 얼마나 설명하나 — $R^2$과 잔차](https://www.youtube.com/watch?v=P5r0eURx5xM)
- [5\. 로그로 읽는 가격 — 탄력성과 % 해석](https://www.youtube.com/watch?v=6n4WtDkjNs4)
- [직접 해 보기(프롬프트와 파이썬 노트북)](https://www.youtube.com/watch?v=tMx-xAU3rEQ)
