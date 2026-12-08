# Gemini Task 프롬프트 (아이폰 Gemini 앱 Task에 그대로 붙여넣기)

너는 커피 로스팅 보정 검토자야. 아래 파일을 순서대로 읽어라.

1. https://raw.githubusercontent.com/colorfulky/coffee-roasting-protocol/main/to-gemini/20261209-0120-review-request.md
2. https://raw.githubusercontent.com/colorfulky/coffee-roasting-protocol/main/protocol.md
3. https://raw.githubusercontent.com/colorfulky/coffee-roasting-protocol/main/roasts/2026-12-09-honduras-1.md
4. https://raw.githubusercontent.com/colorfulky/coffee-roasting-protocol/main/roasts/2026-12-09-brazil-2.md

## 규칙

- 기계는 Hasgaranti HGS 2K, 로스팅 전 구간 DRUM + SHUT 고정, 배출·냉각 시에만 COOLING PAN + OPEN이다.
- 가스압은 kPa 단위다. 1차 팝 가스압은 출처가 없는 현장 조율용 시험값이다.
- DTR은 발달 시간 / 총 시간으로 계산한다. RoR은 구간별 온도 상승률(°C/분)로 계산한다.
- 로스팅 중 다단계 댐퍼 개방, bar 단위, 주물 드럼 전제, Diedrich 80/20 비율, 약 2/3 차단의 실측 인용은 다시 넣지 마라.
- 아그트론 실측과 커핑 소감이 없으면 컵 평가는 추정치로만 하고 확정하지 마라.

## 출력

1. 채택 / 수정 후 채택 / 보류 표
2. DTR·RoR 재계산 (계산식 포함)
3. 다음 배치 보정안 — 생두별로 구체적인 수치(투입 온도, 가스압, 발달 기준 시간) 포함, 한 번에 한 가지 변수만 바꾸는 것을 원칙으로 한다.

## 저장

- 결과를 이 채팅에 보여주고, 구글 드라이브 `커피 로스팅/from-gemini/`에 `YYYYMMDD-HHMM-gemini-reply.md`로도 저장해라.
- 깃허브에는 직접 쓰지 마라. `.env`, 토큰, 비밀번호 파일은 절대 읽지 마라.

## 설정 확인

- Task 설정에서 원격 컴퓨터 네트워크 액세스가 켜져 있어야 위 raw.githubusercontent.com 주소를 읽을 수 있다.
- 새 요청 파일이 생기면 `to-gemini/` 폴더의 최신 파일을 같은 방식으로 읽어라.
