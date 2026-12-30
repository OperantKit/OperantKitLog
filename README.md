# OperantKitLog (OKL)

:jp: [日本語版 README](README.ja.md)

**A specification for recording sessions of behavioral experiments.**

A session of operant or respondent conditioning is written to one text file as a sequence of events in time. One line is one event. Each file declares in its header how it is to be read.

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

This is a complete file. The header above `# ---` sets out the attributes of the session and the columns of each type of event. Each line below it gives the time in seconds, the type, and its columns, separated by tabs. `-` marks an absent value. [This file](spec/conformance/valid/01-minimal.txt)

## Properties

- **Self-describing.** Every type of event in the body, with its columns, is declared in the header of the same file. No outside schema is needed to read it.
- **Readable.** The file is UTF-8 text. It can be read, searched, and counted without special tools.
- **Extensible.** Types of your own can be declared and added. A reader that follows the header needs no change when types or optional columns are added.
- **Stable.** A change that breaks compatibility requires a new version line. [Stability contract](spec/wire-format.md#6-stability-contract)
- **Verifiable.** A [conformance suite](spec/conformance/README.md) holds files to accept and files to reject.

## Events

| Type | What it records |
|---|---|
| `response` | A response and its operandum |
| `reinforcer_start`, `reinforcer_end` | The start and end of a reinforcer |
| `stimulus_on`, `stimulus_off` | The start and end of a stimulus |
| `phase_enter`, `phase_exit` | The start and end of a phase |

A stimulus is recorded without naming a theoretical role such as CS or US, so that one record can be read from different theories. [Other types, and declaring your own](spec/codebook.md)

Phases bring the time outside a schedule into the record. Here, the experimenter ends a habituation phase at 60 seconds.

```text
0.0	phase_enter	habituation	-	-	-	-
12.5	response	0	-	-
60.0	phase_exit	habituation	experimenter
```

[The whole file](spec/conformance/valid/08-phase-ended-by.txt)

## Implementations

| Purpose | Implementation |
|---|---|
| Reading and writing in Python | [session-recorder](https://github.com/OperantKit/session-recorder) |
| Reading and writing in Rust | [session-recorder-rs](https://github.com/OperantKit/session-recorder-rs) |
| Figures and analysis | [session-analyzer](https://github.com/OperantKit/session-analyzer) |

```python
# pip install operantkit-session-recorder
from session_recorder import read_log

log = read_log("spec/conformance/valid/01-minimal.txt")
print(log.meta.session_name, [(e.timestamp, e.operandum) for e in log.events])
# minimal [(0.0, None), (1.5, None), (3.0, 0)]
```

Command-line tools work as well.

```bash
grep -v '^#' spec/conformance/valid/01-minimal.txt | awk -F'\t' '$2 == "response"' | wc -l   # 3
```

## Specification

| Document | What it defines |
|---|---|
| [Wire format](spec/wire-format.md) | Encoding, body lines, escaping, stability |
| [Header](spec/header.md) | Attributes of the session |
| [Codebook](spec/codebook.md) | Types of events and their columns |
| [Formal grammar](spec/grammar.ebnf) | The syntax in EBNF |
| [Conformance suite](spec/conformance/README.md) | [`valid/`](spec/conformance/valid/) is accepted, [`invalid/`](spec/conformance/invalid/) is rejected |

## Documents

- [Notes for AI coding agents](AGENTS.md)

MIT License. [LICENSE](LICENSE)
