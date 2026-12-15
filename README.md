# match3-lab — 분수 젬 마스터 Phase 0 워밍업

[분수 젬 마스터 (fraction-gems)](../fraction-gems) 본 프로젝트를 시작하기 전에, Kenney **Starter Kit Match-3** 템플릿 위에 기본 스택 에셋을 하나씩 얹어 보는 연습 프로젝트입니다.

- **웹에서 바로 플레이:** https://wbmaker2.github.io/match3-lab/
- **소스 저장소:** https://github.com/WBmaker2/match3-lab
- 엔진: Godot 4.8 stable · GDScript · **GL Compatibility** · 웹(WebGL2, 스레드 없음)
- 화면: 1280×720 기준, `canvas_items` + `expand`
- 언어: 한국어 UI (`다시 시작` 버튼)

## 실행 방법

### Godot 에디터에서 실행

Godot 4.8에서 이 폴더의 `project.godot`을 열고 `F5`를 누릅니다.

```bash
"/Volumes/ External Drive 256G/Download-Ex/Godot.app/Contents/MacOS/Godot" --editor --path "/Volumes/ External Drive 256G/Dev2/godot/match3-lab"
```

### 웹 빌드 만들기

```bash
cd "/Volumes/ External Drive 256G/Dev2/godot/match3-lab"
python3 tools/build_web.py
```

빌드 결과는 `build/web/`에 생성됩니다. 로컬에서 열어 보려면:

```bash
cd build/web
python3 -m http.server 8765 --bind 127.0.0.1
# 브라우저에서 http://127.0.0.1:8765/index.html 열기
```

> `tools/build_web.py`는 에디터 전용 도구(Godot AI 등)와 원본 zip·문서를 빌드에서 제외하고, 게임에 쓰인 한글 글자만 추린 Noto Sans KR 서브셋을 넣습니다. 새 한글 문구를 추가한 뒤 다시 빌드하면 글자 목록도 자동으로 다시 추려집니다.

### GitHub Pages 배포

```bash
cd "/Volumes/ External Drive 256G/Dev2/godot/match3-lab"
bash tools/deploy_pages.sh
```

`main` 브랜치와 별도로 `gh-pages` 브랜치에 `build/web` 결과를 올립니다. 배포 주소는 https://wbmaker2.github.io/match3-lab/ 입니다.

## 조작

- 마우스로 인접한 타일 두 개를 드래그해 바꿉니다.
- 같은 타일 3개 이상이 가로·세로로 이어지면 터집니다.
- 왼쪽 위 **`다시 시작`** 버튼을 누르면 보드가 새로 시작됩니다.

## 붙인 에셋과 확인된 동작

| 순서 | 에셋 | 붙인 곳 | 확인된 것 |
| ---: | --- | --- | --- |
| W0 | Starter Kit Match-3 1.0.0 | 기반 템플릿 | Godot 4.8에서 8×8 보드·스왑·3매치 동작 |
| W1 | (템플릿 코드 분석) | `scripts/main.gd` `process_board_state()` | 매치마다 `match!` 로그 출력 |
| W2 | Saltmire Spark 1.0.0 | 타일 제거 반복문 | `Spark.at(piece, "explode")` 불꽃 파티클 |
| W3 | GodotX Label Up 2.0.0 | 타일 제거 반복문 | 터진 타일 위 금색 `+10` 텍스트 |
| W4 | Saltmire Juice 1.0.0 | 매치 규모 분기 + `Camera2D` | 3매치 약한 흔들림, 4매치 이상 강한 흔들림 + 0.08초 히트스톱 + 타일 플래시 |
| W5 (선택) | Saltmire Trail 1.0.0 | `refill_board()` | 새로 떨어지는 모든 타일에 민트색 잔상 |
| W6 | PulseLite UI Sounds 1.2.1 | `_ready()`·버튼·4매치 | 버튼 호버·클릭 소리, 4매치 `coin_pickup` 보상음 |
| W7 | Web export (threads off) | `export_presets.cfg`·`tools/build_web.py` | 브라우저에서 한글 버튼·매치·연출·재시작 동작 |

## Before / After — 세 줄 메모

1. **터질 때**: 템플릿 기본 스파클만 있던 자리에, 이제 Spark 불꽃 + 금색 `+10` 텍스트가 함께 터지고 3매치는 살짝, 4매치 이상은 “쿵” 하고 흔들리며 히트스톱·타일 플래시가 들어간다.
2. **떨어질 때와 보상**: 밋밋하게 떨어지던 새 타일 뒤에 민트색 잔상이 따라붙고, 4매치 보상 순간에는 `coin_pickup` 소리가 들린다.
3. **화면과 웹**: 버튼·웹 지원이 없던 템플릿에 `다시 시작` 버튼(호버·클릭 소리)과 웹 빌드를 붙였고, 한글 글꼴 서브셋과 배경 자동 맞춤 덕분에 브라우저에서도 넓은 창까지 깨짐 없이 동일하게 동작한다.

## Phase 0 성공 기준 체크리스트

- [x] Starter Kit Match-3가 Godot 4.8에서 그대로 실행되고, 타일을 바꿔 3매치가 된다.
- [x] 타일이 터질 때 Spark 파티클이 보인다.
- [x] 터진 자리 위에 점수 텍스트(`+10`)가 떠오른다.
- [x] 큰 콤보(4매치 이상)에서 화면이 흔들리고 잠깐 멈춘다.
- [x] 버튼 클릭 소리와 4매치 보상 소리가 난다.
- [x] 웹 브라우저에서도 실행되고, 내보낸 크기를 기록했다. (`index.pck` 948 KB, 전체 31.81 MB · gzip 약 10.02 MB)
- [x] 기존 프로젝트는 건드리지 않았고, 원본 zip 6개가 `_original/`에 남아 있다.
- [x] 사용한 에셋의 라이선스·크레딧을 적었다. (특히 PulseLite CC BY 4.0 → [`CREDITS.md`](CREDITS.md))

## 폴더 안내

| 경로 | 내용 |
| --- | --- |
| `scripts/main.gd` | 매치 처리·연출 호출·재시작 버튼 연결 |
| `scenes/main.tscn` | 보드·배경·`Camera2D`·`다시 시작` 버튼 |
| `addons/` | 게임에 쓰는 런타임 애드온 5종 + 개발용 Godot AI 도구 |
| `assets/fonts/` | Noto Sans KR 원본 글꼴과 OFL 라이선스 |
| `export_presets.cfg` | Web 프리셋(스레드 끔) |
| `tools/build_web.py` | 클린 웹 빌드 스크립트 |
| `tools/deploy_pages.sh` | 웹 빌드를 `gh-pages` 브랜치로 배포하는 스크립트 |
| `build/web/` | 내보낸 웹 빌드 결과 (git 제외) |
| `_original/` | 받은 원본 zip 보관 |
| `CREDITS.md` | 에셋 라이선스·출처 |
| `docs/UPDATELOG.md` | 날짜별 업데이트 내역 |
| `CHANGELOG.md` | 버전별 변경 이력 |

## 라이선스와 크레딧

- 기반 템플릿: **Starter Kit Match-3** by Kenney — MIT License (2D sprites & sound effects CC0). 원문은 루트 [`LICENSE`](LICENSE)에 있습니다.
- 추가 에셋·글꼴: [`CREDITS.md`](CREDITS.md) 참고
  - PulseLite UI SFX by Bigshadex (https://bigshadex.itch.io/pulselite-ui-sfx-free), CC BY 4.0
- 업데이트 내역: [`docs/UPDATELOG.md`](docs/UPDATELOG.md)
