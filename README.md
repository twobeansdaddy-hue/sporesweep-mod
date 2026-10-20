# 포자 대청소 (Claude Code mods판)

Claude Code 안에서 하는 매치3 퍼즐입니다. 같은 블록 셋을 한 줄로 맞춰, 분홍 외계 포자(🦠)를 보드 맨 아래 격리 컨테이너까지 내려 도시를 정화합니다. 24개 도시, 380개 레벨이 있고, 규칙은 앱판·웹판(https://play.code404.app)과 같은 엔진입니다.

## 설치

Claude Code 터미널에서 입력합니다.

```
/plugin install sporesweep --marketplace twobeansdaddy-hue/sporesweep-mod
```

`Add marketplace?`에는 `y`, 범위는 그대로 Enter를 누릅니다.

셸에서 설치하려면:

```bash
claude plugin install sporesweep --marketplace twobeansdaddy-hue/sporesweep-mod
```

Claude 데스크톱 앱의 Code 탭에서는 `/plugin`이 동작하지 않습니다. 입력창 옆의 **+** → **Plugins** → **Add marketplace**에 `twobeansdaddy-hue/sporesweep-mod`를 넣고, **Add plugin**으로 `sporesweep`을 추가합니다.

## 하는 법

1. `/sporesweep`을 입력하면 판이 열립니다.
2. **🎮 이어하기**를 누르거나, 도시와 레벨을 골라 누릅니다.
3. 블록을 마우스로 잡고 옆 칸으로 끌면 바뀝니다. 두 칸을 차례로 눌러도 됩니다.
4. 키보드로는 방향키로 고르고 Enter로 잡은 뒤 방향키로 밉니다. H 힌트, R 다시, M 메뉴.

창이 넓으면 보드 옆에 블록과 장애물 설명이 나옵니다. 6초 동안 두지 않으면 둘 수 있는 두 칸이 깜박입니다. 받은 별은 Claude Code에 저장됩니다.

| 블록 | | 특수 블록 | 만드는 법 |
| --- | --- | --- | --- |
| 🧱 벽돌 🔩 고철 💎 유리 | 🪵 목재 🥤 플라스틱 🟤 흙 | 🚁 드론 | 2×2 네모 |
| | | `<=>` 빔 | 4개 한 줄 |
| | | 💣 폭탄 | L·T자 |
| | | 🌀 코어 | 5개 한 줄 |

## 만든 곳

이 저장소는 [SporeSweep](https://github.com/twobeansdaddy-hue/SporeSweep)의 `mods/sporesweep`를 옮겨 둔 것입니다. 고칠 때는 그쪽에서 고치고 여기로 복사합니다.
