# 다중회귀분석 — 여러 변수를 함께

```{raw} html
<div class="hero-a hero-cover">

<p class="hero-eyebrow"><span class="hero-ai">AI</span> 데이터 분석</p>
<p class="hero-title" aria-hidden="true">다중회귀분석<br><em>여러 변수를 함께</em></p>
<img class="hero-icon dark-light" src="../_static/hero-multiple-regression.png" alt="">
</div>
```

서울 25개 구 아파트 실거래가로 면적, 층, 연식, 구와 가격의 관계를 함께 분석한다. AI가 만든 1쪽 보고서를 따라 "다른 조건이 같다면"의 뜻, 더미 변수, 상호작용, 제곱항을 차례로 본다.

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

- [1\. 보고서 — 서울 아파트 값은 무엇으로 정해지나](https://www.youtube.com/watch?v=UgiMfGEWMn0)
- [2\. 다른 조건이 같다면 — 다중회귀분석의 계수](https://www.youtube.com/watch?v=TzSjcSzsg-g)
- [3\. 숫자가 아닌 변수 — 더미 변수](https://www.youtube.com/watch?v=lP6sDgChJhw)
- [4\. 효과가 집단마다 다를 때 — 상호작용](https://www.youtube.com/watch?v=T9za7WZ0HDQ)
- [5\. 직선으로 부족할 때 — 제곱항](https://www.youtube.com/watch?v=pvH9PuPZW7A)
- [직접 해 보기(프롬프트와 파이썬 노트북)](https://www.youtube.com/watch?v=tHQf9ZuVAo4)
