---
layout: article
show_title: false
article_header: false
title: Research
lang: ko
permalink: /research/
key: research
description: "모델 압축, 멀티모달·그래프 표현학습, 대규모 유사도 검색, 병렬·분산 그래프 마이닝을 연구합니다."
---

<link rel="stylesheet" href="{{ "/assets/css/research.css" | relative_url }}">

<div id="research-content">
    <section class="vision" aria-labelledby="vision-heading">
      <h1 id="vision-heading"><span>데이터를 더 잘 이해하고,</span><span>더 적은 자원으로 활용합니다.</span></h1>
      <p>데이터마이닝 연구실은 복잡한 데이터에서 의미를 찾고, 이를 효율적으로 활용하는 기술을 연구합니다. 모델 압축, 표현학습, 유사도 검색, 병렬·분산 처리를 연결하여 데이터를 어떻게 표현하고, 찾고, 처리할 것인지 함께 고민합니다.</p>
    </section>
    <section class="research-area" id="efficient-ai" aria-labelledby="efficient-ai-title">
      <div class="area-title"><span class="number">01</span><h2 class="area-name" id="efficient-ai-title" lang="en">Efficient AI &amp;<br>Model Compression</h2><p>효율적인 AI와 모델 압축</p></div>
      <div>
        <h3 class="question">큰 AI 모델을 더 적은 메모리로 활용할 수 있을까요?</h3>
        <p class="description">학습된 모델을 적은 비트로 표현하면서 정확도 저하를 줄이는 양자화 기법을 연구합니다. 압축 과정에서 모델의 정보를 보존하고, 정확도와 메모리 사용량을 함께 고려하는 알고리즘을 개발합니다.</p>
        <div class="papers"><h4>대표 연구</h4><ul><li><a class="paper-name" href="https://doi.org/10.1145/3799682.3841056" aria-label="EPTQ 논문">EPTQ ↗</a><span class="venue">CIKM 2026</span></li></ul></div>
      </div>
    </section>
    <section class="research-area" id="representation" aria-labelledby="representation-title">
      <div class="area-title"><span class="number">02</span><h2 class="area-name" id="representation-title" lang="en">Multimodal &amp; Graph Representation Learning</h2><p>멀티모달·그래프 표현학습</p></div>
      <div>
        <h3 class="question">영상, 텍스트, 그래프에 담긴 서로 다른 정보를 어떻게 연결할까요?</h3>
        <p class="description">여러 형태의 데이터가 가진 의미와 구조를 함께 반영하는 표현을 학습합니다. 기상위성 영상과 기상 문서, 분자 구조와 텍스트를 연결하여 검색과 예측에 유용한 정보를 추출합니다.</p>
        <div class="papers"><h4>대표 연구</h4><ul><li><a class="paper-name" href="https://doi.org/10.1145/3799682.3841121" aria-label="S3-Prompt 논문">S3-Prompt ↗</a><span class="venue">CIKM 2026</span></li><li><a class="paper-name" href="https://ieeexplore.ieee.org/document/11558279" aria-label="COSMO 논문">COSMO ↗</a><span class="venue">IEEE Access 2026</span></li></ul></div>
      </div>
    </section>
    <section class="research-area" id="similarity-search" aria-labelledby="similarity-title">
      <div class="area-title"><span class="number">03</span><h2 class="area-name" id="similarity-title" lang="en">Scalable<br>Similarity Search</h2><p>대규모 유사도 검색</p></div>
      <div>
        <h3 class="question">방대한 데이터에서 원하는 조건에 맞는 유사 사례를 빠르게 찾을 수 있을까요?</h3>
        <p class="description">데이터를 비교하기 위한 표현부터 빠른 탐색을 위한 색인까지, 검색 과정 전반을 연구합니다. 시간·속성 조건을 반영하는 벡터 검색과 관심 영역·시간적 변화를 고려하는 위성영상 검색을 다룹니다.</p>
        <div class="papers"><h4>대표 연구</h4><ul><li><a class="paper-name" href="https://dl.acm.org/doi/pdf/10.1145/3789265" aria-label="MBI 논문">MBI ↗</a><span class="venue">TKDD 2026</span></li><li><a class="paper-name" href="https://doi.org/10.1109/ACCESS.2026.3755103" aria-label="RaP-Weather 논문">RaP-Weather ↗</a><span class="venue">IEEE Access 2026</span></li><li><a class="paper-name" href="https://doi.org/10.1109/ACCESS.2026.3733715" aria-label="FRAME 논문">FRAME ↗</a><span class="venue">IEEE Access 2026</span></li><li><a class="paper-name" href="https://dl.acm.org/doi/pdf/10.1145/3711896.3737263" aria-label="SkySearch 논문">SkySearch ↗</a><span class="venue">KDD 2025</span></li></ul></div>
      </div>
    </section>
    <section class="research-area" id="graph-mining" aria-labelledby="graph-title">
      <div class="area-title"><span class="number">04</span><h2 class="area-name" id="graph-title" lang="en">Parallel &amp; Distributed Graph Mining</h2><p>병렬·분산 그래프 마이닝</p></div>
      <div>
        <h3 class="question">거대한 그래프를 여러 계산 자원으로 나누어 효율적으로 분석할 수 있을까요?</h3>
        <p class="description">그래프의 연결 구조와 패턴을 찾는 병렬·분산 알고리즘을 개발합니다. 계산 자원 사이의 작업량 불균형과 데이터 이동 비용을 줄여 대규모 그래프를 효율적으로 처리하는 방법을 연구합니다.</p>
        <div class="papers"><h4>대표 연구</h4><ul><li><a class="paper-name" href="https://kmudmlab.github.io/assets/papers/ICDE24_cekim.pdf" aria-label="BTS 논문">BTS ↗</a><span class="venue">ICDE 2024</span></li><li class="long"><a class="paper-name" href="https://dl.acm.org/doi/abs/10.1145/3580305.3599327" aria-label="Distributed k-NN Graph Construction 논문">Distributed k-NN Graph Construction ↗</a><span class="venue">KDD 2023</span></li><li><a class="paper-name" href="https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0277527" aria-label="UniCon 논문">UniCon ↗</a><span class="venue">PLOS ONE 2022</span></li></ul></div>
      </div>
    </section>
    <div class="closing"><p>연구실의 전체 논문 목록을 확인해 보세요.</p><a href="{{ '/publications/' | relative_url }}">All Publications <span aria-hidden="true">→</span></a></div>
</div>
