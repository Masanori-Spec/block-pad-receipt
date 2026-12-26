# BlockPadReceipt

[配布ZIPをダウンロード](./BlockPadReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Review fixed-record conversions before line content or record identity is lost.** Free offline Python CLI · MIT · optional actual GNU dd consumer.

日本語（配布ZIP内: `README.ja.md`） · Primary evidence and checks（配布ZIP内: `VALIDATION.md`）

## Why

GNU dd conv=block with cbs=3 transforms a line ABCDE plus LF into ABC, discarding the last two bytes. conv=unblock removes trailing ASCII spaces and supplies LF, so the original length and whether the terminal newline existed are not recoverable from that output alone. Repeatedly invoking unblock on transport chunks rather than on the complete wire stream can also split a fixed record or combine records. Even if two all-space records yield exactly two empty lines, the reader's byte ranges can be wrong.

BlockPadReceipt checks byte-level source records, a shared writer conversion width, independent readers and each route's explicit content/framing requirements. It selects the smallest permitted change to writer cbs, reader cbs or continuous/chunk mode, emits fixed-record bytes and records the original line lengths, terminal-newline flags and truncated suffixes so the original can be reconstructed exactly. It does not alter any existing input or use dd for raw devices.

## Try

Python 3.10+ standard library. Optional consumer requires an already installed GNU dd (tested coreutils 9.7). No package install, account, network or service. Unzip and use new filenames:

    python block_pad.py plan examples/01-width-and-chunk-repair/contract.json --output review.json
    python block_pad.py check examples/01-width-and-chunk-repair/contract.json review.json
    python block_pad.py emit examples/01-width-and-chunk-repair/contract.json review.json g s --output fixed.bin
    python consume_dd.py review.json g q fixed.bin --output received.bin
    python block_pad.py restore review.json g s fixed.bin --output restored.bin

The example needs three changes: writer cbs 3→5, reader cbs 3→5, and independently unblocking 2-byte chunks → continuous stream. The actual GNU consumer reads fixed.bin through stdin and returns the agreed trimmed records. Restored.bin exactly matches the original g-s-source.bin, including trailing spaces and missing final LF. The prefix example explicitly approves truncation for delivery and keeps the discarded suffix in the journal.

Exit codes: plan 0 ready (matches/repair), 2 hold, 1 invalid input/file error. Plan prints diagnostic receipt; a hold produces no ready file or emit/restore journal even if another group is locally feasible. Check rederives the whole ready receipt, ignoring only JSON formatting/key order. Emit rechecks it and writes new bytes. Restore requires the original emitted fixed bytes (external file), checks size and SHA-256, reconstructs the source and replays writer conversion. Another file's bytes or a tampered journal is rejected. The optional GNU consumer returns 0 only if its output agrees; 1 for mismatch/error. Outputs use exclusive creation, but a shell redirection can overwrite a file and interrupted writes can leave partial output. dd itself is invoked with numerical cbs and conversion arguments, through stdin/stdout **only**, never with a file or device operand.

## Contract

    {
      "groups": [{
        "id":"g",
        "writer_cbs":3,
        "allowed_writer_cbs":[5],
        "readers":[{
          "id":"r","cbs":3,"allowed_cbs":[5],
          "mode":"chunks","allowed_mode":["stream"]
        }],
        "streams":[{"id":"s","hex":"61626320200a6c617374"}],
        "routes":[{
          "id":"q","reader":"r","stream":"s","chunk_size":2,
          "allow_partial":false,
          "requirements":[{"mode":"trim","limit":null},{"mode":"trim","limit":null}]
        }]
      }]
    }

- Every group shares a writer cbs across its streams. Each reader has its own current cbs and mode, shared across routes using that reader. Current settings always remain available; explicit allowed lists add alternatives. Empty lists lock settings. Each changed writer width, reader width or reader mode costs one. Widths are integer bytes 1..256, with at most 16 entries per allowed-width list.
- Stream hex is lowercase complete byte hex. Split at byte 0A (LF), keeping blank records, trailing spaces, CR and NUL bytes as data. A terminal LF does not create an extra empty record; a nonempty terminal segment without LF is one record; empty input has zero records. A source record is restricted to 4096 content bytes. The producer processes the whole input continuously and emits min(length,cbs) prefix bytes plus ASCII spaces (20 hex) to cbs, never writes the LF itself. A truncation is permitted only insofar as all route requirements are satisfied; it is explicitly recorded.
- Route reader/stream reference known IDs. chunk_size 1..4096 bytes defines fixed partitions from wire offset zero when mode=chunks. stream means one uninterrupted unblock conversion, independent of OS input/output buffer sizes and ignoring chunk_size. chunks means a separate unblock invocation for each transport partition, restarting conversion at that boundary. It does not describe arbitrary I/O short-read boundaries within a single dd invocation. Each reader block (including any final partial block) has only trailing 20 hex spaces removed, then LF appended.
- Every source record needs one ordered reader record consuming exactly its entire writer record byte range; a reader must not combine or split these bytes, even if concatenated text agrees. allow_partial=false requires full reader cbs for all reader blocks; true permits a reader block shorter than its cbs if it still exactly consumes one whole writer record. Thus a larger reader cbs may be valid when input is partitioned precisely into individual writer records and partial is allowed. Empty streams provide no framing evidence.
- requirements: one per source record (ordered, count must match). exact expects original line content plus its original terminating LF if present. With original trailing spaces or a missing final LF, exact is generally impossible through unblock. trim explicitly expects original content with only trailing ASCII spaces stripped plus LF. prefix explicitly expects first limit bytes of the original content, then strips trailing spaces and appends LF; limit integer 0..4096, permitted truncation only as prescribed. exact/trim require limit null. Prefix operates on bytes, not Unicode characters, so choose byte boundaries appropriately.
- Bounds: up to 16 groups, 16 readers and 16 streams each, 32 routes/group, 128 records/stream, total 16,384 source bytes, 512 source records, 128 routes, 1,024 total source-record appearances summed across routes. Every reader and stream must be used. IDs 1..40 ASCII alphanumeric/dot/underscore/hyphen, initially alphanumeric, unique within their scope. Unknown/duplicate JSON keys, type/range errors and requirement-count mismatch rejected. JSON input <=24MB.

## Exact decision

For every permitted writer width, construct the fixed byte blocks; for each reader evaluate its permitted width/mode combinations against every route it serves. Require one-to-one byte-span lineage and exact declared content. Given the writer width, each reader's constraints are independent; pick that reader's minimum change count, tie smaller width then stream before chunks. Add the writer change and pick smallest total, smaller writer width on a tie. Sum independent group costs. This is an exact minimum of changed settings within the declared family, not a bandwidth/storage optimization. A hold means no authorized setting combination could satisfy all routes for these data.

Receipt shows profile/route failures, baseline and selected reader record counts, partial counts, origin alignment, actual/expected output hex and first 16 reader spans with source-record memberships and chunk origin. Text equality without alignment is explicitly visible (example 11). All-space/trailing data and empty streams can hide conversion differences; readiness applies to supplied data and fixed chunk assumptions, not arbitrary future streams.

## Reversible evidence

The output is a stream of fixed records without embedded delimiters. Journal records for every line the original content length, original LF flag and only the truncated suffix. Restoration takes the known prefix length from the original fixed block (checks that remaining bytes are spaces), adds the saved suffix and the original LF only if present. Both original and wire SHA-256 and writer replay must agree. The full receipt includes wire bytes and their hashes as well as diagnostics; contain it as sensitively as the original content. The journal is not compression, encryption or a signature. One accepted partial reader does not alter source reconstruction: original writer record boundaries remain the proof basis.

## Verify and limits

In a fresh extraction rename bundled examples first to regenerate. Pure oracle only needs Python. Other checks use the installed GNU dd program on synthetic stdin/stdout.

    python -B tests/oracle.py --pure
    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/fixtures.py

36 synthetic contracts, native block/unblock file handoffs and exact source restorations are included. No ASCII/EBCDIC conversion, swab, sync, error recovery, sparse/device I/O, arbitrary command execution, character encoding validation, CRLF normalization, real production files or Unicode-aware text semantics. GNU dd behavior tested on Linux coreutils 9.7; other implementations and actual deployment are unverified.
