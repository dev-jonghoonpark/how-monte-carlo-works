# How Monte Carlo Works

**몬테카를로 근사 — 계산하는 대신 뽑아서 평균 내기.** 계산할 수 없는 평균(기댓값)을 무작위로 뽑은 표본의 평균으로 대신하는 방법을 브라우저에서 직접 돌려 보며 배우는 인터랙티브 교육 자료입니다. 미니배치 SGD, 벤치마크 점수, VAE, 확산 모델, 정책 기울기, 바둑 AI의 롤아웃이 모두 이 근사를 씁니다. 다트로 원주율을 재는 데서 시작해 오차가 1/√N으로만 줄어드는 이유, 그런데도 고차원에서 이 방법을 쓰는 이유, 잘 안 되는 경우까지 다룹니다.

🔗 **[데모 바로가기](https://dev-jonghoonpark.github.io/how-monte-carlo-works/)**

## 다루는 내용

1. **계산할 수 없는 평균** · 기댓값이 왜 자주 계산 불가능한가. 울람의 솔리테어
2. **뽑아서 평균 내기** · 다트로 π 재기
3. **오차는 1/√N** · 같은 실험을 100번씩 되풀이해 로그-로그 직선 확인하기. 불편성, 표준오차, 95% 범위
4. **차원이 늘어도 식은 그대로** · d차원 공의 부피를 같은 점 수의 격자와 무작위 표본으로 겨루기
5. **σ가 크면** · 드문 사건의 확률과 중요도 표본추출. 제안분포를 잘못 고르면 더 나빠지는 것까지
6. **KL 발산도 기댓값이다** · q에서 뽑아 log q − log p를 평균하기. 닫힌 식과 비교, 음수가 나오는 표본, 방향이 뽑는 쪽을 정하는 이유
7. **AI 안의 몬테카를로 근사** · SGD·KL 벌점·VAE·확산 모델·정책 기울기·다수결 대응표, 벤치마크 점수의 오차 범위 계산기
8. **몬테카를로 롤아웃과의 관계** · 롤아웃은 표본 = 대국 한 판, 값 = 승패로 둔 몬테카를로 근사. 틱택토에서 롤아웃 평균이 미니맥스 값이 아니라 무작위 대국의 기댓값으로 수렴하는 것을 전수 계산과 비교
9. **한 장 정리**와 **퀴즈** 8문항

롤아웃 자체(분산과 편향, 수 고르기, AlphaGo Zero가 뺀 이유)는 [몬테카를로 롤아웃](https://dev-jonghoonpark.github.io/how-alphago-zero-works/rollout.html)에서 다룹니다.

## 참고

- Metropolis & Ulam (1949), *The Monte Carlo Method* — [doi:10.1080/01621459.1949.10483310](https://doi.org/10.1080/01621459.1949.10483310)
- Eckhardt (1987), *Stan Ulam, John von Neumann, and the Monte Carlo Method*, Los Alamos Science 15
- Owen (2013), *Monte Carlo theory, methods and examples* — [artowen.su.domains/mc](https://artowen.su.domains/mc/)
- Kingma & Welling (2014), *Auto-Encoding Variational Bayes* — [arXiv:1312.6114](https://arxiv.org/abs/1312.6114)
- Ho, Jain & Abbeel (2020), *Denoising Diffusion Probabilistic Models* — [arXiv:2006.11239](https://arxiv.org/abs/2006.11239)
- Silver 외 (2016), *Mastering the game of Go with deep neural networks and tree search* — [doi:10.1038/nature16961](https://doi.org/10.1038/nature16961)
- Silver 외 (2017), *Mastering the game of Go without human knowledge* — [doi:10.1038/nature24270](https://doi.org/10.1038/nature24270)

[how-ai-works](https://github.com/dev-jonghoonpark/how-ai-works) 시리즈의 일부입니다.
