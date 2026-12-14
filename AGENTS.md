# 장난감도서관 알리미 — AGENTS.md

프로젝트 ID: `lib-toy`. 공개 저장소다. `config.json`(수신자 번호), `data/`, `logs/`는 커밋하지 않는다.

## 실제로 발송되거나 다음 알림이 달라지는 명령
시험 목적으로 실행하지 않는다. 필요하면 먼저 승인받는다.

| 명령 | 결과 |
|---|---|
| `./run.sh`, `launchctl start com.libtoy.report` | 수집하고 push한 뒤 **iMessage를 보낸다** |
| `python3 notify.py` | **iMessage를 보낸다** |
| `python3 scrape.py` | "신규" 기준을 갱신한다. 이때 잡힌 새 장난감은 다음 알림에서 신규로 나오지 않는다 |

## 안전하게 확인하기
```bash
python3 notify.py --dry-run   # 마지막 수집 결과로 메시지만 출력
python3 build_report.py       # 마지막 수집 결과로 docs/index.html 생성
```

## 규칙
- launchd가 매일 이 폴더에서 `run.sh`를 실행한다. 이 폴더의 브랜치를 바꿔 두지 않는다. 작업은 worktree에서 한다.
- `run.sh`는 스테이징된 것을 모두 커밋한다. 다른 변경을 스테이징한 채로 두지 않는다.
- 원격 `main`을 바꿨으면 이 폴더도 바로 pull한다. 뒤처져 있으면 다음 자동 push가 거절된다.
- `docs/`는 GitHub Pages로 공개된다. 개인정보를 넣지 않는다.
- `run.sh`의 시작 프로그램은 `/bin/bash`로 유지한다. launchd의 디스크 접근 권한이 여기에 묶여 있다.
