# OperantKitLog (OKL)

:gb: [English README](README.md)

**行動実験のセッション記録の仕様。**

オペラント条件づけとレスポンデント条件づけのセッションを、時刻を持つ出来事の列として、1 つのテキストファイルに記す。1 行が 1 つの出来事である。ファイルは、自らの読み方をヘッダに宣言する。

```text
# OKL v1
# session_name = "minimal"
# clock_type = "ManualClock"
# session_start = 0.0
# events:
#   response          : id:int operandum:int?
# ---
0.0	response	0	-
1.5	response	1	-
3.0	response	2	0
```

上はファイルの全体である。`# ---` より上のヘッダが、セッションの属性と、出来事の種類ごとの列を定める。下の各行は、時刻 (秒)、種類、その列をタブで区切る。`-` は値の不在を表す。[このファイル](spec/conformance/valid/01-minimal.txt)

## 性質

- **自己記述性。** 本体に現れる出来事の種類と列は、すべて同じファイルのヘッダに宣言される。読み取りに外部のスキーマを要しない。
- **可読性。** UTF-8 のテキストである。専用の道具がなくても、読み、検索し、数えることができる。
- **拡張性。** 固有の種類を宣言して加えられる。ヘッダに従う読み取りプログラムは、種類や省略可能な列が増えても変更を要しない。
- **安定性。** 互換性を破る変更は、新しい版の宣言行を要する。[安定性の契約](spec/wire-format.md#6-stability-contract)
- **検証可能性。** 受理すべきファイルと拒否すべきファイルを、[適合テスト](spec/conformance/README.md)として備える。

## 出来事

| 種類 | 記録の対象 |
|---|---|
| `response` | 反応と、そのオペランダム |
| `reinforcer_start`、`reinforcer_end` | 強化子の提示の開始と終了 |
| `stimulus_on`、`stimulus_off` | 刺激の提示の開始と終了 |
| `phase_enter`、`phase_exit` | フェーズの開始と終了 |

刺激は、CS や US といった理論上の役割を名指さずに記す。同じ記録を、異なる理論から読むためである。[ほかの種類と、固有の種類の宣言](spec/codebook.md)

フェーズは、スケジュールの外にある時間も記録の中に置く。次の例では、馴化のフェーズを実験者が 60 秒で終えている。

```text
0.0	phase_enter	habituation	-	-	-	-
12.5	response	0	-	-
60.0	phase_exit	habituation	experimenter
```

[このファイルの全体](spec/conformance/valid/08-phase-ended-by.txt)

## 実装

| 対象 | 実装 |
|---|---|
| Python での読み書き | [session-recorder](https://github.com/OperantKit/session-recorder) |
| Rust での読み書き | [session-recorder-rs](https://github.com/OperantKit/session-recorder-rs) |
| 図と分析 | [session-analyzer](https://github.com/OperantKit/session-analyzer) |

```python
# pip install operantkit-session-recorder
from session_recorder import read_log

log = read_log("spec/conformance/valid/01-minimal.txt")
print(log.meta.session_name, [(e.timestamp, e.operandum) for e in log.events])
# minimal [(0.0, None), (1.5, None), (3.0, 0)]
```

コマンドラインの道具でも扱える。

```bash
grep -v '^#' spec/conformance/valid/01-minimal.txt | awk -F'\t' '$2 == "response"' | wc -l   # 3
```

## 仕様

| 文書 | 定めること |
|---|---|
| [Wire format](spec/wire-format.md) | 符号化、本体の行、エスケープ、安定性 |
| [Header](spec/header.md) | セッションの属性 |
| [Codebook](spec/codebook.md) | 出来事の種類と列 |
| [形式文法](spec/grammar.ebnf) | EBNF による構文 |
| [適合テスト](spec/conformance/README.md) | [`valid/`](spec/conformance/valid/) は受理し、[`invalid/`](spec/conformance/invalid/) は拒否する |

## 文書

- [AI のコーディングエージェント向けの案内](AGENTS.md)

MIT ライセンス。[LICENSE](LICENSE)
