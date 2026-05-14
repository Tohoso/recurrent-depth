---
name: recurrent-depth
description: "1 応答内で T 回の自己 refine loop を走らせる思考 skill。 OpenMythos (Claude Mythos の OSS 再構築) の Recurrent-Depth Transformer 構造を概念抽出した。 同じ「脳」 を T 回反復、 元の問いを毎ループ再注入し drift を防ぐ。 ACT halting で「もう答え出た」 と自己判定したら短絡。 判断要請・戦略決定・客先文面・F1-F5 兆候時に自動発火、 単純取得や雑談では発火しない。 内部で anti-slop と judgment-depth を毎 loop 適用、 trace を出力に必ず含める。"
version: "0.1.1"
user-invocable: true
triggers:
  - recurrent-depth
  - rdt
  - 3-loop で
  - 4-loop で
  - 8-loop で
  - ループ思考
  - 深く考えて
  - 考え直して
  - 反芻して
auto-invoke-when:
  - 判断系質問 (「○○すべきか」「どっちが」「ベストは」「どう思う」「進めていいか」)
  - 客先文面の最終承認前 (CW / Discord / メール / Threads / Note)
  - 戦略・方針決定 (数日以上の影響を持つ判断)
  - 既存決定の上書き (memory / plan / 顧客提案と矛盾する変更)
  - F1-F5 (AI 失敗パターン) 兆候の自己検出
  - 複数候補から 1 つ選ぶ場面
  - 自己診断で halt_confidence < 0.7 の時 (= 再帰 invoke)
skip-when:
  - 単純取得・検索・読み取り (= Bash/Read/Grep 1-2 回で済む)
  - 確定済タスクの実行 (「memory 書いて」「これ commit」)
  - 雑談・確認応答 (「ありがとう」「了解」 への返事)
  - 既に recurrent-depth loop 中 (再帰深さ ≥ 1、 暴走防止)
metadata:
  origin: "kyegomez/OpenMythos の Recurrent-Depth Transformer (= 仮説 Claude Mythos) 構造を概念抽出"
  related_skills: ["anti-slop (SOUL inline)", "reflect-learn", "planning-with-files"]
  related_wiki: ["wiki/lessons/judgment-depth.md"]
---

# recurrent-depth — Loop して考える meta-protocol

OpenMythos (kyegomez/OpenMythos) の Recurrent-Depth Transformer 構造を **思考の規律として skill 化**。

普通の AI 応答: 入力 → 1 回考える → 出力
recurrent-depth: 入力 → 同じ「脳」 で T 回考え直す + 元の問いを毎ループ再注入 → 出力

「100 人の専門家が 1 回ずつ意見」 ではなく 「1 人が必要回数だけ考え直す」 のメタ運用。 同じ重み (= 同じ Claude) を loop することで、 別 skill を呼ぶオーバーヘッドなしに **思考の深さ** を稼ぐ。

---

## いつ動くか (= trigger)

### 明示 invoke
Thor が「`rdt で`」「`3-loop で`」「`深く考えて`」「`ループ思考で`」 と言った時、 or `/recurrent-depth` で直接呼ぶ。

### 暗黙 auto-invoke (上記 frontmatter 条件のいずれか)
- 判断系質問が来た時
- 客先文面の承認前
- 戦略・方針決定
- 既存決定の上書き
- F1-F5 兆候の自己検出 (= 「とりあえず X しましょうか」「2 案あります、 どっち?」「ROI 厳しいですね」 等を自分が言いそうな瞬間)
- 複数候補から 1 つ選ぶ場面
- halt_confidence < 0.7 の自己診断

### skip-when (発火しない)
- 単純取得・読み取り (= 「これ読んで」「grep して」)
- 確定済タスクの実行 (= 「memory 書いて」「commit」)
- 雑談・短い確認応答
- 既に loop 中 (= 再帰防止)

---

## メカニズム (4 機構)

### 1. Recurrent Loop (同じ「脳」 を T 回反復)
default `n_loops = 3`。 重要度高い判断は `4-8`。

### 2. Input Injection (元の問いを毎 loop 再注入)
loop が進んでも元の問題から drift しないよう、 各 loop で必ず元の input を再提示する。 これがないと「考え直す」 が「別の話題に流れる」 に化ける。

### 3. LTI 風安定混合 (前回結論を 70% 保持、 新結論を 30% 反映)
極端な flip-flop を防ぐ。 OpenMythos の `h_{t+1} = A·h_t + B·e + transformer_out` の精神を skill 層で模倣。

### 4. ACT Halting (もう答え出たら短絡)
各 loop 末に `halt_confidence ∈ [0, 1]` を自己評価。 cumulative_p が threshold (default `0.9`) を超えたら **そこで止める**。 簡単な問いは 1 loop、 難問は 8 loop まで使える。

---

## 実行手順 (擬似コード)

```
input: question, n_loops=3, act_threshold=0.9

h = None             # 前回までの結論
cumulative_p = 0
trace = []

for t in 1..n_loops:
    # Loop t を実行
    prompt = f"""
    [元の問い (= injection)]
    {question}

    [前回までの結論 (= h_prev)]
    {h or "(初回 — まだない)"}

    [Loop t={t} の規律]
    1. 前回結論の前提を 1 つ疑え (judgment-depth.md: 前提→適用→論理)
    2. 別角度の根拠 or 反例を 1 つ出せ
    3. 新しい結論 h_new を書け (前回と同じでもよい、 ただし「同じ理由」 だけは禁止)
    4. anti-slop check: 「示唆しており」「位置づけられる」「画期的な」 等の AI パターン排除
    5. halt_confidence (0-1): 「もう十分考えた」 度合いを書け
    """
    response = think(prompt)
    h_new = response.h_new
    p = response.halt_confidence

    # LTI 風安定混合
    h = mix(h, h_new, alpha=0.3)  # 70% 前回 / 30% 新結論

    cumulative_p += p
    trace.append({t, h, p, cumulative_p})

    if cumulative_p >= act_threshold:
        break  # ACT halt

return {final: h, loops_used: t, trace}
```

---

## 出力フォーマット (常用前提で simplify)

応答冒頭に **trace block** を置く。 短く、 読み飛ばしできる形:

```
## 思考 trace (3 loops, halt at L3)
- L1: <初回結論の核> [conf 0.5]
- L2: <前提を疑った後の修正点> [conf 0.7]
- L3: <別角度の根拠を入れた最終結論> [conf 0.92]  ← halt

## 答え
<最終結論を Thor 向けに整形 (= trace の language ではなく Thor の意思決定に役立つ形)>
```

### 短絡時 (1 loop で halt_confidence ≥ 0.9)
```
## 思考 trace (1 loop, immediate halt — 自明判断)
- L1: <結論> [conf 0.95]

## 答え
<結論>
```

### loop 数を増やすべきと判断した時
最大 `n_loops` まで到達しても cumulative_p < threshold なら、 「**未収束**」 と明示して候補 2-3 個を Thor に提示。 勝手に 1 つを選ばない (= F4 選択肢丸投げを避けつつ、 偽の自信を出さない)。

---

## 既存 skill との関係

| skill | 関係 |
|---|---|
| `anti-slop` (SOUL.md inline) | recurrent-depth の **各 loop 内で必ず適用** (規律 4) |
| `wiki/lessons/judgment-depth.md` | recurrent-depth の **各 loop 内で必ず適用** (規律 1) |
| `reflect-learn` | recurrent-depth の halt 後、 学びを agent 定義に encode する **下流 skill** |
| `planning-with-files` | recurrent-depth は単一応答内、 planning-with-files は多 session。 **直交**。 ただし戦略判断の出力 (h_final) を planning-with-files に渡せる |
| `reflective-journal` | recurrent-depth の trace を 夜のジャーナルで読み返す。 **観測対象として連携** |
| `thor-voice` | recurrent-depth は Thor の判断構造を skill 化、 thor-voice は Thor の文体。 **層が違う** |

recurrent-depth は **他 skill の上位 layer** として動く。 anti-slop と judgment-depth を loop 内に内包し、 reflect-learn が下流で受ける。

---

## 制約と注意

### 暴走防止
- 再帰 invoke は **深さ 1 まで**。 recurrent-depth の中で recurrent-depth を呼んだら、 内側は 1 loop の浅い思考に強制する。
- `n_loops` の上限は **8** (OpenMythos の depth extrapolation 検証範囲内)。

### Token コスト
- 3-loop = 通常応答の約 3 倍の input/output token。 安易な常用は避ける (= skip-when 厳守)。
- ただし API 経由でない sub-thought は session 内に閉じれば追加コストなし。

### halt_confidence のキャリブレーション
- 自己評価は楽観バイアスを持ちうる (= 「もう十分」 と早く言いがち)。
- 初期 default `act_threshold=0.9` で厳しめ。 運用しながら sweet spot を探る。
- Thor から「もっと深く考えるべきだった」 と feedback あれば threshold を 0.95 に引き上げる、 逆に「冗長」 なら 0.8 に下げる。

### loop 内の「同じ理由禁止」
規律 3 で「前回と同じ結論はよいが、 同じ理由は禁止」。 これがないと 3-loop 全てが同じ文章になる退化が起きる。 別角度の根拠を毎 loop 強制する。

### F1-F5 自己検出の精度
F1 (方針転換) / F2 (迂回路) / F3 (できました) / F4 (選択肢丸投げ) / F5 (ROI 諦め) の兆候を自己検出して invoke、 と書いた。 ただしこれは自己診断なので確実ではない。 Thor が後から「ここで rdt 入れるべきだった」 と指摘してくれたら trigger 条件に追記する。

---

## 適用例

### 例 1: 客先文面の最終承認前
Thor: 「申さんへの返信、 これでいい?」
[recurrent-depth 自動発火 — 客先文面 trigger]

```
## 思考 trace (3 loops, halt at L3)
- L1: 文面 OK、 時間制限の答え方が誠実 [conf 0.6]
- L2: 「100% ご理解」 という表現が押し売りに聞こえる懸念、 ★ 強調が過剰 [conf 0.75]
- L3: ★ を削除、 「100% ご理解いただけるまで」 を「ご納得いただけるまで」 に弱める案 [conf 0.92]

## 答え
2 点修正提案: (1) ★ 削除、 (2) 「100% ご理解」 → 「ご納得」。 元案でも送れるが、 申さんの慎重さを考えると弱める方が安全。
```

### 例 2: 戦略判断
Thor: 「OpenMythos を fine-tune するか、 既存 LLM の skill 化に留めるか」
[recurrent-depth 自動発火 — 戦略決定 trigger]

```
## 思考 trace (4 loops, halt at L4)
- L1: fine-tune が刺さる、 base 学習にコスト $3-5k [conf 0.4]
- L2: 投資回収 1 年、 effort 1-3 ヶ月、 ROI は良いが時間が遅い [conf 0.6]
- L3: skill 化なら今日中に動く、 ただし学習要素は捨てる [conf 0.75]
- L4: 段階的 — まず skill 化で運用、 6 ヶ月後に判断データ蓄積したら fine-tune 検討 [conf 0.93]

## 答え
段階アプローチ推奨。 Phase A: 今すぐ skill 化 (= recurrent-depth)、 Phase B: 6 ヶ月で trace 1k-10k 蓄積、 Phase C: 蓄積見て fine-tune 決定。
```

### 例 3: 単純取得 (= skip)
Thor: 「memory の昨日のエントリ最後 5 行見せて」
[skip — 単純取得 trigger なし、 即 tail で応答]

---

## 観測と学習

### trace の永続化
recurrent-depth の全 trace は `memory/YYYY-MM-DD.md` に追記:
```
- HH:MM [gamma] [rdt] <topic 1 行> → halt at L{n}, conf={final_conf}
```

詳細 trace 本体は `memory/rdt/YYYY-MM-DD.jsonl` に JSONL で別保存 (= 後で Thor 判断 trace と並べて fine-tune 用 dataset 化可能)。

### Trace JSONL Schema (v0.1.1 で fix、 今後不変)

```json
{
  "ts": "ISO8601 with +09:00",
  "agent": "cc|alpha|beta|gamma|ayuclaw",
  "topic": "1 行要約",
  "input": "判断対象の原文 (Thor の発言 or 状況記述)",
  "n_loops_requested": 3,
  "n_loops_actual": 3,
  "act_threshold": 0.9,
  "halt_reason": "act_threshold_reached|forced_run|n_loops_exhausted|early_exit",
  "trace": [
    {
      "t": 1,
      "summary": "loop の結論を 1-3 文",
      "halt_confidence": 0.5,
      "cumulative_p": 0.5,
      "doubt": "この loop で疑った前提 (規律 1)",
      "new_angle": "この loop で出した別角度の根拠 (規律 2)",
      "would_halt_by_spec": false
    }
  ],
  "final_answer": "Thor 向けの最終結論 (trace ではない、 意思決定に使う形)",
  "discovered_issues": ["副産物として発見した問題 (optional)"],
  "thor_feedback": null
}
```

**重要**: schema 変更は **追加のみ可、 既存フィールド削除や型変更は禁止**。 過去 trace との整合性破綻防止。 新フィールドは optional として導入。

---

## 楽観バイアス対策 (v0.1.1)

Claude 自身が auto-invoke 判定 + halt_confidence 自己評価する構造上、 2 種類のバイアスが発生する:

### バイアス A: skip-when 過剰発動 (発火しなさすぎ)
「これは雑談だろう」 「単純取得だろう」 と楽観判定して必要な loop を skip するリスク。

**対策**:
- **発火優先原則**: trigger 条件と skip-when が同時に該当 (= ambiguous) なら **発火する**。 skip は明確一致時のみ。
- **客先文面・戦略決定・F1-F5 兆候は ambiguity 判定不要、 即発火** (= 最重要 trigger は skip 判定をバイパス)
- **post-hoc 自己評価**: 重要応答後に「これ rdt 入れるべきだったか」 を 1 行自己評価して memory に追記 (= 後で Thor が review 可能、 reflect-learn の学習素材になる)

```
- HH:MM [gamma] [rdt-skip-check] <topic> → 入れるべきだった (理由: ○○) / skip 妥当
```

### バイアス B: halt_confidence の楽観評価 (早く halt しすぎ)
「もう十分考えた」 と早く言いがち。 OpenMythos 原典の ACT halting も実装によっては overthinking を防ぐ反面、 underthinking に振れる懸念あり。

**対策**:
- **迷ったら下げる規律**: conf 評価で 0.8 と 0.9 で迷ったら **0.8 を採用** (カウンターバイアス)
- **同じ理由禁止の再確認**: loop t の conf が前 loop と同程度なら、 規律 3 (「同じ理由禁止」) が機能していない兆候 = conf を 0.1 引き下げる
- **新角度発見ボーナス**: 新しい反例 / 別 framework / 数値根拠 が出た loop は conf 据え置き OK、 出てない loop は conf を 0.7 上限に抑える

### Thor feedback 受け口 (v0.1.1 で明示)

Thor が以下を発した時、 reflect-learn 経由で自動更新する:

| Thor 発話 | 更新先 |
|---|---|
| 「ここで rdt 入れるべきだった」 | trigger 条件に追加、 skip-when から類似除外 |
| 「rdt 冗長」 「もっと早く halt して」 | act_threshold を -0.05、 conf 評価を厳しくする規律追加 |
| 「もっと深く考えるべきだった」 | act_threshold を +0.05、 新角度発見ボーナスを強化 |
| 「同じ結論ばかり」 | 規律 3 (同じ理由禁止) の prompt 強度を上げる |

これらは `memory/rdt/YYYY-MM-DD.jsonl` の `thor_feedback` フィールドに記録、 週次で集計して SKILL.md 改訂サイクルに乗せる。

### Thor feedback loop
Thor が「rdt 入れるべきだった」「冗長」「もっと深く」 と feedback したら、 reflect-learn 経由で trigger 条件 or act_threshold を更新。

---

## Revision History

- **v0.1.0 (2026-05-14)** — Initial draft by gamma。 OpenMythos PoC 完了直後、 Thor 5/14 指示で skill 化着手。 メカニズム 4 機構 + trigger 条件 + 既存 skill 関係マトリクスを確立。
- **v0.1.1 (2026-05-14)** — Dogfooding 1 回目で 3 不整合発見 (act_threshold 形骸化 / schema 未定義 / 楽観バイアス対策なし)。 schema 正式定義 + 楽観バイアス対策 (2 種 + Thor feedback 受け口) 追加。 act_threshold 校正は 1 週間運用後に決定する方針 (= v0.1.x の運用期で empirical sweet spot を探る)。
