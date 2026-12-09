# Backend Engineer

### 덮어두기보다 파고드는 쪽이 재미있습니다

증상만 막으면 같은 문제가 다른 얼굴로 다시 돌아옵니다. <br />
그래서 왜 그렇게 됐는지가 나올 때까지 붙잡는 편입니다. <br />
답을 찾고 나면 그 언저리에 있던 것들이 같이 딸려 오는데, 결국 그게 남더라고요.

### 불편하고 반복되는 일은 AI에게 넘깁니다

사람이 매번 손으로 하던 일을 자동으로 돌리는 데 관심이 많습니다. <br />
다만 잘 시키려면 그 일을 제가 먼저 정확히 알아야 합니다. <br />
어디까지 맡기고 어디서 사람이 확인해야 하는지, 그 선을 찾는 게 요즘 하는 일입니다.

### 떠오른 아이디어는 일단 만들어 봅니다

만들어 보기 전에는 그게 쓸모 있는지 알기 어렵다고 생각합니다.
필요한 게 생기면 대체로 직접 짜보는 편이고, 쓰다 보면 처음 생각과 다른 게 남기도 합니다.

## 요즘 만드는 것

### 이대리 · [personal_agents](https://github.com/JSL107/personal_agents)

반복되는 개인 업무를 Slack에서 맡길 수 있도록 만든 멀티 에이전트 봇입니다.

- Slack 멘션과 명령어, GitHub 웹훅, 정기 실행을 하나의 백엔드로 연결했습니다.
- 과거 작업을 pgvector로 검색해 다음 작업의 맥락으로 활용합니다.
- 외부 시스템에 반영하는 작업에는 Slack 승인 단계를 둡니다.

**설계하면서 고민한 것**

- AI 리뷰의 머지 필수 지적을 PR 시점 코드로 재검토하고, 근거 있는 반증만 제외합니다. [리뷰 검증 코드](https://github.com/JSL107/personal_agents/blob/main/src/agent/code-reviewer/application/review-pull-request.usecase.ts)
- 승인 작업의 중복 실행을 막고 처리 단계를 기록해, 중단된 반영을 이어갈 수 있도록 했습니다. [승인 흐름 코드](https://github.com/JSL107/personal_agents/blob/main/src/preview-gate/application/apply-preview.usecase.ts)

## Stack

- **서버:** TypeScript · NestJS
- **데이터:** PostgreSQL · Prisma · Redis
- **인프라:** Docker · GitHub Actions

## Activity

<img src="./metrics.svg" width="480" alt="GitHub 활동 통계" />

<img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=JSL107&theme=react-dark&hide_border=true&area=true" width="100%" alt="최근 GitHub 기여 그래프" />

## 연락처와 기록

[이메일](mailto:juneseok81@gmail.com) · [개발 블로그](https://jsl107.github.io/)
