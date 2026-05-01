# signal-vs-roundabout 設計書

## ディレクトリ構成

```
signal-vs-roundabout/
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── doc/
│   └── design.md
└── src/
    ├── index.html          # メインシミュレーション
    ├── summary.html        # 補助確認用
    └── narration-script.json
```

## 使用ライブラリ

| ライブラリ | バージョン | 用途 |
|-----------|-----------|------|
| Canvas 2D API | ブラウザ標準 | 車・道路・交差点の描画 |
| nginx | alpine | 静的ファイル配信 |
| Docker | — | コンテナ実行環境 |

## コンテナレベルのデータフロー

```mermaid
graph LR
    Browser -->|HTTP GET :8888| nginx
    nginx -->|serve static| HTML[index.html / summary.html]
    nginx -->|serve JSON| NS[narration-script.json]
```

## モジュールレベルのデータフロー

```mermaid
graph TD
    Timer[requestAnimationFrame] --> Controller[Main Controller]
    Controller -->|dt, simNow| SignalSim
    Controller -->|dt, simNow| RoundaboutSim

    SignalSim -->|spawnCar| CarPool1[Signal Cars]
    SignalSim -->|phaseTimer| Light[Traffic Light Phase]
    Light -->|green/red| CarPool1
    CarPool1 -->|draw| Canvas1[canvas-signal]

    RoundaboutSim -->|spawnCar| CarPool2[Roundabout Cars]
    CarPool2 -->|yield/merge| Ring[Roundabout Ring]
    Ring -->|draw| Canvas2[canvas-round]

    SignalSim -->|queueLen, passed| HUD[HUD / Stats]
    RoundaboutSim -->|queueLen, passed| HUD
    HUD -->|GRIDLOCK!| Overlay[Gridlock Overlay]
    Overlay -->|loser| WinnerBanner[Winner Banner]
```

## シミュレーション仕様

### 信号機 (SignalSim)

- フェーズ: `NS_GREEN(4s) → NS_YELLOW(0.8s) → EW_GREEN(4s) → EW_YELLOW(0.8s)` のループ
- 赤信号時: 車は stop line 手前で待機し、後続車が列をなす
- 青信号時: 待機中の車が一斉に流れる
- GRIDLOCK: `queueLen >= 28`

### ラウンドアバウト (RoundaboutSim)

- 車のステート: `approaching → circling → exiting`
- 合流ルール: リング上の circling 車が5台未満の場合のみ合流可
- GRIDLOCK: `approaching 車数 >= 28`

### 交通量レベル

| Level | 名称 | スポーン間隔(ms/方向) |
|-------|------|----------------------|
| 1 | LIGHT | 3000 |
| 2 | MODERATE | 2200 |
| 3 | BUSY | 1600 |
| 4 | HEAVY | 1100 |
| 5 | INTENSE | 750 |
| 6 | CRITICAL | 480 |

各レベルは 8 秒間継続（スピード1xの場合）。

## 演出仕様

| 要素 | 仕様 |
|------|------|
| 冒頭イントロ | 3秒間、VS画面でどちらが先にパンクするかを問いかけ |
| フェーズタイマーバー | canvas 上部にプログレスバーで信号フェーズを可視化 |
| GRIDLOCK! | 該当パネルに赤フラッシュオーバーレイ |
| 勝者バナー | 全画面オーバーレイで結果とCTAを表示 |
| スピードボタン | 1x / 2x / 4x をタップで切り替え |
