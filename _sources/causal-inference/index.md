# 인과 추론 — 공정한 비교를 찾아서

```{raw} html
<div class="hero-a">
<div class="hero-ghost" aria-hidden="true">인과</div>
<p class="hero-eyebrow"><span class="hero-ai">AI</span> 데이터 분석</p>
<p class="hero-title" aria-hidden="true">공정한 비교를<br><em>찾아서</em></p>
<img class="hero-icon dark-light" src="../_static/hero-causal-inference.png" alt="">
</div>
```

NSW 일자리 제공 프로그램 데이터로 프로그램이 소득을 올렸는지 분석한다. 실험의 답과 관찰 데이터의 비교를 나란히 놓고, 인과 효과, 교란, 조건을 맞춘 비교, 나쁜 통제, 실험이 없을 때의 설계를 차례로 본다.

## 이 장을 읽는 법

이 장은 AI가 만든 1쪽 보고서에서 출발한다. 첫 절에서 보고서 전체를 훑고, 이어지는 다섯 절에서 보고서의 줄을 하나씩 살펴본다. 장 끝의 "직접 해 보기"에서는 같은 보고서를 자기 데이터로 받아 내는 프롬프트와, 이 장의 계산을 파이썬으로 따라 하는 노트북을 다룬다.

## 데이터

데헤이아·와바(Dehejia·Wahba, 1999)가 정리한 랄론드(LaLonde, 1986)의 NSW 데이터. 남성 참가자 185명, 실험 대조군 260명, 일반 인구 표본(CPS) 15,992명이고 소득은 1982년 달러다. 재배포 조건이 밝혀져 있지 않아 이 책은 데이터를 다시 배포하지 않는다. 데이터는 데헤이아의 사이트(<https://users.nber.org/~rdehejia/data/>)에 있고, "직접 해 보기"의 노트북은 그곳에서 바로 읽어 들인다.

## 강의영상

- [1\. 보고서 — 일자리 제공 프로그램은 소득을 올렸나](https://www.youtube.com/watch?v=rbSdb_t5neA)
- [2\. 같은 사람의 두 가지 미래 — 인과 효과와 실험](https://www.youtube.com/watch?v=8gctvOTLOdE)
- [3\. 엉뚱한 비교 상대 — 교란](https://www.youtube.com/watch?v=v2KWwF9YWlg)
- [4\. 조건을 맞추면 — 통제의 계단](https://www.youtube.com/watch?v=qDgF3l7J1KY)
- [5\. 넣으면 안 되는 변수 — 매개, 총효과, 나쁜 통제](https://www.youtube.com/watch?v=TlS09UpEWwU)
- [6\. 실험이 없을 때 — 설계의 지도](https://www.youtube.com/watch?v=PPaUN1h6lJk)
- [직접 해 보기(프롬프트와 파이썬 노트북)](https://www.youtube.com/watch?v=bbH1qFjZDaw)
