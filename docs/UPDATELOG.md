# 업데이트 내역 — match3-lab

## 2026-12-15

- Phase 0 Step W0: Kenney **Starter Kit Match-3** 템플릿(1.0.0)을 내려받아 연습용 `match3-lab` 프로젝트를 만들었다.
- 원본 zip은 `_original/`에 보관하고, Godot 4.8에서 프로젝트를 열어 기본 매치-3 보드가 실행되는 것을 확인했다.
- 1280×720 기준 해상도와 `canvas_items` + `expand` 화면 설정을 추가했다.
- Godot 작업 연결 도구를 붙여 실행·화면 확인·입력 테스트를 자동으로 할 수 있게 했다.
- Phase 0 Step W1: `scripts/main.gd`의 매치 처리 함수 `process_board_state()`를 찾고, 매치가 처리될 때마다 `match!`가 출력되도록 확인용 한 줄을 추가했다. 실행 로그에서 `match!`가 찍히는 것을 확인했다.
- Phase 0 Step W2: **Saltmire Spark** 1.0.0을 설치하고 플러그인을 켜 `Spark` 자동 로드가 등록되게 했다. 타일이 터지는 반복문에서 `Spark.at(piece, "explode")`를 호출하도록 연결했고, 실행 중 파티클이 터지는 것과 `Spark` 풀에 버스트가 생성되는 것을 확인했다.
- Phase 0 Step W3: **GodotX Label Up** 2.0.0을 설치하고 `GodotxLabelUp` 자동 로드를 등록했다. 터진 타일마다 금색 `GOLD` 스타일로 `+10`이 떠오르도록 연결했고, 실제 실행에서 활성 라벨 3개와 화면의 `+10` 표시를 확인했다.
- Phase 0 Step W4: **Saltmire Juice** 1.0.0을 설치하고 `Juice` 자동 로드를 등록했다. 화면 흔들림을 위해 `Camera2D`를 장면에 추가하고 창 크기에 맞춰 중앙에 두도록 했다. 작은 매치는 약한 흔들림(`0.16`), 4개 이상 매치는 강한 흔들림(`0.6`) + 0.08초 히트스톱 + 타일 플래시가 나오게 연결했고, 실행 중 시간 정지·흔들림 상태·플래시 타일 4개를 확인했다.
- Phase 0 Step W5(선택): **Saltmire Trail** 1.0.0을 설치하고 `Trail` 자동 로드를 등록했다. 보충 때 **새로 떨어지는 모든 타일**에 민트색 짧은 잔상을 붙이도록 했다. (처음에는 한 물결당 첫 타일 하나에만 붙였으나, 가로 3매치처럼 여러 타일이 동시에 떨어질 때 왼쪽 타일만 잔상이 생기는 문제를 고쳐 모두 표시되게 했다.) 실행 중 추적 타일 3개·잔상 고스트 9개 생성과 0.45초 뒤 자동 분리, 잔상 소멸을 확인했다.
- Phase 0 Step W6: **PulseLite UI Sounds** 1.2.1을 설치하고 `PulseLiteUI` 자동 로드를 등록했다. 화면 왼쪽 위에 **다시 시작** 버튼을 추가해 버튼 클릭·호버 소리를 자동 연결했고, 4매치 보상 순간에 `coin_pickup` 소리가 나오게 했다. 버튼 클릭 시 `button_click` 재생과 게임 재시작, 4매치 시 `coin_pickup` 재생을 확인했다. `CREDITS.md`에 사용 에셋 라이선스와 PulseLite CC BY 4.0 출처를 기록했다.
- Phase 0 Step W7: 웹(WebGL2, 스레드 없음) 내보내기를 추가했다. 렌더러를 **GL Compatibility**로 바꾸고 `export_presets.cfg`의 Web 프리셋과 `tools/build_web.py`를 만들었다. 브라우저 확인 중 발견한 두 가지 문제도 고쳤다: (1) 웹에서 `다시 시작` 버튼 한글이 네모로 깨지던 문제 → Noto Sans KR 글꼴을 넣고 빌드 때 게임에 쓰인 글자만 추리는 서브셋(약 122KB)으로 포함, (2) 넓은 화면에서 배경 오른쪽이 비던 문제 → 배경을 현재 화면 크기에 맞춰 늘리도록 수정. 최종 빌드는 `build/web/`에 생성됐고(PCK 948KB, 전체 31.8MB·gzip 약 10MB), 브라우저에서 한글 버튼·다시 시작·타일 드래그 매치·`+10`·파티클·잔상이 동작하는 것을 확인했다.
- Phase 0 Step W8(게이트): before/after 세 줄 메모와 실행·빌드 방법을 `README.md`에 정리하고, `CREDITS.md`에 사용 에셋 7종과 출처·라이선스·AI 고지·CC BY 4.0 문구를 최종 확인했다. 워밍업 성공 기준 8개를 모두 통과해 Phase 0을 마쳤다.
- GitHub Pages 배포: `tools/deploy_pages.sh`를 추가하고 완성된 워밍업 게임을 GitHub 저장소 `WBmaker2/match3-lab`에 올렸다. `main` 브랜치에 소스·문서를, `gh-pages` 브랜치에 웹 빌드 결과를 배포했으며 배포 주소는 https://wbmaker2.github.io/match3-lab/ 이다. 이 게임은 이후 분수 게임(`fraction-gems`) 작업과 별도로 그대로 보존한다. README 첫 줄의 로컬 상대 경로 링크는 GitHub에서 깨지지 않도록 일반 텍스트로 고쳤다.
