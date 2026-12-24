# 설문으로 측정하기 — 문항 여러 개로 개념 하나를

```{raw} html
<div class="hero-a hero-cover">

<p class="hero-eyebrow"><span class="hero-ai">AI</span> 데이터 분석</p>
<p class="hero-title" aria-hidden="true">설문으로 측정하기<br><em>문항 여러 개로 개념 하나를</em></p>
<img class="hero-icon dark-light" src="../_static/hero-survey-measurement.png" alt="">
</div>
```

온라인 성격 검사에 답한 19,718명의 데이터로 문항 50개가 다섯 가지 성격을 일관되게 측정하는지 분석한다. 척도와 역문항, 크론바흐 α, 요인분석, 감쇠와 공통방법편향을 차례로 본다.

## 이 장을 읽는 법

이 장은 AI가 만든 1쪽 보고서에서 출발한다. 첫 절에서 보고서 전체를 훑고, 이어지는 네 절에서 보고서의 줄을 하나씩 살펴본다. 장 끝의 "직접 해 보기"에서는 같은 보고서를 자기 데이터로 받아 내는 프롬프트와, 이 장의 계산을 파이썬으로 따라 하는 노트북을 다룬다.

## 데이터

Open Psychometrics Project가 공개한 성격 검사 원데이터(BIG5.zip — IPIP 50문항, 5점 척도, 2012년 무렵 수집, 응답자 19,719명). 재배포를 허락하는 이용 조건이 없어 이 책은 데이터를 다시 배포하지 않는다. 데이터는 원 사이트의 원데이터 목록(<https://openpsychometrics.org/_rawdata/>)에 있고, "직접 해 보기"의 노트북은 그곳에서 바로 읽어 들인다.

## 강의영상

- [1\. 보고서 — 성격 검사 50문항은 다섯 성격을 일관되게 측정하나](https://www.youtube.com/watch?v=B2Jet2J5FV8)
- [2\. 문항 여러 개로 개념 하나를 — 척도와 역문항](https://www.youtube.com/watch?v=XjQfAjqOXlA)
- [3\. 함께 움직이는가 — 크론바흐 $\alpha$와 문항 수](https://www.youtube.com/watch?v=OnmZnGwLm_s)
- [4\. 알려 주지 않아도 성격별로 묶이나 — 요인분석](https://www.youtube.com/watch?v=bufXceCCrYg)
- [5\. 관계가 약하게도, 강하게도 보인다 — 감쇠와 공통방법편향](https://www.youtube.com/watch?v=AMAUR1FGH0s)
- [직접 해 보기(프롬프트와 파이썬 노트북)](https://www.youtube.com/watch?v=Sv1X9koAcYA)
