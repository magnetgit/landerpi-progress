# LanderPi 팀 진행판

팀원들이 LanderPi 로봇·시뮬레이터·수업 적용 진행 상황과 작업 기록을 보는 페이지입니다.

- 주소: https://magnetgit.github.io/landerpi-progress/
- 내용은 `data.json` 하나에 있습니다. 이 파일을 고쳐 push 하면 1~2분 안에 페이지가 바뀝니다(열어 둔 페이지는 1분마다 자동 확인).

## data.json 구조
| 키 | 항목 필드 |
|---|---|
| updated | "YYYY-MM-DD HH:MM" (마지막 갱신 시각) |
| links | order, label, url, note |
| areas | order, id(robot/sim/class), tag, title, lead, points[], updated |
| join | order, title, text, how (팀원이 로봇 없이 할 수 있는 일) |
| tasks | order, title, area(robot/sim/class/team), status(done/doing/wait/blocked), note |
| lessons | order, date, title, points[], code |
| log | date, area, text (작업 기록, 최신순 정렬은 페이지가 함) |

사람 이름·이메일·비밀번호·API 키는 넣지 마세요.
