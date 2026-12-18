# Audio Lab

Reproducible, independently referenced experiments in speech (ASR, TTS, voice
agents), audio codecs and DSP, audio-ML models, music and synthesis (including
hardware audio), and acoustic sensing. The lab turns bounded audio workloads
into correctness evidence, measurements, and adoption decisions for named
consumers.

## Current state

This repository is a planning skeleton. No executable experiment, adapter,
harness, audio recording, or model download is included, and no experiment has
been run yet. Execution is default-off everywhere. Vendor write-ups, X posts,
and marketing figures are related work, not lab results, and are never imported
as targets.

Candidate consumers are treated strictly as non-required fixtures. The lab does
not choose a framework, DAW, or plugin host.

## Ownership

| Repository | Owns |
| --- | --- |
| **Audio Lab** | Audio fixtures, research adapters, transfer and round-trip checks, comparisons against independent references, measurement protocols, and retained evidence |
| Named consumers | Product integration, runtime deployment, and whether to adopt a lab finding |

Perception Lab retains non-audio sensor fusion and physical geometry. Inference
Lab retains general model-execution measurements. Environment Lab retains task
and checker contracts. Data Lab retains corpus lineage and selection.

## Start here

- [Experiment and evidence protocol](docs/experiment-protocol.md)
- [OpenSpec change structure](openspec/README.md)

Generated runs belong in ignored `runs/`; compact reviewed records belong in
`evidence/`. New experiments use the OpenSpec change structure. No experiment
adapter or harness is added until its change is reviewed.

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your
option.
