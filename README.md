# Light Lights

コンソールで遊ぶローグライト風テキストRPGです。

Inscryption のローグライトパートや Arknights のローグライトに影響を受けた、リスクと選択を重視するゲームです。

8区画の街道を進み、町の門を目指します。

## 遊び方

```bash
python main.py
```

地図は上から下へ読みます。@ が現在地、* が歩いた場所です。線でつながる地点にだけ進めます。最初の分かれ道では戦闘か無料イベントを選べます。町の門で最後の戦闘を切り抜ければ探索完了です。

戦闘は a で攻撃、h でかばん、r で逃走。かばんでは道具の説明と回復量を見て番号を選びます。0 で閉じるとターンを消費しません。勝利時の経験点で能力を強化でき、所持金は街道の施設で使えます。

## 敵・道具・イベントの編集

- [data/enemies.json](data/enemies.json) に敵の名前、初登場の一言、基礎 HP・攻撃・防御・素早さを記入します。配列に1件追加すると抽選対象になります。区画ごとの補正は `config.py` にあります。
- [data/items.json](data/items.json) に一意のキーと、表示名・説明・回復量（`heal`）・初期個数（`starting_count`）を記入します。初期個数0の道具も行商人から入手できます。編集後にゲームを起動し直してください。

- [data/events.json](data/events.json) の free / paid に地点名・地図記号（半角英字1文字）・説明・報酬種別を設定します。無料イベントでは獲得量の範囲も変更できます。

## コード構成

- [main.py](main.py): エントリポイント・メインメニュー
- [config.py](config.py): ゲームバランス定数の一元管理
- [models.py](models/): 純粋データ構造（Hero, Enemy, RunResult など）
- [ui.py](ui.py): 画面制御・入力ユーティリティ・PromptChoice 型
- [enemies.py](enemies.py): 敵テンプレート定義・階層スケーリング・敵生成
- [battle.py](battle.py): ターン制戦闘エンジン
- [events.py](events.py): イベントクラス群とイベント発火
- [shop.py](shop.py): ショップ・恒久強化・主人公構築
- [route.py](route.py): 街道マップの生成・ダイアグラム表示・分岐選択
- [game.py](game.py): 1ランの探索オーケストレーション
- [ARCHITECTURE.md](ARCHITECTURE.md): アーキテクチャドキュメント

## v0.2: サーバー／クライアント版（試験実装）

Python 3.10 以上、外部パッケージ不要。旧版の `python main.py` は引き続き利用できます。

端末1:
```bash
python server.py --seed 42
```
端末2:
```bash
python client.py
```

8区画・合流型分岐マップ、戦闘/強敵/遭遇/休息/宝箱/商人/ボス、敵行動予告、防御、回復薬、レリック、恒久強化、履歴に対応。レリックはラン内の能力補正。死亡時は旧仕様通り恒久強化を失います。状態異常・装備シナジー・隠しボス・永続セーブは未実装です。

### AI 操作用 JSON API

サーバーは 127.0.0.1:8765 にバインドする単一セッション・メモリ内ゲームです。インターネット公開用ではありません。

- GET /state: 状態、マップ、行動候補、revision
- GET /actions: 行動候補
- GET /history: 現在のランの行動履歴
- POST /action: {"action":"go:1-0","revision":1} （revision と action は直前の状態から取得）
- POST /new: {"seed":42,"revision":123} （終了したランのみ。seed は省略可能、revision は最新値）

POST は Content-Type: application/json 必須。無効な行動や古い revision は 400 を返します。人間と AI は同じ API とルールを使用します。ChatGPT から直接呼ぶための公開 MCP 接続は別途必要です。

### データの追加

- content/enemies.json: 新版の敵名と基礎能力値（旧版は data/enemies.json）
- content/events.json: 新版の無料／有料イベントと選択式イベント（旧版は data/events.json）
- content/items.json: 新版の回復薬とレリック定義

### ベースライン比較・テスト

```bash
python agents.py --runs 50 --seed 42
python -m unittest discover -s tests -v
```

4種類のルールベース方策が同じシード集合で攻略します。LLM の接続やゲームバランスの調整は今後の課題です。マップは同一 seed で再現されますが、選択が異なると戦闘中の乱数消費は異なります。
