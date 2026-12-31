# OKL v1 — Event codebook

> Status: Stable
> Companion to [`wire-format.md`](wire-format.md) and
> [`header.md`](header.md). Specifies the canonical event types and
> their fields, and how a file declares its own codebook.

## 1. Codebook declaration

The header `events:` section declares, for every event type the file
contains, the names and types of its positional payload columns.

```
# events:
#   response          : id:int operandum:int?
#   reinforcer_start  : id:int potency:float operandum:int?
#   reinforcer_end    : id:int operandum:int?
```

Each codebook line has the form:

```
<type_name> : <field_decl> [ <field_decl> ... ]
```

with each `<field_decl>` being:

```
<identifier> : <field_type> [?]
```

The `?` suffix marks the field optional. An optional field MAY appear
as the absent token `-` in body rows; a non-optional field MUST NOT.

Field types: `int`, `float`, `str`, `bool`. See
[`wire-format.md` §4](wire-format.md#4-body) for column encodings.

Codebook field order in the header determines the column order in the
body. Writers and readers MUST agree on this ordering through the
codebook itself, never through an out-of-band schema.

## 2. Canonical types

The following event types are *canonical* in OKL v1: every conformant
writer that emits events of these kinds MUST use the names and field
shapes below.

### `response`

A discrete operant response.

| Field       | Type   | Optional? | Meaning                                            |
|-------------|--------|-----------|----------------------------------------------------|
| `id`          | int    | no        | Sequential response id (0-based, monotonic)        |
| `operandum`   | int    | yes       | Operandum index for multi-operandum sessions       |
| `device_time` | float  | yes       | Time the apparatus itself stamped on the response, kept for the record only; the line's timestamp is always session time. Absent when the source has no clock of its own (virtual subjects, manual input) |

### `reinforcer_start`

The onset of a reinforcer delivery. This is the name for the onset of a
stimulus presentation as seen from the operant side, where the stimulus
is a consequence arranged by a schedule.

| Field       | Type   | Optional? | Meaning                                            |
|-------------|--------|-----------|----------------------------------------------------|
| `id`        | int    | no        | Sequential reinforcer id (0-based, monotonic)      |
| `potency`   | float  | no        | Reinforcer potency (1.0 by default)                |
| `operandum` | int    | yes       | Operandum index for multi-operandum sessions       |

### `reinforcer_end`

The offset of a reinforcer delivery (matching a previous `reinforcer_start`
by `id`).

| Field       | Type   | Optional? | Meaning                                            |
|-------------|--------|-----------|----------------------------------------------------|
| `id`        | int    | no        | Reinforcer id (matches the corresponding `reinforcer_start`) |
| `operandum` | int    | yes       | Operandum index for multi-operandum sessions       |

### `state_change`

A session-level state transition (e.g., `IDLE → RUNNING`).

| Field  | Type | Optional? | Meaning                |
|--------|------|-----------|------------------------|
| `from` | str  | no        | State name (`IDLE`, `RUNNING`, ...) |
| `to`   | str  | no        | State name              |

### `component_change`

A change of compound-schedule component (e.g., the active member of a
multiple / mix / chain / tand schedule).

| Field  | Type | Optional? | Meaning                |
|--------|------|-----------|------------------------|
| `from` | str  | no        | Component name          |
| `to`   | str  | no        | Component name          |

### `phase_enter`

The start of a phase, optionally annotated with a context (per the
`contingency-dsl` foundations of context).

| Field      | Type | Optional? | Meaning                                     |
|------------|------|-----------|---------------------------------------------|
| `label`    | str  | no        | Human-readable phase label                  |
| `name`     | str  | yes       | Context name (`A`, `B`, `room_a`, ...)      |
| `time`     | str  | yes       | Temporal context coordinate                 |
| `location` | str  | yes       | Spatial context coordinate                  |
| `cue`      | str  | yes       | Stimulus context coordinate                 |

### `phase_exit`

The end of a phase. Pairs with the most recent `phase_enter` of the
same `label`.

| Field      | Type | Optional? | Meaning                                     |
|------------|------|-----------|---------------------------------------------|
| `label`    | str  | no        | Phase label                                 |
| `ended_by` | str  | yes       | What ended the phase (values below). Absent when the writer does not record it |

Values of `ended_by`:

| Value          | The phase ended because                                       |
|----------------|---------------------------------------------------------------|
| `experimenter` | the person running the session ended it by an operation       |
| `time`         | a duration set in advance elapsed                             |
| `responses`    | a number of responses set in advance was reached              |
| `reinforcers`  | a number of reinforcers set in advance was reached            |

When several conditions were set, `ended_by` names the one that was met.
A writer MUST use these values for these reasons and MAY use another word
for any other reason. A reader MUST NOT reject a value it does not know.
A file whose codebook declares `phase_exit : label:str`, without
`ended_by`, stays valid; the field then reads as absent.

The field is on `phase_exit` only: a phase that follows directly started
for the reason the previous one ended. A change of component arranged by
the schedule itself is a `component_change`, not a phase boundary.

#### Phases without a schedule

A phase need not have a schedule. In a habituation period before the
session, for example, responses are recorded but have no arranged
consequence. In a log that records `state_change`, no schedule is in
effect before the first change to `RUNNING`, nor from a change to
`FINISHED` or `IDLE` until the next change to `RUNNING`; a phase that lies
wholly in such a stretch has no schedule. Its responses are ordinary
`response` lines and belong to the phase whose `phase_enter` and
`phase_exit` enclose them.

The header's `session_start` is the origin of the timestamps, not the
start of the schedule: the change from `IDLE` to `RUNNING` may come later.
[`08-phase-ended-by.txt`](conformance/valid/08-phase-ended-by.txt) shows
such a log.

### `stimulus_on`

The onset of a stimulus presentation, recorded without naming the role
the stimulus plays in any theory (reinforcer, US, CS, SD). Used by
respondent procedures such as delay conditioning, where the CS and the
US are presented by the session's clock rather than as a consequence of
a response.

| Field      | Type | Optional? | Meaning                                         |
|------------|------|-----------|-------------------------------------------------|
| `stimulus` | str  | no        | Stimulus label (`tone`, `light`, `food`, ...)   |

### `stimulus_off`

The offset of a stimulus presentation. Pairs with the most recent
`stimulus_on` of the same `stimulus`.

| Field      | Type | Optional? | Meaning                                         |
|------------|------|-----------|-------------------------------------------------|
| `stimulus` | str  | no        | Stimulus label (matches the `stimulus_on`)      |

## 3. Custom event types

A file MAY declare event types beyond the canonical set. Custom
declarations follow the same syntax (§1). A reader sees the
declarations in the header and parses the body rows accordingly.

A consumer that does not understand a declared custom type MAY skip
those rows, silently or with a warning, or raise an error.

A body row whose type is **not declared** makes the file invalid. A
reader MUST reject it by default. It MAY offer to skip such rows, with
or without a warning, when the caller explicitly asks for that.

## 4. Stability

- Adding a **new event type** to §2 is non-breaking.
- A new event type is added to §2 only together with an existing
  procedure that uses it, named in the type's description, and a
  `spec/conformance/valid/` fixture that contains it. Types that no
  existing procedure uses stay custom (§3).
- Adding a **new optional field** to an existing canonical type is
  non-breaking (consumers parse columns by codebook position; new
  optional columns at the end appear as extra `field?` declarations
  in the codebook).
- Renaming, reordering, removing, or changing the type of an existing
  canonical field is BREAKING and requires a new format version
  (`# OKL v2`).
