# Open pull requests, 2026-11-29

27 open pull requests by @moezdil. Written every day by the daily-report workflow.

## Needs attention

- [Project-HAMi/HAMi-WebUI#333](https://github.com/Project-HAMi/HAMi-WebUI/pull/333) feat: add an AMD provider (draft): conflicts, no activity for 51 days
- [google/mantis#49](https://github.com/google/mantis/pull/49) fix(evals): use the stage prompt in the dedupe eval agent: changes requested
- [kagent-dev/kagent#3033](https://github.com/kagent-dev/kagent/pull/3033) fix(translator): honor Harness command and args for Codex and Claude: conflicts
- [moezdil/siltide#191](https://github.com/moezdil/siltide/pull/191) Restrict downloads to HTTPS and bound the DaemonSet's ephemeral storage: CI failing (1), no activity for 20 days

## All

| Pull request | Title | Open | Behind | Conflicts | CI | Review | Last activity |
|---|---|---|---|---|---|---|---|
| [Project-HAMi/HAMi-WebUI#333](https://github.com/Project-HAMi/HAMi-WebUI/pull/333) | feat: add an AMD provider (draft) | 51d | 104 | yes | pending (1) | review required | 51d ago |
| [Project-HAMi/HAMi#3489](https://github.com/Project-HAMi/HAMi/pull/3489) | feat(googletpu): add Google TPU device backend (draft) | 10d | 54 | ? | pending (1) | review required | 0d ago |
| [Project-HAMi/HAMi#3525](https://github.com/Project-HAMi/HAMi/pull/3525) | feat(amd): let a memory slice share the CUs of its GPU | 4d | 35 | ? | pending (1) | review required | 2d ago |
| [Project-HAMi/amd-device-plugin#281](https://github.com/Project-HAMi/amd-device-plugin/pull/281) | feat(plugin): skip HSA_CU_MASK for a memory slice the scheduler gives no cores | 4d | 0 | no | pending (1) | review required | 4d ago |
| [Project-HAMi/gpu-descheduler#67](https://github.com/Project-HAMi/gpu-descheduler/pull/67) | chart: issue the webhook certificate in the descheduler | 1d | 0 | no | pending (1) | review required | 1d ago |
| [agent-substrate/substrate#3882](https://github.com/agent-substrate/substrate/pull/3882) | MicroVM restores keep sparse files sparse | 12d | 29 | ? | passing (9) | review required | 6d ago |
| [agent-substrate/substrate#3915](https://github.com/agent-substrate/substrate/pull/3915) | atelet: return Unavailable when Run or Restore fails to reset actor dirs | 11d | 29 | ? | passing (9) | review required | 6d ago |
| [google/mantis#49](https://github.com/google/mantis/pull/49) | fix(evals): use the stage prompt in the dedupe eval agent | 1d | 0 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#52](https://github.com/google/mantis/pull/52) | fix(sandbox): detect runsc on podman | 1d | 0 | no | passing (6) | review required | 1d ago |
| [google/mantis#53](https://github.com/google/mantis/pull/53) | fix(tools): accept schema reattack_status values in record_patch | 1d | 0 | no | passing (6) | review required | 1d ago |
| [google/mantis#54](https://github.com/google/mantis/pull/54) | fix(schemas): accept either verdict form in rule evaluations | 1d | 0 | no | passing (6) | review required | 1d ago |
| [google/mantis#55](https://github.com/google/mantis/pull/55) | fix(mcp): unquote git paths in the change gate | 1d | 0 | no | passing (6) | review required | 1d ago |
| [google/mantis#56](https://github.com/google/mantis/pull/56) | fix(pr_scan): gate deletions when the rest of the change is ignored | 1d | 0 | no | passing (6) | review required | 1d ago |
| [google/mantis#57](https://github.com/google/mantis/pull/57) | fix(knowledge): show the latest run in regressions | 0d | 0 | no | passing (6) | review required | 0d ago |
| [google/mantis#58](https://github.com/google/mantis/pull/58) | fix(sandbox): keep stderr on its own line in sandbox output | 0d | 0 | no | passing (6) | review required | 0d ago |
| [google/mantis#59](https://github.com/google/mantis/pull/59) | fix(tools): list real dirs whose name starts with workspace | 0d | 0 | no | passing (6) | review required | 0d ago |
| [google/mantis#60](https://github.com/google/mantis/pull/60) | fix(sandbox): drop gce-only options for other sandbox types | 0d | 0 | no | passing (6) | review required | 0d ago |
| [kagent-dev/kagent#3033](https://github.com/kagent-dev/kagent/pull/3033) | fix(translator): honor Harness command and args for Codex and Claude | 57d | 20 | yes | passing (33) | review required | 12d ago |
| [kagent-dev/kagent#3702](https://github.com/kagent-dev/kagent/pull/3702) | fix(adk): send Ollama options with the types the server expects | 12d | 20 | no | passing (4) | review required | 12d ago |
| [kagent-dev/kagent#3704](https://github.com/kagent-dev/kagent/pull/3704) | fix(adk): stop putting the system prompt on the pod agent card | 12d | 20 | no | passing (5) | review required | 12d ago |
| [kagent-dev/kagent#3706](https://github.com/kagent-dev/kagent/pull/3706) | fix(adk): send non-streaming Anthropic requests with large max_tokens | 11d | 18 | no | passing (5) | review required | 11d ago |
| [kagent-dev/kagent#3725](https://github.com/kagent-dev/kagent/pull/3725) | fix(ui): keep every line of KAGENT_UI_EXTENSION_* values | 10d | 17 | no | passing (5) | review required | 10d ago |
| [lfedgeai/SPEAR#102](https://github.com/lfedgeai/SPEAR/pull/102) | ci: run checks on pull requests | 29d | 1 | ? | passing (4) | - | 6d ago |
| [lfedgeai/SPEAR#98](https://github.com/lfedgeai/SPEAR/pull/98) | chore: clean up legacy leftovers, dead code and deprecated CI actions | 34d | 1 | ? | none | - | 11d ago |
| [moezdil/siltide#191](https://github.com/moezdil/siltide/pull/191) | Restrict downloads to HTTPS and bound the DaemonSet's ephemeral storage | 20d | 0 | no | failing (1) | - | 20d ago |
| [vllm-project/vllm-omni#10540](https://github.com/vllm-project/vllm-omni/pull/10540) | [Bugfix] Validate profile_prefix like vLLM 0.33 | 11d | 90 | no | passing (7) | review required | 3d ago |
| [vllm-project/vllm-omni#9594](https://github.com/vllm-project/vllm-omni/pull/9594) | [Model] Replace deprecated torch sdp_kernel in CovoAudio token2wav | 30d | 0 | no | pending (1) | review required | 0d ago |
