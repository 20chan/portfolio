# 이영찬's CV

- Email: [2@0chan.dev](mailto:2@0chan.dev)
- Location: Seoul
- Website: [blog.20chan.dev](https://blog.20chan.dev/)
- GitHub: [20chan](https://github.com/20chan)


# About Me

시니어 백엔드 엔지니어이자, 인프라/웹/게임/devrel 풀스택을 겸합니다.
팀이 중요한 일에 집중할 수 있게 기술적인 문제의 해결과 업무 효율을 올리는 신뢰받는 엔지니어로써 2018년부터 다양하고 깊은 경험을 쌓고 있습니다.


바닥부터 엔드 투 엔드 시스템을 만들어서 사용하는 것을 즐깁니다. 커뮤니케이션, 문서화, 프로덕션화, 모니터링의 프로세스에 능숙하며,
넓은 도메인과 새로운 기술에 빠르고 깊이 있게 적응하는 강점이 있습니다.


# Experience

## 5minlab, 시니어 백엔드 엔지니어, 팀 테크 리드

- 2025/01 – present
- MMORPG용 틱베이스 스탠드얼론 RPC 데디 서버 프레임워크 개발
- grafana stack, 클라이언트 커스텀 로그 덤프 업로드 시스템 등의 인하우스 observability 파이프라인 구축
- 인하우스 incremental 빌드 배포 시스템 구축: [5minlab/velopack](https://github.com/5minlab/velopack)
- 인하우스 커스텀 github action ci 시스템 구축
- 라이브 서비스의 게임 인증 우회, 인게임 RPC authority 취약점 발견 및 패치
- 닌텐도 스위치, Xbox, PS4 콘솔 포팅 과정에서 NPLN 멀티플레이 및 매치메이킹, 크로스 세이브 모듈 개발

## Thingsflow, 시니어 백엔드 엔지니어

- 2024/05 – 2024/11
- CRM 캠페인 전환율 상승을 위한 Braze Liquid Template, connected contents로 개인화 푸시 시스템 구축
- AI 챗봇 정기 구독 결제 시스템 개발
- 추천/피드 알고리즘의 시각화 및 디버깅 툴을 개발하여 개발/CS 업무 파이프라인 개선

## 5minlab, 백엔드 엔지니어 / 팀 테크 리드

- 2018/10 – 2023/09
- 구독 결제, 상점, 개인화 패키지, 클랜, 신고, 보상 등 주요 시스템 설계 및 개발
- 서버리스 아웃게임 서버의 마스터데이터를 RDB에서 Redis 캐싱으로 무점검 배포 구현과 모든 API 성능 개선
- Elasticsearch 기반 매치메이킹 결과 분석 툴 개발, 기존 휘발성 로그를 장기 보관 및 분석할 수 있게 개선
- Sentry/Elasticsearch 기반 API 성능 모니터링 및 트래킹, Lock contention에 의한 slow query 개선
- DAU 1K+의 Clickhouse 기반 인게임 캐릭터 지표 사이트 개발, 런칭

# Projects

## retsuko

- 2025/02 – present
- ASP.NET Core, Next.js, Redis, duckdb, UDS gRPC 기반 풀스택 아키텍쳐 설계 및 개발
- 분리된 실시간 데이터 콜렉팅 서버와 알고리즘 서버를 grpc와 unix domain socket IPC로 연결하여 성능 극대화
- healthchecks.io, discord 연동과 OpenTelemetry와 signoz로 높은 observability 구축
- downtime 없이 실시간 개발 가능한 prod/dev 서버 분리 아키텍쳐로 10+개월간 무중단 서비스 운영
- 오픈소스로 공개 ([github](https://github.com/retsuko-trader/retsuko-backend))

## homelab

- 2019/10 – present
- [0chan.dev](https://0chan.dev), [blog.0chan.dev](https://blog.0chan.dev), [legeno.gg](https://github.com/20chan/legeno.gg) 등의 퍼블릭/프라이빗 서비스 운영
- nginx, caddy, oidc provider, grafana, exporters, concourse ci, langfuse, umami, immich, ntfy 등의 인프라와 서비스 구축, 유지보수

## [프로젝트 전체 목록](https://github.com/20chan/portfolio)


