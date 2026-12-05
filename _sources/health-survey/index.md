# 횡단면 분석 — 학력과 혈압

```{raw} html
<div class="hero-a">
<div class="hero-ghost" aria-hidden="true">횡단면</div>
<p class="hero-eyebrow"><span class="hero-ai">AI</span> 데이터 분석</p>
<p class="hero-title" aria-hidden="true">학력과<br><em>혈압</em></p>
<img class="hero-icon dark-light" src="../_static/hero-health-survey.png" alt="">
</div>
```

국민건강영양조사 2024로 학력과 수축기 혈압의 관계를 분석한다. 가중치와 표본설계, "다른 조건이 같다면", 빠진 변수와 상호작용, 혈압약과 역인과, 측정과 데이터의 범위를 차례로 본다.

## 이 장을 읽는 법

이 장은 AI가 만든 1쪽 보고서에서 출발한다. 첫 절에서 보고서 전체를 훑고, 이어지는 다섯 절에서 보고서의 줄을 하나씩 살펴본다. 장 끝의 "직접 해 보기"에서는 데이터를 AI에게 보여 주지 않고 분석 코드를 받는 프롬프트와, 이 장의 계산을 내 컴퓨터에서 파이썬으로 따라 하는 노트북을 다룬다.

## 데이터

질병관리청 국민건강영양조사 2024년 기본DB. 이 데이터는 국민건강영양조사 사이트에서 이용자 등록과 이행서약을 거쳐 각자 내려받아야 하며, 이 책은 데이터를 다시 배포하지 않는다. 받는 법과 데이터를 AI에게 보여 주지 않고 분석하는 법은 "직접 해 보기"에 적었다.

## 강의영상

- [1\. 보고서 — 학력이 높을수록 혈압이 낮을까](https://www.youtube.com/watch?v=o648EPGXoTQ)
- [2\. 표본이 모집단을 닮게 — 가중치와 표본설계](https://www.youtube.com/watch?v=DROOeKNJUIg)
- [3\. 다른 조건이 같다면 — 계수는 무엇을 비교하나](https://www.youtube.com/watch?v=FZmHz663jWI)
- [4\. 회귀식 밖에 남은 것 — 설명력, 빠진 변수, 남녀의 차이](https://www.youtube.com/watch?v=2yOaXbSyRRY)
- [5\. 약 먹고 잰 혈압 — 표본을 정하는 판단과 거꾸로 된 순서](https://www.youtube.com/watch?v=IaqynbdGLxA)
- [6\. 횡단면이 말해 주지 않는 것 — 측정과 데이터의 범위](https://www.youtube.com/watch?v=drongl0ollI)
- [직접 해 보기(프롬프트와 파이썬 노트북)](https://www.youtube.com/watch?v=ldhJNlGMuaE)
