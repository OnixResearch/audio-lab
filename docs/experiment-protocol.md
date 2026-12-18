# Experiment protocol

## Evidence classes

Keep source inspection, related-work notes, authored fixtures, transfer checks,
and independent reference measurements distinct. A vendor post or X post can
motivate a lane; it is not a lab measurement and never supplies a target.

There is no passing experimental result until a reviewed adapter or harness
executes against a frozen fixture. The planning skeleton in this repository
establishes scope, questions, and publication rules only.

## Exact inputs before comparison

A comparable run records exact provenance before evaluating any metric:

- lab source revision and dirty-tree disposition
- model, checkpoint, and quantization revision (where applicable)
- sample rate, channel layout, bit depth, codec and bitrate, and resampling chain
- clock source and synchronization assumptions
- text normalization rules for WER or transcription checks
- host, runtime, or plugin format and version

Unknown fields stay unknown. Fields that do not apply to a given check are
explicitly inapplicable rather than invented. A product name or moving branch
name alone is insufficient.

## Transfer gate first

The first correctness gate is transfer. Every assumption used to accept a
result — including sample rate, loudness reference, latency definition, and
text normalization — must appear with the same meaning in the inputs and in the
report. A setting that is implied, silently resampled, or left to the operator
is a miss, not a pass.

## Independent references and complete populations

Every metric requires an independent reference: a closed-form synthetic signal,
known ground truth, or an independent reference implementation. Report complete
populations, including failed, timed-out, or unsupported cases; missing or
unpinned inputs cannot disappear from the denominator.

Latency must be defined by named events (for example, end-of-speech to first
audio sample), measured on named hardware, and never copied from a vendor
figure.

## Publication

Execution is default-off everywhere. When later harnesses run, one reproducible
command writes to a new caller-selected directory under ignored `runs/`, never
overwrites an existing output directory, binds exact input provenance, and
publishes an empty `COMPLETE` marker strictly last. Marker presence means
publication finished; it does not certify experiment success.

Commit only compact reviewed evidence with exact provenance and limitations.
Audio recordings, credentials, private accounts, and raw local run trees stay
outside source control.
