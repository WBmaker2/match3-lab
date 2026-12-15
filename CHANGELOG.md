# 변경 이력 (CHANGELOG)

## v0.1.0 — 2026-12-15 (Phase 0 워밍업 완료)

### 추가
- Kenney Starter Kit Match-3 1.0.0 템플릿으로 `match3-lab` 연습 프로젝트 구성
- `_original/`에 원본 zip 6개 보관 (Starter Kit, Spark, Label Up, Juice, Trail, PulseLite)
- 기준 해상도 1280×720, `canvas_items` + `expand` 설정
- Godot 4.8 실행 확인 및 작업 기록 문서
- `scripts/main.gd` 매치 처리 지점에 확인용 `print("match!")` 추가
- Saltmire Spark 1.0.0 설치 및 `Spark` 자동 로드 등록
- 타일 제거 시 `Spark.at(piece, "explode")` 파티클 버스트 연결
- GodotX Label Up 2.0.0 설치 및 `GodotxLabelUp` 자동 로드 등록
- 터진 타일 위치에 금색 `GOLD` 스타일 `+10` 플로팅 텍스트 연결
- Saltmire Juice 1.0.0 설치 및 `Juice` 자동 로드 등록
- `Camera2D` 추가 및 창 크기에 맞춘 중앙 정렬
- 매치 규모별 손맛 연출: 작은 매치는 약한 흔들림, 4개 이상 매치는 강한 흔들림 + 0.08초 히트스톱 + 타일 플래시
- Saltmire Trail 1.0.0 설치 및 `Trail` 자동 로드 등록
- 보충 시 새로 떨어지는 모든 타일에 짧은 민트색 잔상 적용 (동시에 떨어지는 타일도 각각 표시)
- PulseLite UI Sounds 1.2.1 설치 및 `PulseLiteUI` 자동 로드 등록
- 화면 왼쪽 위 **다시 시작** 버튼 추가, 버튼 호버·클릭 소리 자동 연결
- 4매치 보상 순간에 `coin_pickup` 효과음 재생
- 사용 에셋 라이선스·출처를 `CREDITS.md`에 정리
- GL Compatibility 렌더러로 전환, Web(스레드 없음) 익스포트 프리셋 추가
- `tools/build_web.py` 웹 빌드 스크립트 추가 (에디터 전용 도구 제외, 한글 글꼴 서브셋 포함)
- Noto Sans KR 글꼴 추가 및 `다시 시작` 버튼 한글 표시 수정
- 넓은 화면에서 배경이 화면 전체를 채우도록 수정
- `build/web/` 웹 빌드 생성 및 브라우저 동작 확인 (`index.pck` 948KB, 전체 31.81MB·gzip 약 10.02MB)

### 문서
- `README.md`에 실행·빌드 방법, 붙인 에셋 표, before/after 세 줄 메모, Phase 0 성공 기준 체크리스트 정리
- `CREDITS.md`에 사용 에셋 7종의 라이선스·출처·AI 고지·PulseLite CC BY 4.0 문구 최종 확인
- Phase 0 워밍업 게이트 8개 항목 모두 통과

### 배포
- `tools/deploy_pages.sh` 추가 — 클린 웹 빌드 후 `gh-pages` 브랜치로 배포
- GitHub 공개 저장소 `WBmaker2/match3-lab` 생성, `main` 브랜치 푸시
- GitHub Pages 배포: https://wbmaker2.github.io/match3-lab/
- README의 로컬 상대 경로 링크(`../fraction-gems`)를 GitHub에서 깨지지 않도록 일반 텍스트로 정리
