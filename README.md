# ux-check

기획자가 쓴 QA 시트를 AI에게 맡기면, AI가 앱을 직접 눌러 보며 QA와 UX 원칙 점검을 같이 해 주는 스킬입니다.

AI가 하는 일은 세 가지입니다.

1. QA 시트 실행: 시트에 적은 케이스를 하나씩 돌리고 통과, 실패를 채웁니다.
2. UX 원칙 점검: 지나간 화면을 닐슨 원칙, iOS와 Android 관례 같은 기준(P1~P18)으로 봅니다.
3. 빠진 케이스 찾기: 시트에 없던 케이스를 찾아 직접 돌려 보고, 시트에 붙일 수 있는 행으로 줍니다.

실패한 곳에는 캡처를 붙입니다.

## 샘플 앱으로 돌려 본 결과

[모임 신청 샘플 앱](https://claude.ai/artifact/VyjjiZQqCLkpdJWDmq7JSS)을 [샘플 QA 시트](examples/qa-sheet.xlsx) 7줄로 돌렸습니다.

| | 결과 |
| --- | --- |
| 기획 QA 시트 | 7개 중 7개 통과 |
| UX 원칙 | 시트 케이스 5개에서 위반 |
| 시트에 없던 케이스 | 3개 찾음, 3개 모두 실패 |

시트대로만 QA했다면 전부 통과로 끝났을 빌드입니다. 아래는 AI가 남긴 캡처입니다.

| 두 번 누르면 두 번 신청됨 | 오류 문구가 개발 용어 | 완료 화면에 갈 곳이 없음 |
| :---: | :---: | :---: |
| <img src="examples/captures/add-01.jpg" width="220"> | <img src="examples/captures/TC-05.jpg" width="220"> | <img src="examples/captures/TC-07.jpg" width="220"> |
| 추가-01 / 실패 | TC-05 / 통과, UX 위반 | TC-07 / 통과, UX 위반 |
| 참여 확정을 빠르게 두 번 누르니 7명에서 9명이 됐습니다. 처리 중 표시도 없습니다. (P4) | 이미 신청한 모임에 다시 신청하면 "Error 409: duplicate request"만 3초 뜨고 사라집니다. (P6) | "신청 완료!" 문구만 있고 버튼도 뒤로 가기도 없습니다. (P2) |

| 신청 확인 시트를 닫을 수 없음 | 마감 이유가 없음 | 신청 후에도 '신청하기' |
| :---: | :---: | :---: |
| <img src="examples/captures/TC-03.jpg" width="220"> | <img src="examples/captures/TC-04.jpg" width="220"> | <img src="examples/captures/add-03.jpg" width="220"> |
| TC-03, 추가-02 / UX 위반, 실패 | TC-04 / 통과, UX 위반 | 추가-03 / 실패 |
| 버튼이 '참여 확정' 하나뿐이고, 바깥을 눌러도 닫히지 않습니다. (P1, P9) | 회색 버튼만 있고 왜 못 누르는지 안내가 없습니다. (P5) | 완료 후 뒤로 가기를 하면 다시 신청할 수 있는 것처럼 보입니다. (P10, P8) |

AI가 돌려준 결과 엑셀은 [examples/qa-result.xlsx](examples/qa-result.xlsx)입니다. QA 시트 실행 결과와 캡처, 추가 케이스, 담당별 수정 요청이 시트별로 들어 있습니다. 같은 내용을 [examples/result-example.md](examples/result-example.md)에서 바로 볼 수 있습니다.

## 일반 QA와 다른 점

| | 일반 QA | ux-check |
| --- | --- | --- |
| 누가 누르나 | 사람이 케이스를 하나씩 | AI가 앱을 직접 |
| 보는 범위 | 시트에 적은 케이스 | 시트 케이스, UX 원칙 P1~P18, 시트에 빠진 케이스 |
| 결과 | 통과, 실패 | 통과, 실패, 원칙 위반, 추가 케이스, 캡처, 수정 요청 |

## 폴더 구조

```
ux-check/
├── SKILL.md                      # 스킬 본문: 입력, 진행 순서, 규칙, 출력 형식
├── references/
│   └── ux-principles.md          # UX 점검 기준 P1~P18
└── examples/
    ├── qa-sheet.xlsx             # 샘플 기획 QA 시트 (AI에 첨부하는 파일)
    ├── qa-result.xlsx            # AI가 돌려준 진단 결과 엑셀
    ├── result-example.md         # 진단 결과를 웹에서 바로 보는 용
    └── captures/                 # 진단 때 찍은 캡처
dist/
├── ux-check-chatgpt.zip          # ChatGPT 앱에 올리는 플러그인 묶음
└── ux-check-claude.zip           # Claude에 올리는 스킬 묶음
```

## 사용법

### 1. 준비

브라우저를 직접 조작할 수 있는 AI 도구를 씁니다. 도구마다 등록 방법이 다릅니다.

| 도구 | 올리는 파일 | 등록 방법 |
|---|---|---|
| ChatGPT 데스크톱 앱 | `dist/ux-check-chatgpt.zip` | 왼쪽 플러그인 → 추가 → 플러그인 압축 파일 업로드 → 플러그인 추가 → 플러그인 설치 |
| Claude (웹, 데스크톱 앱) | `dist/ux-check-claude.zip` | 사용자 지정 → 스킬 → + → 스킬 업로드 |
| Claude Code | 이 레포 폴더 | `~/.claude/skills/ux-check/`에 `SKILL.md`와 `references/`를 넣기 |
| 스킬 기능이 없는 도구 | `SKILL.md`, `references/ux-principles.md` | 대화에 첨부 |

ChatGPT 앱의 Work 모드는 채팅에 첨부한 파일을 못 읽을 때가 있습니다. 그럴 때는 QA 시트를 폴더 하나에 넣고 `프로젝트 선택 → 새 프로젝트`에서 그 폴더를 소스 폴더로 고른 다음 대화를 시작합니다.

### 2. 실행

QA 시트 엑셀을 첨부하고 이렇게 보냅니다.

```
이 앱 QA해 줘. QA 시트는 첨부한 엑셀이야. 결과는 엑셀로 주고, 실패한 곳은 캡처해서 넣어 줘. <앱 주소>
```

AI는 첨부한 시트의 열과 케이스 번호를 그대로 두고, 오른쪽에 실제 결과, 결과, UX 점검, 캡처 열을 채운 엑셀을 돌려줍니다. 구글 시트는 파일 → 다운로드 → Microsoft Excel(.xlsx)로 받아서 첨부하면 됩니다. QA 시트가 없으면 앱 주소만 줘도 되고, 그때는 UX 원칙 점검과 추가 케이스만 나옵니다.

### 3. 브라우저를 못 쓰는 도구라면

사람이 앱을 누르면서 캡처하거나 화면을 녹화해서 같이 줍니다. 두 번 누르기, 뒤로 가기, 시트 바깥 누르기도 해 보고 찍어 주세요. 캡처에 없는 동작은 `미실행`으로 남습니다.

## 점검 기준

| 묶음 | 원칙 | 기준 출처 |
| --- | --- | --- |
| A. 기본 사용성 | P1~P8 | 닐슨 10가지 사용성 원칙 |
| B. 플랫폼 관례 | P9~P11 | Apple HIG, Android 개발자 가이드 |
| C. 입력과 폼 | P12~P13 | 실무 관례, 닐슨 '오류 예방' |
| D. 진입 상태 | P14 | 실무 관례 |
| E. 권한, 동의, 법규 | P15~P17 | Android 권한 가이드, 개인정보 보호법, 전자상거래법 |
| F. 접근성 | P18 | WCAG, Apple HIG, Material |

기능에 해당하지 않는 원칙은 `해당 없음`으로 건너뜁니다. 원칙별 확인 질문과 예시는 [references/ux-principles.md](references/ux-principles.md)에 있습니다. 팀에 맞게 원칙을 더하거나 빼서 쓰면 되고, 새 원칙도 기준, 확인 질문, 위반 예, 좋은 예 순서로 적어 주세요.

## 주의할 점

- 캡처가 없는 실패는 믿지 마세요.
- `확인 필요`로 나온 항목은 사람이 직접 해 보고 판단합니다.
- 결제, 삭제, 메시지 보내기처럼 되돌리기 어려운 동작은 테스트 환경에서만 돌리세요.
- 법규 항목(P16, P17)은 실무 점검용 요약입니다. 실제 출시 전에는 원문을 확인하세요.

## 참고

- [닐슨 10가지 사용성 원칙 (NN/g)](https://www.nngroup.com/articles/ten-usability-heuristics/)
- [Apple HIG: Sheets](https://developer.apple.com/design/human-interface-guidelines/sheets)
- [Android: 예측형 뒤로 가기](https://developer.android.com/guide/navigation/predictive-back-gesture)
- [Android: 런타임 권한 요청](https://developer.android.com/training/permissions/requesting)
- [공정거래위원회 다크패턴 문답서 안내](https://news.seoul.go.kr/economy/archives/566114)
