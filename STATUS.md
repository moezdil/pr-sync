# Open pull requests, 2026-12-03

35 open pull requests by @moezdil. Written every day by the daily-report workflow.

## Needs attention

- [NVIDIA/knavigator#269](https://github.com/NVIDIA/knavigator/pull/269) build(docker): pin base image and verify helm checksum: changes requested
- [Project-HAMi/HAMi-WebUI#333](https://github.com/Project-HAMi/HAMi-WebUI/pull/333) feat: add an AMD provider (draft): conflicts, no activity for 55 days
- [agent-substrate/substrate#3882](https://github.com/agent-substrate/substrate/pull/3882) MicroVM restores keep sparse files sparse: CI failing (2)
- [google/mantis#109](https://github.com/google/mantis/pull/109) fix(paths): keep files under dirs whose name starts with two dots: conflicts
- [moezdil/siltide#191](https://github.com/moezdil/siltide/pull/191) Restrict downloads to HTTPS and bound the DaemonSet's ephemeral storage: CI failing (1), no activity for 24 days

## All

| Pull request | Title | Open | Behind | Conflicts | CI | Review | Last activity |
|---|---|---|---|---|---|---|---|
| [NVIDIA/knavigator#269](https://github.com/NVIDIA/knavigator/pull/269) | build(docker): pin base image and verify helm checksum | 1d | 0 | no | passing (1) | changes requested | 0d ago |
| [NVIDIA/knavigator#275](https://github.com/NVIDIA/knavigator/pull/275) | fix(engine): read the object map under the lock when deleting objects | 0d | 0 | no | passing (1) | review required | 0d ago |
| [NVIDIA/knavigator#279](https://github.com/NVIDIA/knavigator/pull/279) | fix(charts): validate node type and quote label keys in virtual-nodes | 0d | 0 | no | passing (1) | review required | 0d ago |
| [NVIDIA/knavigator#280](https://github.com/NVIDIA/knavigator/pull/280) | fix(charts): run node-resource-exporter as non-root by default | 0d | 0 | no | passing (1) | review required | 0d ago |
| [Project-HAMi/HAMi-WebUI#333](https://github.com/Project-HAMi/HAMi-WebUI/pull/333) | feat: add an AMD provider (draft) | 55d | 106 | yes | pending (1) | review required | 55d ago |
| [Project-HAMi/HAMi#3489](https://github.com/Project-HAMi/HAMi/pull/3489) | feat(googletpu): add Google TPU device backend | 14d | 0 | no | pending (1) | review required | 0d ago |
| [Project-HAMi/HAMi#3607](https://github.com/Project-HAMi/HAMi/pull/3607) | fix(scheduler): keep legacy allocations after init containers finish | 0d | 0 | no | pending (1) | review required | 0d ago |
| [Project-HAMi/amd-device-plugin#281](https://github.com/Project-HAMi/amd-device-plugin/pull/281) | feat(plugin): skip HSA_CU_MASK for a memory slice the scheduler gives no cores | 8d | 4 | no | pending (1) | review required | 2d ago |
| [agent-substrate/substrate#3882](https://github.com/agent-substrate/substrate/pull/3882) | MicroVM restores keep sparse files sparse | 16d | 13 | ? | failing (2) | review required | 0d ago |
| [agent-substrate/substrate#3915](https://github.com/agent-substrate/substrate/pull/3915) | atelet: return Unavailable when Run or Restore fails to reset actor dirs | 15d | 13 | ? | passing (11) | review required | 0d ago |
| [google/mantis#100](https://github.com/google/mantis/pull/100) | docs: fix two broken links | 1d | 1 | no | passing (6) | review required | 0d ago |
| [google/mantis#103](https://github.com/google/mantis/pull/103) | docs(action): say lockfiles are scanned by default | 1d | 1 | no | passing (6) | review required | 0d ago |
| [google/mantis#104](https://github.com/google/mantis/pull/104) | docs: describe the --max-time format as it is | 1d | 1 | no | passing (6) | review required | 0d ago |
| [google/mantis#105](https://github.com/google/mantis/pull/105) | fix(sandbox): match protected names in staging whatever their case | 1d | 1 | no | passing (6) | approved | 0d ago |
| [google/mantis#106](https://github.com/google/mantis/pull/106) | docs(custom_tools): stop quoting a built-in tool count | 1d | 1 | no | passing (6) | review required | 0d ago |
| [google/mantis#107](https://github.com/google/mantis/pull/107) | docs: stop citing gce_env line numbers that moved | 0d | 1 | no | passing (6) | review required | 0d ago |
| [google/mantis#108](https://github.com/google/mantis/pull/108) | docs: use the real per-campaign estimate in the work plan example | 0d | 1 | no | passing (6) | review required | 0d ago |
| [google/mantis#109](https://github.com/google/mantis/pull/109) | fix(paths): keep files under dirs whose name starts with two dots | 0d | 1 | yes | passing (6) | review required | 0d ago |
| [google/mantis#110](https://github.com/google/mantis/pull/110) | fix(tools): keep credential files out of get_git_diff when a path is given | 0d | 1 | no | passing (10) | approved | 0d ago |
| [google/mantis#112](https://github.com/google/mantis/pull/112) | fix(sandbox): keep guest stderr from looking like a remote transport failure | 0d | 1 | no | passing (6) | review required | 0d ago |
| [google/mantis#113](https://github.com/google/mantis/pull/113) | fix(main): put a prior poc's stderr on its own line on re-run | 0d | 1 | no | passing (6) | review required | 0d ago |
| [google/mantis#114](https://github.com/google/mantis/pull/114) | fix(knowledge): keep a verified row over a later dismissal in the export | 0d | 0 | no | passing (6) | review required | 0d ago |
| [google/mantis#95](https://github.com/google/mantis/pull/95) | fix(budget): suggest a resume budget above the one that paused | 1d | 1 | no | passing (6) | review required | 0d ago |
| [google/mantis#98](https://github.com/google/mantis/pull/98) | fix(consolidator): read json from a fence without a language tag | 1d | 1 | no | passing (6) | review required | 0d ago |
| [google/mantis#99](https://github.com/google/mantis/pull/99) | fix(calibrator): skip findings that are already closed | 1d | 1 | no | passing (6) | review required | 0d ago |
| [kagent-dev/kagent#3033](https://github.com/kagent-dev/kagent/pull/3033) | fix(translator): honor Harness command and args for Codex and Claude | 61d | 1 | no | passing (4) | review required | 0d ago |
| [kagent-dev/kagent#3702](https://github.com/kagent-dev/kagent/pull/3702) | fix(adk): send Ollama options with the types the server expects | 16d | 1 | no | passing (4) | review required | 0d ago |
| [kagent-dev/kagent#3704](https://github.com/kagent-dev/kagent/pull/3704) | fix(adk): stop putting the system prompt on the pod agent card | 16d | 1 | no | passing (4) | review required | 0d ago |
| [kagent-dev/kagent#3706](https://github.com/kagent-dev/kagent/pull/3706) | fix(adk): send non-streaming Anthropic requests with large max_tokens | 15d | 1 | no | passing (4) | review required | 0d ago |
| [kagent-dev/kagent#3725](https://github.com/kagent-dev/kagent/pull/3725) | fix(ui): keep every line of KAGENT_UI_EXTENSION_* values | 14d | 1 | ? | passing (4) | review required | 0d ago |
| [lfedgeai/SPEAR#102](https://github.com/lfedgeai/SPEAR/pull/102) | ci: run checks on pull requests | 33d | 1 | ? | passing (4) | - | 0d ago |
| [lfedgeai/SPEAR#98](https://github.com/lfedgeai/SPEAR/pull/98) | chore: clean up legacy leftovers, dead code and deprecated CI actions | 38d | 1 | ? | none | - | 0d ago |
| [moezdil/siltide#191](https://github.com/moezdil/siltide/pull/191) | Restrict downloads to HTTPS and bound the DaemonSet's ephemeral storage | 24d | 0 | no | failing (1) | - | 24d ago |
| [vllm-project/vllm-omni#10540](https://github.com/vllm-project/vllm-omni/pull/10540) | [Bugfix] Validate profile_prefix like vLLM 0.33 | 15d | 2 | ? | passing (8) | review required | 0d ago |
| [vllm-project/vllm-omni#9594](https://github.com/vllm-project/vllm-omni/pull/9594) | [Model] Replace deprecated torch sdp_kernel in CovoAudio token2wav | 34d | 1 | ? | passing (8) | review required | 0d ago |
