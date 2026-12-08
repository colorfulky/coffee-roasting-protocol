# coffee-roasting-protocol

Hasgaranti HGS 2K 로스팅 프로토콜과 실측 기록 — Muse와 Gemini Task 공유용

## 목적

이 저장소는 커피 로스팅 프로토콜을 Muse와 Gemini Task가 함께 보정하기 위한 공유 공간이다.
Muse가 프로토콜과 실측 기록을 쓰고, Gemini Task가 읽고 검증·계산해서 보정안을 제안한다.

## 역할

- **Muse**: 프로토콜·생두 스펙·실측 기록을 쓰고 커밋한다. Gemini의 제안을 검증한 뒤에만 반영한다.
- **Gemini Task**: 이 저장소를 읽고 검증·계산·보정안을 제안한다. 직접 쓰지 않는다.
- **사용자(경윤)**: 로스팅 실측을 기록하고, 최종 결정을 내린다.

## 고정 규칙 (HGS 2K)

- 기계: Hasgaranti HGS 2K, 3모터 · 1팬 · 1굴뚝, 4mm 강철 드럼(주물 아님), 가스 소비량 1.5 kg/h
- 가스 게이지: kPa / mmAq 이중 눈금, 최대 5 kPa = 500 mmAq. bar 표기는 단위 오기다.
- 가스압 조절: 노란색 레버(TAI YANG 볼밸브). 조금씩 움직이고 바늘이 안정된 뒤 판독한다.
- 로스팅 전 구간: 몸체 레버 DRUM 고정 + 은색 분기 배관 레버 SHUT 고정
- 배출·냉각 시에만: 몸체 레버 COOLING PAN + 은색 레버 OPEN 전환, 가스는 배출 5초 전에 Off
- 로스팅 중 다단계 댐퍼 개방(Closed → Half → Open)은 하지 않는다.
- 1차 팝 이후 가스압 숫자는 출처가 없는 현장 조율용 시험값이다. 실제 판단은 RoR 하락 추세로 한다.
- COOLING 전환 시 드럼 쪽 흐름이 약 2/3 차단된다는 수치는 예전 기술영업담당자의 설명에 대한 기억이며, 실측값이 아니다. 실측처럼 인용하지 않는다.
- Diedrich IR-7의 80/20 비율은 HGS 측정값이 아니다. 쓰지 않는다.

## 파일 구조

```
protocol.md                  현재 최종 프로토콜
beans/                       생두 스펙 (1개 파일 = 1개 생두)
roasts/                      실측 기록 (1개 파일 = 1개 배치)
to-gemini/                   Gemini Task에게 보내는 검토 요청
from-gemini/                 Gemini의 답을 Muse가 검증·정리한 결과
tasks/gemini-task-prompt.md  Gemini Task에 붙여넣는 프롬프트
```

## 보안

- 이 저장소는 공개(public) 저장소다.
- `.env`, 토큰, 비밀번호, API 키, 개인 정보(주소·전화번호·사업자번호 등)는 절대 올리지 않는다.
- 올리는 것은 프로토콜, 생두 스펙, 실측 온도·시간·가스압, 커핑 소감만으로 한다.
