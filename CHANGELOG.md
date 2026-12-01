# Changelog

## v0.1.37 - manifest correction

- Correct the published file manifest after the v0.1.36 release; no code behavior changed from v0.1.36.

## v0.1.36 - numpad slash and keypad text identity

- CSI-u keypad keycodes now preserve their printable text: numpad slash, dot, asterisk, minus, plus and equals resolve to `/`, `.`, `*`, `-`, `+` and `=` instead of private-use rune glyphs.
- Added parser regressions for extended-key keypad codepoints and preserved the existing printable Unicode behavior.

## v0.1.35 — exact clipboard text from PowerShell

- Windows and WSL clipboard reads now write raw text with `Console.Write`, avoiding the CRLF PowerShell appends to pipeline output. Intentional trailing newlines are preserved.
- Regression executes the real PowerShell helper with an isolated clipboard-source stub; no user clipboard is changed.

## v0.1.34 — bounded clipboard reads and honest size refusals

- clipboard reads are now capped **while the helper runs**: `runClipboardToolOutputLimited` stops storing a helper's stdout at the read limit instead of buffering it to EOF with `Output()` and comparing lengths afterwards, so the 8 MiB bound the text and image readers document is a real bound on memory rather than only on the value returned. A helper that keeps printing is stopped by the closed read end (SIGPIPE) or by the read deadline, and the existing "exceeds read limit" report is unchanged;
- an image that is too large is no longer reported as an empty clipboard: `errClipboardImageTooLarge` separates "the clipboard holds an image over the 8 MiB limit" from `ErrNoClipboardImage`, so a large screenshot is reported as the refusal it is instead of making the caller fall back to a text paste of nothing. The refusal names the limit and the tool, never a truncated length as if it were the image's size;
- `scripts/check-version.sh` now also fails when the documents disagree about the latest published version. `v0.1.33` bumped `docs/PORT_STATUS.md:7` and left the release-boundary line naming `v0.1.32`, which is the second time this drift shipped; `docs/RELEASE.md`'s tag examples are now `vX.Y.Z` placeholders so the checklist cannot model reusing a published tag.

## v0.1.33 — clipboard images for terminal applications

- `ReadClipboardImageSync` reads an IMAGE from the locally reachable clipboard after an explicit application gesture, so a screenshot can be pasted into a terminal application instead of being lost: no terminal protocol carries image data, and the text reader could only ever see the empty string a text clipboard returns for one. It returns the new `ClipboardImage{Data, MIME, Name}` — the encoded bytes, the media type derived from the bytes rather than from the route, and an optional operator-facing file-name hint taken from the clipboard's own file list;
- `ErrNoClipboardImage` separates "the clipboard was reached and holds no image" from "this host cannot read a clipboard image at all". A caller that pastes only when the gesture produced an image (and falls back to text otherwise) needs that distinction, and the text reader's own policy is preserved: with no clipboard client installed the report is still `no native clipboard utility installed (install wl-clipboard, xclip or xsel)`, and a client that exists and fails is named rather than skipped;
- the Windows route drives one non-interactive `powershell.exe` in a single-threaded apartment, asks for the clipboard image, re-encodes whatever it held as PNG and prints two lines - the name hint and the base64 payload. The exit code carries "no image" (3), so an empty image clipboard is never confused with a broken helper; a route that did not find `powershell.exe` reports the missing route instead of an empty clipboard;
- the same script serves the WSL bridge, tried after `wl-paste`/`xclip` so a real desktop never pays for it and a WSL session gets the only clipboard that exists there; base64, and not raw bytes, because a child process' stdout is the one channel that needs no Windows-to-WSL path translation;
- every read is bounded before it is decoded (the transport is size-checked against the base64 inflation, and the decoded bytes against the same 8 MiB limit the text reader uses), the clipboard-provided name is reduced to a plain base name before it is offered as a hint, and reads are refused across SSH exactly as native copies are: that clipboard belongs to the machine the user is sitting at;
- the route logic was restructured so its exit codes are a normalized value rather than a process API, which is what lets the Windows and Linux routes - their ordering, their no-image answers and their fallbacks - be tested deterministically on a host with no clipboard at all; the regressions live in `internal/engine/clipboard_image_test.go`;
- no existing exported name changed and the text clipboard routes are untouched.

## v0.1.32 — terminal output integrity and the clipboard selection boundary

- `Runtime.WriteRaw` and `Renderer.WriteFrame` now normalise a short write (`n < len(s)` with a nil error) into `io.ErrShortWrite` through the new `writeFullString` helper. The `io.Writer` contract forbids that combination, but `io.WriteString` does not enforce it, so a truncated frame or lifecycle/title/clipboard sequence used to be reported as delivered while the renderer published it as the physical screen state: the next render diffed against a screen that was never reached and the missing bytes stayed missing;
- because the check lives in `WriteRaw`, every consumer of the out-of-band write path is covered (frames, lifecycle sequences, title, notifications, clipboard). The recovery path already existed: `Runtime.Render` and `Renderer.WriteFrame` invalidate the incremental renderer on any write error, so the next frame is a full repaint instead of a diff. A writer that keeps short-writing still returns an error, which now propagates instead of being swallowed;
- `Runtime.CopySelection` returns `clipboard sequence requires a terminal output writer` when there is an OSC 52 sequence to emit and the runtime has no output writer, and no longer clears the selection on that path. Previously the emission was skipped silently, success was reported and the selection was dropped, which in an SSH session without a writer lost the only copy of the text; the error is checked before the cleanup, so the writer-present path (including `clear=true`) keeps its behaviour;
- `CopySelectionOnRelease` is unchanged: it passes `clear=false` and keeps ignoring the error, so the release path never loses the selection;
- no exported signature changed and no public API was removed; the OSC 52, tmux and native clipboard routes are untouched;
- adversarial regressions added in `internal/engine/runtime_short_write_adversarial_test.go` and `internal/engine/selection_clipboard_missing_output_adversarial_test.go`, with the reports and the pre-fix failure evidence under `docs/bugs/`.

## v0.1.31 — a native Linux desktop reports the missing clipboard tool, not the Windows bridge

- `CopyNativeClipboard` and `ReadClipboardSync` on linux now separate "not installed" from "installed and failed": a candidate missing from PATH was never attempted, so it is no longer the error the caller sees. With no clipboard client at all the report is `no native clipboard utility installed (install wl-clipboard, xclip or xsel)`, which is exactly the native-desktop case - X11 and Wayland expose no clipboard without a client tool;
- the previous report was the LookPath error of the last candidate, which on a native desktop is the WSL-only `powershell.exe`: copying from the TUI printed `native clipboard: exec: "powershell.exe": executable file not found in $PATH`, a Windows executable that host never had, with no hint at the remedy. The bridge itself is untouched - `clip.exe` and `powershell.exe` still win as candidates whenever they exist, so WSL copying keeps working;
- an installed utility that really fails is now named (`xclip: exit status 1`), so a broken client is no longer indistinguishable from an absent bridge;
- no public API change and no change to the OSC 52 or tmux routes;

## v0.1.30 — generated API synchronized

- synchronize the generated root facade with the deterministic generator ordering;
- retain the `ReadClipboardSync` public export while making the policy gate reproducible.

## v0.1.29 — reliable no-select controls and clipboard gestures

- preserve rapid application clicks on `NoSelect` surfaces instead of treating the second click as text selection;
- expose bounded native clipboard reads for right-click paste, while retaining the existing selection-copy path;
- keep the runtime's click, selection and keyboard behavior deterministic across terminal and WSL clipboard paths;
- publish the manifest for every tracked source file so release policy checks validate the exact tree.

## v0.1.25 — memoised container measurement

- memoise a container's intrinsic measurement instead of re-walking it: `measureNode` cached only `NodeText`/`NodeRawANSI`, so a `Box`, a `ScrollBox` and the root re-ran `measureFlowContent` over their whole subtree on every measurement, and the parent's flex pass measures all of its children before the incremental prune in `layoutNode` can skip any of them - a footer `Text` update still cost O(transcript) of measuring, the half of PERF-001 that v0.1.24's pruning of the layout walk could not reach. `Node.flowCache` now memoises the non-text branch of `measureNode`, keyed on the exact available space and on `Node.measureEpoch`, which `MarkDirty` bumps on the mutated node and on every ancestor;
- invalidate on an epoch, not on `Node.subtreeGeomDirty`: a layout pass clears that flag whenever it visits a node, and the root is not measured at all in fullscreen mode, so a mutation followed by a fullscreen pass would clear the flag and leave the root's stale entry behind for the next natural-height pass, which then reports the pre-mutation height. `TestFlowMeasureCacheRootMeasuredOnlyOutsideFullscreen` drives exactly that sequence, and it is why the entry carries its own counter. `measureEpoch` is deliberately not `Node.generation`, which only bumps on an ancestor that was still clean and would miss a second mutation made before the first was visited;
- keep paint-only mutations out of the cache: `SetTextStyle` and scrolling change neither the epoch nor the key, so they keep the entries they cannot have changed (`TestFlowMeasureCachePaintOnlyMutationKeepsEntries`), and a resize with no mutation in between re-uses them as well (`TestFlowMeasureCacheResizeWithoutMutation`);
- bound the table, keep a miss cheap: every container memoises a fixed eight entries (`nodeFlowMeasureSlots`, a fixed array so a slot costs no slice header) and evicts oldest first, and a lookup serves only an exact `(epoch, availW, availH)` match, so exceeding the cap costs a recompute and never a wrong result. `TestFlowMeasureCacheKeySetIsBounded` records the keys a container really sees - 2 per container in the transcript shapes of the benchmarks, 3 in natural-height mode and 5 in a deeply nested auto-sized tree - and `TestFlowMeasureCacheAlternatesFlexAvails` alternates the two spaces the flex path uses and requires each to be served under its own key, then pushes five keys past the cap and requires every one of them, after the table has wrapped, to still return what a cold measurement returns;
- measured against the published tree, same host and same command (`go test ./internal/engine -run '^$' -bench BenchmarkTextUpdate -benchtime=200x`, AMD Ryzen 7 5800H, Go 1.26.2, v0.1.24 built from `git archive 5f34694`): the layout pass after a footer update drops from 59.9/551.4/2263.3 us to 4.5/5.2/11.1 us at n=20/200/800, 203x at n=800, and the pass stops allocating with the transcript - 6394 allocs and 206270 B at n=800 become 22 allocs and 708 B at every n. The fullscreen frame at n=800 drops from 3018.2 us to 682.1 us against a 664.3 us no-mutation floor (4.53x the floor becomes 1.03x), and the non-fullscreen frame at n=800 stays paint-bound at 27133.7 us against a 27530 us floor, which is what `BenchmarkTextUpdateFrameCost` keeps recording. The pass is not free: a second run of the same pair measured 9.3 us at n=800, and what remains there is dominated by `rebuildLayoutIndexes`, the full-tree walk every pass already performed (4.8-5.4 us at n=800 against 0.13 us at n=20), not by measuring;
- the adversarial case is a stale entry rather than a slow one: `TestFlowMeasureCacheStaleEntryAdversarial` mutates 22 ways (longer, shorter and multiline text; width, padding, gap, flex, position and display of a child; `Append`, `Remove`, `SetChildren`; two mutations with no pass between them; an auto-sized ancestor with a fixed sibling) and requires every measurement to agree with a twin that reaches the same state from scratch, while `TestFlowMeasureCacheServesRepeatedMeasurement` pins the saving itself (the repeated measurement walks one node where the first walks the subtree). `TestIncrementalLayoutProperty` gains a deep auto-sized tree shape whose 300 random mutations prune 213 passes and measure fewer nodes than the cold twin in 286 of them;
- no public API change and `go generate` leaves `api.go` untouched;

## v0.1.24 — incremental layout on content updates

- stop re-laying out a whole tree when one leaf's text changes: `Node.MarkDirty` walked the mutated node and its ancestors setting `layoutDirty`, and `ComputeLayout` reused the cached layout only while nothing in the tree was dirty, so a single spinner tick on a footer `Text` re-measured and re-wrapped every node and made a frame cost O(transcript). `MarkDirty` now marks the ancestor chain with a new `Node.subtreeGeomDirty`, and `layoutNode` leaves a subtree untouched when the rect its parent assigned and the rect it already holds agree and no node below it is geometrically dirty. Paint-only invalidation stays paint-only: `markPaintDirty` deliberately does not set the flag, so a style change still skips the layout pass entirely;
- keep the scroll bookkeeping of a skipped subtree correct: a pruned `ScrollBox` is never walked, so the `updateScrollState` call that `layoutNode` performs in place would be lost. `drainSkippedScroll` applies it once after the pass to exactly the scroll nodes the pass did not reach (each node records the pass stamp, so a scroll node is still updated exactly once per pass), and it skips the nodes the pass could never have updated - detached, under `DisplayNone`, or text content - so a pruned pass stays observationally identical to the full pass it stands in for;
- measured with `BenchmarkTextUpdateFrameCost*`, `BenchmarkTextUpdateFrameCostAltScreen` and `BenchmarkTextUpdateLayoutPassCost` (transcript-shaped tree: header plus a `ScrollBox` of n entries plus a footer, one frame per same-width footer update, AMD Ryzen 7 5800H, Go 1.26.2, `-benchtime=300x`): the layout pass after a footer update drops from 128.4/1236.7/5107.1 us to 52.1/526.3/2201.6 us at n=20/200/800, and a fullscreen frame from 863.7/2045.6/5877.7 us to 762.1/1222.6/2967.4 us - 2.0x at n=800. The prune is visible as a node count too: `TestIncrementalLayoutEquivalence` records a first pass over 206 nodes (n=200) and 806 nodes (n=800) against 5 nodes for the pass after the footer edit;
- the prune does not make a frame free, and the benchmarks record what it cannot remove: intrinsic measurement is still not memoised for containers (`measureNode` caches only text nodes, so a `Box`/`ScrollBox` re-walks its subtree through `measureFlowContent` whenever the flex pass measures it), and outside fullscreen the renderer sizes the screen to the laid-out content, where paint/diff is O(content) - `BenchmarkTextUpdateFrameCost/n=800` moves only from 32.6 ms to 29.6 ms per frame against the 27.1 ms no-mutation floor. `BenchmarkTextUpdateFrameCostNoMutation` is committed as that floor and `BenchmarkTextUpdateFrameCostAltScreen` as the ceiling the next change can raise;
- pin the equivalence rather than the speed: `TestIncrementalLayoutEquivalence` lays out a tree mutated in place and a twin that reaches the same state from scratch over 23 mutation cases (same-width and re-wrapping text, `RawANSI`, button state, `DisplayNone` round trip, append/remove, relative and absolute children, the four scroll drain paths, and a previously pruned subtree that has to repropagate) and requires identical rects, content rects, scroll state and `childrenLinearY`; `TestIncrementalLayoutProperty` drives 400 deterministic pseudo-random mutations, three viewport sizes included, through the public mutation API and compares every step against a full pass used as the oracle; `TestIncrementalLayoutScrollDrainInFullPass`, `TestIncrementalLayoutPaintOnlyDoesNotRelayout` and `TestIncrementalLayoutMutationProperty` cover the three ways the prune itself could rot - a drain that loses a scroll update, a paint-only change that starts walking the tree, and a mutation aimed at the child the previous pass pruned;
- no public API change and `go generate` leaves `api.go` untouched;

## v0.1.23 — fullscreen recovery after focus and idle

- Repaint unchanged fullscreen content after terminal focus returns or input resumes after the configured idle gap. This repairs stale cells after screen locks, overlays and window restoration without re-entering the alternate screen; normal frames still use incremental rendering. Inline output retains its relative cursor anchor and is not reprinted on focus recovery.

## v0.1.22 — word-boundary wrapping in paint

- `RawANSI` paint advanced cell by cell and broke at the first grapheme that did not fit, so it disagreed with the wrap producer the layout had measured the node with: it emitted rows the layout never granted and sliced a word at the column edge, cutting the tail of a long word on resize. Paint now consumes the same `cachedWrappedText` rows `MeasureText` measures with, so a resize moves the whole word to the next row, and the soft-wrap markers come from the produced lines rather than from where paint happened to break. `TestRawANSIWrapBreaksBetweenWords` pins the boundary case;
- the ANSI parse cache is keyed by width and wrap mode for the same reason: the same text at a different width is a different layout, not a cache hit;

## v0.1.21 — managed selection and one clipboard policy

- `Runtime.CopySelectionOnRelease` copies a completed drag through the clipboard policy without clearing the visual selection. It is opt-in and defaults to the previous behaviour, and it is what lets an application keep mouse reporting enabled - and therefore keep wheel and click input - while a drag still reaches the clipboard on terminals whose native selection mouse reporting has disabled. `TestCopySelectionOnReleasePreservesSelectionAndWritesClipboard` pins both the clipboard write and the retained highlight, and `CopySelection` remains the path a key binding can call;
- the Windows/WSL write now encodes UTF-16LE for `clip.exe` instead of piping UTF-8, which `clip.exe` could accept while corrupting non-ASCII characters, and the PowerShell fallback reads stdin as UTF-8 with `$ErrorActionPreference='Stop'` instead of relying on the console default. The Linux candidate order (`wl-copy`/`xclip`/`xsel` first, Windows bridge last) and the SSH refusal are unchanged, so `TestNativeClipboardUsesTheWindowsBridgeOnWSL`, `TestNativeClipboardPrefersTheLocalToolOverTheBridge` and `TestNativeClipboardRefusesAcrossSSHIncludingTheBridge` keep their contract;
- a selection that crosses physical rows no longer picks up a no-select pane's cells, and `TestNoSelectPaneIsExcludedFromCrossRowSelection` pins the cross-row boundary that a multiline copy depends on;

## v0.1.20 — resize re-wrap performance

- stop re-tokenizing escape-free rows: `restoreVisualStateAcrossRows` reopened and closed the inherited terminal state of every wrapped row, which required a full grapheme segmentation pass per row even when no row contained an escape sequence. Rows without ESC cannot carry visual state, so the pass now returns them untouched. Measured on a 200-entry transcript (1024 bytes per entry, 120x40, one width step): 398.8-404.6 ms per resize before, 52.7-55.3 ms after;
- add a printable-ASCII row producer: a line whose bytes are all 0x20-0x7e has no escapes to strip, no tab stops to expand and no zero-width control bytes, so `hardWrapLine` now wraps it by scanning bytes and slicing the source line instead of building a token per grapheme. `MeasureText` on a 1024-byte entry drops from about 480-507 us to about 4 us per call, and the same differential treatment applies: `TestWrapPlainASCIIMatchesTokenPath` compares the byte path against the token path over 8,400 randomized and targeted inputs (space runs at both boundaries, empty words, overlong words, widths at and below the word length) and requires byte-identical rows;
- make one row-producing helper serve both wrap and measure: `MeasureText` wrapped into a string, split it again and re-measured every row, re-deriving on the layout hot path exactly what the wrap pass had already computed. `WrapText`, `WrapTextLines` and `MeasureText` now share `wrappedRows`; `TestMeasureTextMatchesWrapDerivedRows` and `TestWrapTextLinesMatchesLegacyDerivation` pin the previous height/width and soft-wrap bitmap derivations over a corpus of ASCII, ANSI, tab, CRLF, CJK and emoji input;
- add `BenchmarkWrapPlainASCII`, `BenchmarkMeasureTextPlainASCII`, `BenchmarkMeasureTextTranscript`, `BenchmarkWrapStyledASCII` and `BenchmarkRendererResizeLongTranscript`, which are measurably slow on the previous tree (604 us, 559 us, 102.5 ms, 572 us and 314 ms/op respectively; 4.7 us, 5.0 us, 0.84 ms, 595 us and 58 ms/op after) so the plain-text fast path cannot be dropped silently, while the styled-line benchmark stays as the control for the token path;
- bound the two tab/wrap performance regressions by a deadline instead of checking elapsed time after the call returns: on the quadratic implementation they now fail within 30 s each with a clear diagnostic, where they previously blocked for roughly 75 minutes before reporting (or tripped a CI job timeout);
- advance the release-checklist tag example to the next version, which had been left pointing at an already-published tag while the header named a newer one;

## v0.1.19 — synchronous clipboard result

- `SetClipboardSync` awaits the native clipboard write and reports whether it happened. `SetClipboard`'s native write is fire-and-forget, so its returned path says which route *exists*, not that the text arrived: a caller that told the operator "copied" could be wrong, which is exactly what happened when a WSL bridge was added and the copy still did not reach the clipboard;
- both share one implementation, so the routes cannot drift; `SetClipboard` keeps its previous behaviour for callers that only need the escape sequence;
- found while reviewing a consumer of the new WSL bridge; the fix belongs here rather than in a patched copy of this module;

## v0.1.18 — WSL clipboard bridge

- the native clipboard path now reaches the Windows clipboard when running under WSL: `clip.exe` and a `powershell.exe` stdin fallback (`Set-Clipboard -Value ([Console]::In.ReadToEnd())`) are appended to the Linux candidate list, after `wl-copy`/`xclip`/`xsel` so a real X11/Wayland tool still wins;
- the reported path matches the behaviour: with only the Windows utilities on PATH, `GetClipboardPath()` now answers `native` instead of falling back to OSC 52, which Windows Terminal may ignore - a copy used to report success while nothing reached the clipboard;
- the native path stays refused across SSH, bridge included, so it never mutates the clipboard of the machine the user is sitting at;
- both the text candidates and the detection share one list, so they cannot drift apart;

## v0.1.17 — linear tab expansion (wrap performance)

- fix the quadratic cost of tab expansion: `ExpandTabs` segmented the rest of the plain span once per grapheme and kept only the first cluster, so a single long line was scanned once per grapheme. Measured on the validation host before the fix: 1 KB 65 ms, 8 KB 3.9 s, 32 KB 64 s, and 512 KB would have run for hours; after the fix the same inputs take 1.2 ms, 10.9 ms, 40 ms and 0.64 s, i.e. linear in the input size;
- the visible output is unchanged: a differential harness compared the new walk against the previous implementation over 20,000 randomized inputs (tabs, SGR/OSC escapes, CR/LF, combining marks, variation selectors, keycaps, wide CJK and emoji) with byte-identical results;
- consequence for fuzzing: `FuzzWrapTextInvariants` now completes a 60 s run, where mutation growth past roughly 10 KB previously killed the worker as hung; the five-second CI smoke was already inside that bound;
- add two permanent regression tests that fail the quadratic implementation (a 256 KB tab span and a 128 KB ANSI line) with bounds two orders of magnitude above the linear cost, plus the differential check's corpus in the existing wrap tests;
- no public API change; `go generate` leaves `api.go` untouched;

## v0.1.16 — ANSI-in-grapheme tokenizer fix

- tokenize output text after normalizing ANSI/control sequences instead of before: an escape sitting between a base rune and its combining rune (for example `0\x1b[31m\u20e3`, or SGR/OSC inside a keycap or family sequence) does not create a Unicode grapheme boundary, but segmenting first split the cluster and could produce a row wider than the requested wrap width;
- record preserved ANSI sequences by their position in the visible stream and attach them to the grapheme tokens they belong to, so wrapping keeps the visual cluster while slicing and terminal-state restoration still observe the escape effects - including escapes inside a grapheme that falls outside the requested slice range;
- keep the audit reproducer (SGR/OSC between base and combining rune) plus a permanent fuzz seed as regressions;

## v0.1.15 — runtime lifecycle hardening and a wrap trim fix

- fix a wrap width-invariant violation in trim mode: the tokenizer splits a literal space away from the zero-width runes sharing its grapheme cluster, and dropping only the space left the orphan rune to re-attach to the preceding base, so a trailing VS16 on a variation base widened a row beyond the width the token accounting had produced; trimming a trailing space now drops its attached zero-width runes too, with the fuzz reproducer committed as a permanent seed;
- fail `Runtime.Start` when a configured terminal input cannot enter raw mode instead of publishing false terminal ownership; `ResumeTerminal` now fails closed on the same boundary;
- make terminal cleanup retryable after transient exit/raw/output-restore failures, preserving the exact pending exit sequence and completing old cleanup before a later `Start`/`ResumeTerminal` re-enters modes;
- make `SuspendTerminal` retain incomplete cleanup instead of silently discarding it, so resume cannot stack a new alternate-screen/raw-mode transition over a failed suspension;
- resolve terminal-query waiters immediately when query/sentinel writes fail or short-write, instead of leaving impossible pending requests until shutdown;
- add a lifecycle state-machine fuzzer covering `Start`/`Close`/`SuspendTerminal`/`ResumeTerminal`/`Stop` under transient output failures;
- make `Runtime.SetRoot` reentrancy-safe at the runtime layer: a nested root transition triggered by focus/blur callbacks now supersedes the older outer transition instead of being overwritten when the callback returns;
- make `Close` a clean reusable lifecycle boundary by discarding incomplete parser fragments and transient pointer/drag/multi-click state before a later `Start`;
- make `Stop` a permanent runtime termination boundary: `Start` returns an error and `ResumeTerminal` is a no-op after stop instead of re-entering terminal modes into an inert runtime;
- propagate terminal-exit/raw-mode/output-restore failures from `Close`, from failed `Start` cleanup, and from the deferred cleanup performed by `Run`; cleanup remains best-effort and joins multiple failures rather than abandoning later restoration steps;
- bound the wide-cell state-machine fuzzer to 256 mutations per input so CI keeps exploring distinct framebuffer states instead of spending a fuzz window replaying oversized mutation streams;
- remove dead helpers/assignments reported by `staticcheck` without changing public API behavior;

## v0.1.14 — terminal Stop contract, nil-writer guard and MIT attribution

- make `Stop` explicitly terminal for a runtime: `Start` on a runtime that has been stopped now returns an error instead of silently re-entering, while `Close` still only cycles terminal modes and may be followed by another `Start`;
- reject a nil writer in `Renderer.WriteFrame` with an error instead of dereferencing it;
- record the MIT license and the upstream Ink attribution for the derived portions in `LICENSE` and `THIRD_PARTY_NOTICES.md`, replacing the previous outstanding-clarification note;

## v0.1.13 — tree ownership, reentrant focus and input lifecycle

- skip runtime keyboard default actions and the global paste callback when a node handler stops the runtime;
- snapshot child lists before reparenting to avoid skipping nodes when the input aliases another parent's children; reject duplicates and ancestor cycles through the mutation API;
- keep focus transitions consistent when focus/blur callbacks redirect focus, disable the manager or replace its root; publish button focus state before callbacks and let nested transitions supersede older ones;
- stop routing keyboard and paste to focused nodes that have been detached or hidden;
- run expired-button render callbacks before locking renderer history so callbacks can query viewport/visibility or change dimensions without deadlocking;
- add adversarial tree/focus/renderer regressions and a permanent tree-mutation fuzzer to CI.

- reject a wide-cell write at the right edge before mutating the existing glyph, preventing orphan spacer tails;
- preserve fitting text (including empty strings, combining marks and ANSI-styled text) when truncating to one column;
- reject programmatic focus outside the managed tree or under hidden ancestors; autofocus selects the first visible eligible node;
- make wide-cell fuzz operations independent of their coordinates and validate invariants immediately after each mutation, covering previously unreachable even-column wide glyphs.

## v0.1.12 — exact GB11, keycap and variation-selector sequences

- make emoji presentation selectors sequence-aware instead of treating `Emoji` as a proxy for a registered variation sequence: add the exact Unicode Emoji 17.0 set of 371 variation bases (183 compact ranges), require FE0E/FE0F to be adjacent to such a base, and preserve the base/default width for displaced or unsupported selectors such as `©\u0301\uFE0F`, `⌚\u0301\uFE0E` and `😀\uFE0E`;
- require keycaps to match the terminal-relevant Unicode shape `[0-9#*] FE0F? U+20E3`; intervening combining marks, VS15 and duplicate VS16 no longer turn a merely keycap-like cluster into a two-cell keycap;
- tighten GB11 state so the join opportunity created by `Extended_Pictographic Extend* ZWJ` is consumed only by the immediately following `Extended_Pictographic`; an Extend, variation selector, modifier or second ZWJ after the ZWJ cancels that opportunity, while valid families and skin-tone ZWJ sequences remain one two-cell grapheme;

## v0.1.11 — Unicode 17 emoji properties and width hot paths

- replace the remaining coarse emoji property heuristics with compact Unicode Emoji 17.0 tables for `Emoji`, `Emoji_Presentation` and `Extended_Pictographic`; this fixes VS16 presentation for text-default emoji such as `©`, `®` and `™`, keeps non-Emoji symbols such as `⌘` narrow, separates Regional_Indicator pairing from GB11, and covers all seven Emoji 17 additions while preserving the framebuffer invariant that one grapheme occupies at most two cells;
- restore the source fork's width hot paths without weakening Unicode semantics: pure ASCII now bypasses grapheme allocation entirely, ANSI-colored ASCII re-enters that fast path after stripping controls, and ordinary Unicode without cluster-sensitive ZWJ/VS/keycap/RI/modifier code points sums rune widths directly; validation measured ASCII at ~42 ns/0 allocs versus ~5.1 µs/55 allocs before the optimization, and ordinary mixed Unicode at ~0.9–1.0 µs/0 allocs versus ~3.2 µs/33 allocs; add permanent text-width benchmarks and fuzz-check that the simple path equals the full grapheme model whenever it is selected;
- close the remaining ZWJ width-invariant hole for text-default Extended_Pictographic chains: valid GB11 sequences such as `☀‍☀‍☀`, `♥‍♥‍♥` and `⚠‍⚠‍⚠` remain one grapheme but are capped to the framebuffer's two-cell grapheme model instead of accumulating width 3; add direct regressions and make the fuzz target assert that every emitted grapheme width stays within 0..2;
- make the PTY harness drain final output after process exit until the reader is quiescent (bounded), so `Wait()` cannot race the read goroutine and falsely report missing alternate-screen/mode restoration under `-race`;
- add a discriminating Unix regression for the SIGWINCH-before-Start ordering: the test blocks the first terminal write, delivers SIGWINCH in the exact startup window and proves by ablation that the old ordering loses it while the current ordering queues it;

## v0.1.10 — PTY CI corrections

- make two PTY assertions platform-aware: ConPTY owns host focus reporting and does not surface the application's `?1004l` on detach, and it tears the console down before a panicking process flushes stderr, so the focus-restore sequence and the panic sentinel are asserted on Unix only; terminal restoration is still asserted everywhere;
- fix the PTY module completeness guard: `go mod tidy -diff` compares `go.sum` byte for byte, so a Windows checkout with `core.autocrlf=true` reported every line as changed and the step failed on line endings alone; the step now runs `go mod tidy` and lets git compare, which normalises EOL while still detecting real module drift;

## v0.1.9 — real PTY/ConPTY integration and ZWJ cluster fix

- stop ZWJ from joining clusters unless UAX #29 GB11 applies, i.e. an Extended_Pictographic base before it; ASCII digits, `#` and `*` are emoji candidates but not pictographic, so a digit ZWJ run fused into a single cluster three cells wide, which exceeded the two-cell model and could not be wrapped, leaving rows wider than the requested width; real emoji ZWJ sequences, including ones with a skin-tone modifier between base and ZWJ, still collapse to one cluster;
- add a separate `test/pty` Go module powered by `github.com/aymanbagabas/go-pty` for real Unix PTY / Windows ConPTY end-to-end tests without adding dependencies to the published `inkgo` module;
- cover alternate-screen entry/exit, keyboard, Unicode, bracketed paste across multiple reads, resize without keyboard wakeup, immediate startup resize, resize bursts, Escape timeout, Ctrl+C raw input, panic unwinding, repeated sessions, focus/mouse where deterministically injectable, and terminal-mode restoration from outside the child process;
- fix a Unix startup race where `Runtime.Run` installed `SIGWINCH` handling only after `Start` performed its initial render, allowing an immediate post-start resize to be lost until unrelated input arrived; signal handlers are now installed before terminal entry/first paint;
- add cross-platform PTY CI on Ubuntu/macOS/Windows plus a Linux PTY race campaign, while keeping the root module stdlib-only and dependency-free.

## v0.1.8 — deep-audit hardening: Windows input, ANSI and Unicode

- harden Windows native-console key translation for combined Ctrl/Shift/Alt modifiers and preserve repeat semantics across reconstructed VT/CSI-u input;
- preserve the magnitude and remainder of Windows mouse-wheel deltas instead of collapsing multi-notch or partial wheel records to a single step;
- prioritize the native Windows stop event ahead of console readiness so shutdown cannot consume pending input intended for the next shell/application;
- split input-sequence scanning from output-ANSI scanning so text wrapping, slicing and rendering no longer classify arbitrary Alt/meta input as terminal-output control sequences;
- make ANSI-aware wrapping treat CSI/OSC/DCS/APC/PM/ESC controls as atomic zero-width units, preserve tab-stop semantics, and close/reopen SGR and OSC-8 state at soft-wrap boundaries;
- harden width/slice/truncate behavior for invalid UTF-8, control boundaries, text-default emoji, VS16 presentation, keycaps, regional indicators and ZWJ clusters;
- prevent sliced/truncated ANSI text from leaking SGR or OSC-8 state, and avoid replaying non-style controls that appeared before a slice boundary;
- unify `ParseANSI`, `StripANSI` and the output escape scanner for generic DEC escape families such as `ESC ( 0`, PM/DCS/APC, incomplete sequences and control-character boundaries;
- add `FuzzWrapTextInvariants` and `FuzzParseANSIInvariants`, bringing the permanent fuzz surface to five domains, and raise the CI coverage floor from 77% to 80%.

## v0.1.7 — native Windows console input and hot-path hardening

- the `terminal-smoke` example echoes every key it receives (count, name, text, sequence, modifiers), so an unresponsive-looking demo can be told apart from a genuinely broken input path;
- replace Windows' 60 ms console-size polling with an event-driven `ReadConsoleInputW` pump owned exclusively by `Runtime.Run`; `WINDOW_BUFFER_SIZE_EVENT` now feeds the existing coalesced resize queue directly, while `WaitForMultipleObjects` waits on console input plus a stop event with no periodic timer;
- preserve the full Windows console input stream while taking native ownership: `KEY_EVENT`, `MOUSE_EVENT` and `FOCUS_EVENT` records are translated into the existing parser-compatible VT stream, including UTF-16 surrogate pairs, AltGr, repeat counts and viewport-relative mouse coordinates;
- extend legacy xterm modifier parsing for Insert/Delete/PageUp/PageDown and F1-F12 so native Windows special keys retain Shift/Alt/Ctrl semantics;
- request `ENABLE_WINDOW_INPUT`/`ENABLE_MOUSE_INPUT` in Windows raw mode and disable Quick Edit while the runtime owns the console, restoring the exact prior mode on exit;
- remove repeated full-tree scroll-node walks from the xterm.js policy, selection-scroll reconciliation and wheel fallback by reusing the layout-owned scroll-node index on stable trees, while retaining dirty-layout discovery for correctness;
- replace the slow-subscriber scheduler regression's throughput-sensitive 100 ms assertion with a synchronization-based non-reentrancy test;
- test the minimum supported Go line (`1.23.x`) and current `stable` Go across Linux, macOS and Windows in CI; run race, coverage and fuzz smoke on stable and raise the coverage gate from 74% to 77%;
- refresh release documentation for the already-published `v0.1.6` tag and keep the customized-fork provenance clarification explicit.

## v0.1.6 — Windows-flaky clock assertion fix

- fix a Windows-only flaky assertion in `TestNowUsesTickTimestampOnlyDuringCallbacks`: the time since clock start can still read as zero immediately after a tick, which made a live `Now()` indistinguishable from a frozen one; the assertion now sleeps past the clock resolution and no longer fails the Windows CI job. No library behavior changed.

## v0.1.5 — resize recovery and interactive smoke

- resize no longer re-enters or clears the alternate screen on every `SIGWINCH`; the runtime coalesces signal bursts into one UI event and re-reads the PTY size over a bounded retry window, so a size that lags the signal (ConPTY/WSL) is picked up without another key press or input;
- Windows consoles deliver no `SIGWINCH`, so the runtime now polls the console size while it owns the loop and refreshes on change instead of waiting for the next keypress;
- the `terminal-smoke` example exits on `q`, Ctrl+C or Escape and shows pasted text, making the interactive smoke escapable and paste observable;
- the `terminal-smoke` example renders a visible focus indicator plus a focus readout across three focusable buttons, so the `Tab`/`Shift+Tab` traversal direction is observable rather than silent (with two buttons both keys land on the same node);

## v0.1.4 — runtime, terminal and clock boundary hardening

- invalidate replaced clock timers to prevent overlapping callbacks; keep `Now()` consistent within an active tick;
- retry failed output through both `Renderer.WriteFrame` and `Runtime.Render`;
- leave paste mode when flushing an empty incomplete paste, preserving subsequent keyboard input;
- reject terminal controls and invalid UTF-8 in emitted hyperlink URLs while preserving Unicode links;
- stop dispatching the current input batch immediately after `Stop`;
- match terminal-query responses only within the batch before the first pending barrier;
- release lifecycle locks before resume callbacks; repaint after reopening and after failed frame writes;
- flush pending Escape and partial-paste input on EOF;
- validate manifest inventory as well as hashes, including new non-ignored files;
- align release documentation with 0.1.3 and document its embedded-loop API changes.

## v0.1.3 — runtime event-loop race fix

- signal handlers (SIGWINCH/SIGCONT) and timer callbacks no longer touch the renderer from their own goroutines: runtime work is enqueued and dispatched by the UI owner (`enqueueEvent` / `ProcessEvents`), so `Run` and embedded loops drain it on the calling goroutine;
- `Stop` is idempotent and event dispatch closes cleanly;
- link/incomplete-sequence generations invalidate stale timer callbacks;
- added a regression test that timeout callbacks (escape/paste) run on the UI owner;
- added public `Events()` and `ProcessEvents()` methods; embedded UI loops must service these events for timeout and delayed-link callbacks; zero external modules.

## v0.1.2 — release hygiene

- fixed public release documentation that still pointed consumers at `v0.1.0` after `v0.1.1` was published;
- fixed `MANIFEST.sha256` generation so ignored/generated `coverage.out` is never listed in a clean source manifest;
- added reproducible manifest update/check scripts and a CI policy gate so a manifest cannot reference files absent from a clean checkout;
- retained zero external Go modules and made no runtime/API behavior changes.

## v0.1.1 — manifest portability

- fixed `MANIFEST.sha256` so clean checkouts no longer reference `.git/*` VCS internals; published as a new immutable tag because `v0.1.0` had already been cached by the Go module proxy.

## v0.1.0 — first public Go release

- published the first tagged `github.com/frudas24/inkgo` release from the Round-5 production-hardening baseline.

## Round 5 — 2026-09-09

- changed the canonical module path to `github.com/frudas24/inkgo` and prepared source version `0.1.0`;
- moved stateful implementation out of the repository root into `internal/engine`; root is now a generated compatibility facade;
- added reproducible `go generate` tooling for `api.go` plus generator-drift CI enforcement;
- moved detailed project documents under `docs/` and cross-package smoke tests under `integration/`;
- added package-local tests across every public domain plus direct tests for internal leaf packages; total measured statement coverage reached 75.0%;
- added GitHub Actions CI executing tests/vet/builds on Linux, macOS and Windows, plus Linux race, coverage gate, dependency/version policy and fuzz smoke jobs;
- added a manual real-console `examples/terminal-smoke` for raw/VT lifecycle validation, especially Windows Terminal/PowerShell;
- split layout-dirty from paint/scroll-dirty state and added stable-layout reuse;
- optimized certified linear vertical ScrollBox painting to binary-search and render only the visible child range;
- reduced a 10,000-row warm-scroll benchmark from the pre-optimization ~122 ms/frame class to ~0.62 ms/frame on the validation host while keeping first materialized layout O(n);
- added large-history stress tests, cache-churn tests and detached-scroll-state retention regression coverage;
- indexed scroll/button nodes as layout metadata to remove repeated full-tree control scans from hot scroll frames;
- added a reusable renderer scratch framebuffer so fullscreen `SU/SD` simulation no longer allocates a full screen clone per frame;
- improved the final 10k-row warm-scroll benchmark to ~0.114 ms/frame and ~6.7 KB/frame on the validation host;
- fixed disabled focus traversal returning nodes that were not actually focused;
- fixed a real `scheduler.Clock.Every` data race discovered by the full race campaign and made shared-clock subscriber ticks non-reentrant;
- added idiomatic `selection.New()` while preserving zero-value selection semantics;
- retained zero external Go modules, zero vendor code and CGO-free cross-platform builds.

## Round 4 — 2026-09-09

- fixed flex-wrap main-axis margin selection for column/column-reverse layouts;
- fixed grow/shrink remainder allocation so zero-factor siblings never absorb rounding leftovers;
- made grow/shrink redistribute remaining space after min/max constraints freeze an item;
- fixed natural cross-size measurement for wrapped row/column containers;
- serialized every runtime terminal write, including asynchronous terminal queries, behind one write gate so ANSI sequences cannot interleave;
- preserved exact soft-wrap provenance (`SoftWrapEnd`) for selection, row shifting and translated blits, preventing significant spaces from disappearing when copying wrapped text;
- hardened wide-cell atomicity in `SetCell`, `ClearRegion` and `Blit`; fuzzing found and permanently captured an orphan-spacer regression corpus;
- switched the renderer to reusable internal double buffers while retaining stable `Frame.Screen` snapshots by default; added opt-in `BorrowFrameScreen` for high-frequency embedded loops;
- added bounded per-node last-key caches for measurement, wrapping/graphemes and parsed ANSI, avoiding global cache growth;
- made tab-expanded `SetText` idempotent;
- added layout/render and screen invariant fuzzers, renderer benchmarks, concurrent-output regression tests and cache/provenance tests;
- revalidated race detector, vet, Linux/Windows/macOS cross-builds and a separate external consumer importing every public domain package;
- remains stdlib-only with zero vendor/runtime dependencies.

## Round 3 — 2026-09-09

- inverted foundational dependencies: canonical style/color/length/geometry/key values now live in `internal/core` and the root keeps compatibility aliases;
- extracted escape-boundary scanning into `internal/escscan` and the stateful input parser into `internal/inputparser`;
- extracted Unicode grapheme/cell-width, wrapping/truncation and ANSI-preserving tab expansion into `internal/textutil`;
- made `scheduler` a real independent implementation package rather than a root alias facade;
- improved software bidi for mixed RTL text, numbers and contextual neutral characters while preserving numeric visual order;
- centralized terminal detection in a `Capabilities` snapshot and added OSC 9;4 progress-reporting/version gates;
- added source-compatible OSC 21337 tab-status support gate;
- added runtime methods for title, bell, iTerm2/Ghostty/Kitty notifications, progress and tab status;
- added `Runtime.Start`, `Started` and `Close` for clean embedding into caller-owned event loops; `Run` now reuses the same lifecycle;
- added parser fragmentation regression coverage and `FuzzParserNeverPanics`;
- validated ~90.6k fuzz executions, race detector, vet, Linux/Windows/macOS cross-builds and a separate external-consumer module;
- remains stdlib-only.

## Round 2 — 2026-09-09

- reorganized the public surface into `widgets`, `layout`, `text`, `render`, `input`, `interaction`, `selection`, `terminal`, and `scheduler` domains while preserving canonical root type identity;
- corrected mouse click semantics to activate on release only and never after a drag;
- added multi-click selection, keyboard extension, scroll capture/debt and sticky-follow behavior;
- added X10 mouse, expanded terminal-response parsing, XTVERSION identity and xterm.js duplicate-link suppression;
- added fragment timeout handling for ESC and bracketed paste;
- added terminal query orchestration and DA1 barrier semantics;
- hardened suspend/resume, SIGCONT, resize/reconnect and extended-key mode reassertion;
- added smooth settled scroll draining and xterm.js adaptive wheel policy;
- added native/tmux/OSC52 clipboard behavior;
- added macOS raw TTY support;
- added `Runtime.SetRoot`, `WriteRaw`, `ClearTerminal`, `ClearSearch`, viewport/focus state helpers;
- added dependency-free `ErrorOverview` and shared animation `Clock`;
- expanded parity/regression tests and embedding examples.
