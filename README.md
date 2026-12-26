# PrColumnReceipt 1.0

[配布ZIPをダウンロード](./PrColumnReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Audit plain-text page and column layout changes around GNU pr. Changing the number of columns, page length, across/down orientation or page selection can move the same source lines to different page/row/column positions without changing their text. Declare observations to preserve and find a minimum permitted edit with exact native stdout and source-line placement evidence.

日本語（配布ZIP内: README.ja.md） · Evidence and validation（配布ZIP内: VALIDATION.md） · [MIT](LICENSE)

## Try offline

Existing trusted GNU pr **9.7**, LC_ALL=C and locale charmap ANSI_X3.4-1968, Python 3.10+ intended (3.12.16 verified). No installation, network, accounts, fees, prints, shell, arbitrary flags or native file operands. Fabricated ASCII snapshots only via stdin. Other versions/locales held.

    python3 -B pr_column.py plan examples/01-balanced-down-versus-across.json --out receipt.json --export replay
    python3 -B pr_column.py check examples/01-balanced-down-versus-across.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir actual-pr > actual.json
    cmp actual.json replay/trace.json
    cmp actual-pr/Main.txt replay/Main.txt

Fresh output paths only. In the first example A through E fill one three-column two-row page. Down balances columns lengths 2,2,1, producing A|C|E LF B|D LF. Across produces A|B|C LF D|E LF. One permitted edit restores original output and provenance. See examples/index.json and walkthrough/.

## Fixed native mode and boundary semantics

- Single stdin; always --omit-header (-t), --join-lines (-J), --output-tabs with a **space character and width1** (one fixed output whitespace policy), explicit --sep-string, columns/length/page range. No headers/footer/timestamps, form feeds, line numbering, multiple inputs, alignment or truncation by normal page width. This is a deterministic text layout audit, not a physical print interface.
- Input records are LF-separated; a final nonempty fragment without LF is one record. Empty input has zero records. Real empty records (including repeated LF) are preserved as grid cells; a missing last cell is not a record and no extra separator is inserted for it. Output row always LF-terminated, no header or padding to fill the page.
- A data page holds columns×length records except last partial page. Across fills rows left-to-right; down divides each page's actual record count among columns. Column lengths are floor(n/columns) plus one for first n mod columns, then reading down and across by row. A partial last page is balanced across columns, not naively filled to full height first. Pages and column positions are explicitly tracked, not inferred by splitting stdout on separator.
- The fixed output-tabs policy emits spaces rather than tab compression. In tested native mode, internal cell spaces remain while trailing spaces from the **last existing cell of each output row** are trimmed (including one-column mode). Separator is emitted between actual cells; a separator containing spaces can remain even when the last cell is empty. Empty rendered cell can therefore represent a real empty or all-space source line. No width truncation: a long line remains whole under -J.
- Page numbering is one-based; model data-page count excludes empty attempted EOF page. Observed GNU diagnostic counter: at least one even for empty input; if final page is exactly full and input ends LF, one attempted empty page can be counted beyond data pages. A range starting there may succeed with no stdout. Same exactly-full input without final LF has no extra attempted page. --pages starting beyond that counter gives **rc0 warning** and no output; this tool withholds it rather than treating rc0 as success. Last-page bound beyond end alone is not warning. Data-page and native diagnostic-counter observations separate.
- Native stdout can be identical for repeated equal lines or different page boundaries, especially with no page markers and empty separator. The independent layout model preserves ordinal identities and cell/row spans and verifies exact output. Matching stdout does not independently prove identity when identical input content is ambiguous; identity is based on the declared, independently calculated allocation model.

## Contract

Exact version, steps, fixtures, views:

    {
      "version":1,
      "steps":[{
        "old":{"source":"A","columns":3,"length":2,"across":false,"first_page":1,"last_page":null,"separator_hex":"7c","locale":"C"},
        "choices":[
          {"source":"A","columns":3,"length":2,"across":true,"first_page":1,"last_page":null,"separator_hex":"7c","locale":"C"},
          {"source":"A","columns":3,"length":2,"across":false,"first_page":1,"last_page":null,"separator_hex":"7c","locale":"C"}
        ]
      }],
      "fixtures":{"Main":{"streams":{"A":"410a420a430a440a450a","B":"","C":"","S":"","O":""},"probes":["0a","7c"]}},
      "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"output_hex","target":"old"}]
    }

Integer version1; steps1–48 each old and choices1–5 distinct permitted, choice0 initial candidate; old not auto-permitted. Fixtures1–6 exact streams/probes. A/B/C/S/O even lowercase hex, each ≤128 bytes, total≤512; decoded bytes LF or printable ASCII 0x20–7e only (no tab/CR/FF/NUL/UTF-8). Probes0–16 distinct nonempty lowercase hex1–8 bytes. Contract IDs ASCII letter then up to31 ASCII alphanumeric/underscore/hyphen. UTF-8 JSON6,000,000 byte limit; duplicate/unknown keys, wrong types and nonfinite constants rejected.

Policy exact eight keys: source A/B/C/S/O; columns integer1–6; length integer1–12; across Boolean (must be false for one column); first_page integer1–64; last_page null or integer≥first_page and ≤64; separator_hex even lowercase hex0–4 printable ASCII bytes only (empty allowed); locale C. All streams remain fixed, each stage independently lays out one selected synthetic snapshot; stage0 empty baseline. No prior output chaining. Max4,096 output bytes per stage, no truncation.

## Observations and provenance

state/status/output_hex/size/valid_utf8/lf_count/nul_count/counts/count/parts/input_line_count/page_count/native_reported_page_count/page_layouts/selected_pages/positions/selected_positions/written_ids/omitted_ids/row_ids/cell_spans/row_count/trimmed_spaces/empty_cells/diagnostic/unsafe_hex.

Parts retain source slot, input_hex, input_lines (zero-based id, raw_hex without LF, source span excluding LF, lf flag), resolved policy, all data pages with row_ids, per-column lengths including absent columns, selected flag and output_span for selected page only. page_layouts contains row ID matrix even omitted pages; selected_pages is data-page IDs. positions is a list indexed by original line ID, each [one-based page, zero-based row, zero-based column]; selected_positions same but null for omitted. written_ids actual output row-major source IDs, omitted_ids in original order. output_rows retain page,row,line_ids and output_span (includes LF), cells with source id/column/input_span/output_span/rendered_hex/trimmed_spaces/separator_before_span. All byte spans zero-based half-open; a real empty rendered cell gets a zero-width span, absent cell has no entry. cell_spans indexed by source line (null when omitted). row_count selected rows, trimmed_spaces removed trailing space bytes, empty_cells zero-width **real** output cells. native_reported_page_count is modeled diagnostic counter corroborated when range warning occurs, not an extra data-page assertion. Exact byte equality verifies the rendered model; no native internal page instrumentation. Mismatch/diagnostic data is retained without safe output.

Views1–60 unique IDs, at least one hard. id,fixture,stage,metric,target (+probe for count). old preserves old, candidate preserves initial candidate, soft ranking only. Exact equality including order. Lock positions/page_layouts for physical ordinal placement, written_ids/selected_positions for selection, row_ids for grouping, cell_spans for emitted offsets, output_hex for exact text. Count metric nonoverlapping byte occurrences.

## Minimal edit and fail-closed replay

Reference/current checked first. Native byte/diagnostic mismatch or unsupported runtime ⇒ hold_native. Old warning/invalid native output ⇒ hold_reference_invalid; initial warned candidate can be repaired by a safe permitted alternative. Old/current scope ⇒ hold_reference_limit. Other invalid/limit choices excluded. Search at increasing changed-site count, complete entire first feasible depth, then minimize number of changed observations from initial candidate, then lexicographic vector. --cap1–10,000 includes initial candidate, old not counted. Incomplete depth hold_cap, all infeasible hold_infeasible. Per native timeout4 seconds, no overall guarantee.

Exit0 match/repair, 3 hold, 2 invalid contract/I/O/check/receipt bound. Receipt includes canonical contract SHA256, runtime, old/candidate evidence, hard targets and selected policies only on success. check regenerates entire receipt including holds (not a signature). Successful export standalone replay.py, recipe/trace/observations JSON, final stage raw .txt per fixture, intermediate outputs retained in trace. Standalone re-invokes native and writes no .txt when any stage held. New output names only, raw inputs/outputs retained, use fabricated data only.

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

Bounded GNU 9.7/C, headerless joined text only. No physical print, desktop app, arbitrary file, alignment/truncation modes, Unicode widths, other runtimes, large file, market or security guarantees. See VALIDATION.md.

Copyright: PrColumnReceipt contributors. MIT planner/replay scaffold adapted through FmtParagraphReceipt, TsortTieReceipt, SeqEndpointReceipt, DumpRowReceipt, BaseFrameReceipt, JoinFieldReceipt, WordShapeReceipt, NumfmtScaleReceipt, UniqRunReceipt, TabStopReceipt, FoldColumnReceipt, TacBoundaryReceipt and TailWindowReceipt; inherited notices retained.
