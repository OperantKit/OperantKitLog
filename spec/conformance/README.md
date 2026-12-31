# OKL v1 conformance fixtures

Authoritative golden examples of the OKL v1 wire format.

- [`valid/`](valid/) — files every conformant reader MUST accept and
  round-trip without modification.
- [`invalid/`](invalid/) — files every conformant reader MUST reject
  with a clear error. Each file breaks one rule and is otherwise
  well-formed:

| File | Violation | Rule |
|---|---|---|
| `01-missing-required-key.txt` | The required header key `session_start` is missing | [header.md](../header.md) §2 |
| `02-wrong-magic.txt` | The magic line declares an unknown format version | [wire-format.md](../wire-format.md) §2 |
| `03-column-count-mismatch.txt` | The codebook declares 2 columns for `response`, and the body line has 3 | [wire-format.md](../wire-format.md) §4 |
| `04-required-field-absent.txt` | The required field `id` is the absent token `-` | [wire-format.md](../wire-format.md) §4 |
| `05-unknown-event-type.txt` | A body line has the event type `mystery`, which the codebook does not declare | [codebook.md](../codebook.md) §3 |

A reader's test should check the reason of each rejection, not only that
the file is rejected.

Implementations exercise these fixtures via their own conformance
runner. The Python implementation in `session-recorder` runs them
through `tests/test_okl_conformance.py`. Future Rust / TS / JS
readers are expected to ship their own runner against the same
fixture set.

## Contributing fixtures

When adding a fixture:

1. Choose `valid/` or `invalid/` based on whether the file should
   parse without error.
2. For an `invalid/` fixture, break one rule only and add a row to the
   table above. Do not describe the violation inside the file: the
   header has no comment lines, so the description would be a second
   violation.
3. Update every implementation's runner so the new fixture is
   exercised.
