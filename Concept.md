# CriomOS Coding Pipeline Project Guideline

A coordinated, verifier-driven, multi-model code-change system built
as a Nix-defined DAG, deployed with Colmena, and expressed through
typed change objects.

## Intent

This project implements a reproducible code-editing infrastructure
where chat is only a thin skin over a deterministic pipeline:

intent ingestion -> constraint extraction -> design contract -> diff
synthesis -> verifier loop -> convergence

Parallel candidate generation is an explicit branch, not an emergent
behavior.

## Core principle

A change is the atomic unit, and every stage reads and writes typed
artifacts. Prose is allowed only at the perimeter.

## References

Nix: [https://nixos.org](https://nixos.org) Nixpkgs:
[https://github.com/NixOS/nixpkgs](https://github.com/NixOS/nixpkgs)
Colmena:
[https://github.com/zhaofengli/colmena](https://github.com/zhaofengli/colmena)
Capn Proto: [https://capnproto.org](https://capnproto.org) DeepSeek:
[https://github.com/deepseek-ai](https://github.com/deepseek-ai) Qwen:
[https://github.com/QwenLM](https://github.com/QwenLM) StarCoder2
(BigCode):
[https://github.com/bigcode-project](https://github.com/bigcode-project)
vLLM:
[https://github.com/vllm-project/vllm](https://github.com/vllm-project/vllm)
llama.cpp:
[https://github.com/ggerganov/llama.cpp](https://github.com/ggerganov/llama.cpp)
Ollama:
[https://github.com/ollama/ollama](https://github.com/ollama/ollama)
Rust: [https://www.rust-lang.org](https://www.rust-lang.org) Tokio:
[https://tokio.rs](https://tokio.rs) Clippy:
[https://github.com/rust-lang/rust-clippy](https://github.com/rust-lang/rust-clippy)
rustfmt:
[https://github.com/rust-lang/rustfmt](https://github.com/rust-lang/rustfmt)

## Scope boundary

This project is infrastructure, not a monolithic assistant. Model
choice is a swappable backend. The pipeline itself is the product.

## System shape

The system is a typed state machine operating on a repository
checkout. A run produces a complete artifact bundle: inputs, stage
outputs, diffs, tool logs, verifier traces, final decision, and
provenance.

The orchestration layer is functionally deterministic: given the same
repo state, prompt bundle, model snapshots, and toolchain versions,
identical outputs should be attainable.

## Change object contract

The pipeline is organized around a single top-level object. Capn Proto
is preferred for binary stability and Rust ergonomics. EDN remains
acceptable as a human-facing projection.

Minimum fields:

* identity: repo ref, base revision, worktree hash, timestamp,
  initiator
* intent: requested outcome, target files or globs, non-goals
* constraints: style, dependency policy, API stability, performance
  ceilings, security rules
* designContract: invariants, public interfaces, error model,
  concurrency model, dataflow or actor semantics
* candidates: one or more patch proposals with provenance
* verification: compiler, linter, test, fuzz results plus structured
  diagnostics
* decision: selected candidate or declared non-convergence
* audit: full trace, tool versions, model IDs, prompts, seeds,
  environment hashes

## Role protocol

Roles are IO schemas, not personalities. A model fills a role only by
emitting valid structured output.

Recommended roles:

* Interpreter: normalize intent into constraints and target surface
* Architect: emit a design contract (interfaces, invariants, async or
  actor semantics)
* Implementer: emit a diff plan and concrete patch
* Tester: emit tests and harness adjustments
* Reviewer: emit risk notes and targeted verifier expansions
* Selector: choose among candidates using verifier-weighted scoring

## Model strategy (bleeding-edge)

A router selects models by task class, language, and failure
signature.

Expected backends:

* DeepSeek-Coder research checkpoints for Rust correctness pressure,
  refactors, and algorithmic repairs
* Qwen coder variants for pragmatic patch synthesis and test writing
* StarCoder2 variants for conservative, structured edits over large
  repositories

The term âdeepresearchâ is interpreted as DeepSeek
research-oriented checkpoints unless explicitly specified otherwise.

## Verification spine

Verifiers are authoritative. The generator iterates until verifiers
pass or convergence is declared.

Rust baseline verifiers:

* cargo check
* cargo test
* clippy with configured deny or warn policy
* rustfmt
* optional: cargo fuzz, Miri, loom for async or actor invariants

Verifier results are converted to structured diagnostics: file span,
error class, probable cause, minimal reproduction, suggested
constraint updates.

## Convergence policy

Convergence is a policy module, not an ad-hoc decision.

Suggested policy:

* a candidate is eligible only if all hard gates pass (compile,
  format, selected tests)
* if no eligible candidate exists, run bounded remediation iterations
  using structured diagnostics
* if bounds are exhausted, terminate with a failure bundle that
  remains replayable

## Nix-defined pipeline layout

Everything is assembled from Nix modules:

* model runners (vLLM, llama.cpp, Ollama) with pinned revisions
* toolchains (Rust, cargo subcommands, linters, fuzzers)
* repository checkout strategy
* stage graph configuration and policies
* artifact store and retention rules

Suggested module boundaries:

* criomos.ai.runners.*
* criomos.ai.models.*
* criomos.ai.router
* criomos.ai.pipeline
* criomos.ai.verifiers.rust
* criomos.ai.schemas
* criomos.ai.audit
* criomos.ai.security

Minimal illustrative Nix skeleton:

```nix
{ config, lib, pkgs, ... }:
let
  cfg = config.criomos.ai;
in {
  options.criomos.ai = {
	enable = lib.mkEnableOption "CriomOS AI code-change pipeline";
	runner = lib.mkOption {
	  type = lib.types.enum [ "vllm" "llama-cpp" "ollama" ];
	  default = "vllm";
	};
	models = lib.mkOption {
	  type = lib.types.listOf lib.types.str;
	  default = [ "deepseek-coder" "qwen-coder" ];
	};
	verifiers.rust.profile = lib.mkOption {
	  type = lib.types.enum [ "fast" "ci" "paranoid" ];
	  default = "ci";
	};
  };

  config = lib.mkIf cfg.enable {
	environment.systemPackages = with pkgs; [
	  cargo rustc rustfmt clippy
	];
  };
}
```

## Colmena deployment guideline

Colmena deploys nodes that provide:

* inference nodes exposing local inference endpoints
* verifier nodes running toolchains and tests in sandboxes
* a coordinator node running the pipeline and artifact store

Recommended topology:

* ai-gpu-* nodes: vLLM servers, pinned weights, strict resource quotas
* ai-ci-* nodes: Rust toolchains, sandbox execution
* ai-core-* node: router, pipeline, artifact store, UI integration

Colmena inventory expresses roles and scaling. The pipeline schedules
work based on node capabilities.

## Artifact discipline

Every run writes:

* change.capnp
* change.edn
* patchset directory with per-candidate diffs
* logs directory
* metrics directory
* provenance directory

Artifacts should be content-addressed where possible for deduplication
and replay.

## UX boundary

The UI layer is separate. The coordinator exposes a minimal API:

* submit intent against a base revision
* stream stage events
* fetch artifacts
* apply selected patch to a branch or workspace

JJ-oriented integration is encouraged. Change objects map naturally to
JJ revisions and Gerrit-style review.

## Milestones

Phase alpha: Single-repo Rust pipeline: Interpreter -> Implementer ->
Verifier loop.

Phase beta: Role separation and parallel candidates with strict
verifier-based selection.

Phase gamma: Mandatory async or actor design contracts with expanded
concurrency verifiers.

Phase delta: Repository-scale operation with routing, semantic context
packing, and Colmena scheduling.

## Non-negotiables

Determinism is a design constraint. Reproducibility is an engineering
requirement. Verification is the arbiter of truth. Coordination is
enforced through typed protocols, not prompt style.
