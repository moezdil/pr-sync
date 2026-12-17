# Open pull requests, 2026-12-17

30 open pull requests by @moezdil. Written every day by the daily-report workflow.

## Needs attention

- [NVIDIA/knavigator#353](https://github.com/NVIDIA/knavigator/pull/353) fix(results): do not count replacement pods as extra job pods: changes requested
- [Project-HAMi/HAMi-WebUI#333](https://github.com/Project-HAMi/HAMi-WebUI/pull/333) feat: add an AMD provider (draft): conflicts, no activity for 69 days
- [Project-HAMi/HAMi#3696](https://github.com/Project-HAMi/HAMi/pull/3696) fix(chart): order MIG allowlist entries by NVML name: CI failing (3)
- [Project-HAMi/HAMi#3700](https://github.com/Project-HAMi/HAMi/pull/3700) fix(device-plugin): skip a GPU that is lost or needs a reset at startup (draft): CI failing (1)
- [dsx-ai-factory/topograph#726](https://github.com/dsx-ai-factory/topograph/pull/726) fix(translate): split direct nodes off switches that also have child switches: conflicts
- [google/mantis#128](https://github.com/google/mantis/pull/128) fix(mcp): take a changed file's name as it is on posix: changes requested
- [google/mantis#150](https://github.com/google/mantis/pull/150) fix(gate): a rename or deletion only matches findings at the exact old path: changes requested
- [google/mantis#152](https://github.com/google/mantis/pull/152) fix(gateway): redact a whole slack token and camelcase, typed and go credential assignments: changes requested
- [google/mantis#153](https://github.com/google/mantis/pull/153) fix(pr_scan): a credential rejection keeps a block already found: conflicts, changes requested
- [google/mantis#155](https://github.com/google/mantis/pull/155) fix(pr_scan): do not export over a base knowledge that could not be imported: changes requested
- [google/mantis#159](https://github.com/google/mantis/pull/159) fix(main): drop planner targets under an excluded path: changes requested
- [moezdil/siltide#191](https://github.com/moezdil/siltide/pull/191) Restrict downloads to HTTPS and bound the DaemonSet's ephemeral storage: CI failing (1), no activity for 38 days

## All

| Pull request | Title | Open | Behind | Conflicts | CI | Review | Last activity |
|---|---|---|---|---|---|---|---|
| [NVIDIA/knavigator#330](https://github.com/NVIDIA/knavigator/pull/330) | fix(server): run one workflow at a time | 8d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#336](https://github.com/NVIDIA/knavigator/pull/336) | fix(results): count preemption events in interim summaries | 8d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#340](https://github.com/NVIDIA/knavigator/pull/340) | fix(results): drop stale summary gauges between pushes | 8d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#341](https://github.com/NVIDIA/knavigator/pull/341) | fix(benchmarks): match NonIndexed jobset pods in the combo workflows | 7d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#342](https://github.com/NVIDIA/knavigator/pull/342) | docs(volcano): the example workflow needs the normal-priority class | 7d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#344](https://github.com/NVIDIA/knavigator/pull/344) | fix(engine): check node labels of finished pods in CheckPod | 7d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#345](https://github.com/NVIDIA/knavigator/pull/345) | fix(engine): reject SubmitTrace accounts whose weights are missing or negative | 7d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#346](https://github.com/NVIDIA/knavigator/pull/346) | fix(results): keep preemption events past the event cap | 7d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#348](https://github.com/NVIDIA/knavigator/pull/348) | fix(build): build Linux binaries for the image | 6d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#349](https://github.com/NVIDIA/knavigator/pull/349) | fix(scripts): run the gang-scheduling and scaling benchmarks from any directory | 6d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#351](https://github.com/NVIDIA/knavigator/pull/351) | fix(engine): stop helm with SIGTERM so its release is not left locked | 6d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#352](https://github.com/NVIDIA/knavigator/pull/352) | fix(engine): clean up objects registered without nameFormat | 6d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#353](https://github.com/NVIDIA/knavigator/pull/353) | fix(results): do not count replacement pods as extra job pods | 5d | 0 | no | passing (1) | changes requested | 0d ago |
| [NVIDIA/knavigator#357](https://github.com/NVIDIA/knavigator/pull/357) | fix(charts): keep DaemonSet pods running in the KWOK pod-complete override | 3d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#358](https://github.com/NVIDIA/knavigator/pull/358) | fix(cmd): reject arguments left after the flags | 3d | 0 | no | passing (1) | approved | 0d ago |
| [Project-HAMi/HAMi-WebUI#333](https://github.com/Project-HAMi/HAMi-WebUI/pull/333) | feat: add an AMD provider (draft) | 69d | 156 | yes | pending (1) | review required | 69d ago |
| [Project-HAMi/HAMi#3696](https://github.com/Project-HAMi/HAMi/pull/3696) | fix(chart): order MIG allowlist entries by NVML name | 6d | 41 | no | failing (3) | review required | 0d ago |
| [Project-HAMi/HAMi#3700](https://github.com/Project-HAMi/HAMi/pull/3700) | fix(device-plugin): skip a GPU that is lost or needs a reset at startup (draft) | 6d | 41 | no | failing (1) | review required | 2d ago |
| [agent-substrate/substrate#3882](https://github.com/agent-substrate/substrate/pull/3882) | MicroVM restores keep sparse files sparse | 30d | 8 | no | passing (12) | review required | 0d ago |
| [agent-substrate/substrate#3915](https://github.com/agent-substrate/substrate/pull/3915) | atelet: return Unavailable when Run or Restore fails to reset actor dirs | 29d | 8 | no | passing (12) | review required | 0d ago |
| [dsx-ai-factory/topograph#726](https://github.com/dsx-ai-factory/topograph/pull/726) | fix(translate): split direct nodes off switches that also have child switches | 13d | 6 | yes | passing (3) | review required | 0d ago |
| [google/mantis#128](https://github.com/google/mantis/pull/128) | fix(mcp): take a changed file's name as it is on posix | 12d | 12 | ? | passing (6) | changes requested | 0d ago |
| [google/mantis#150](https://github.com/google/mantis/pull/150) | fix(gate): a rename or deletion only matches findings at the exact old path | 9d | 12 | ? | passing (6) | changes requested | 1d ago |
| [google/mantis#152](https://github.com/google/mantis/pull/152) | fix(gateway): redact a whole slack token and camelcase, typed and go credential assignments | 8d | 12 | ? | passing (6) | changes requested | 0d ago |
| [google/mantis#153](https://github.com/google/mantis/pull/153) | fix(pr_scan): a credential rejection keeps a block already found | 8d | 12 | yes | passing (6) | changes requested | 0d ago |
| [google/mantis#155](https://github.com/google/mantis/pull/155) | fix(pr_scan): do not export over a base knowledge that could not be imported | 8d | 12 | ? | passing (6) | changes requested | 1d ago |
| [google/mantis#159](https://github.com/google/mantis/pull/159) | fix(main): drop planner targets under an excluded path | 7d | 12 | ? | passing (6) | changes requested | 1d ago |
| [moezdil/siltide#191](https://github.com/moezdil/siltide/pull/191) | Restrict downloads to HTTPS and bound the DaemonSet's ephemeral storage | 38d | 0 | no | failing (1) | - | 38d ago |
| [vllm-project/vllm-omni#10540](https://github.com/vllm-project/vllm-omni/pull/10540) | [Bugfix] Validate profile_prefix like vLLM 0.33 | 29d | 64 | ? | passing (7) | review required | 1d ago |
| [vllm-project/vllm-omni#9594](https://github.com/vllm-project/vllm-omni/pull/9594) | [Model] Replace deprecated torch sdp_kernel in CovoAudio token2wav | 48d | 1 | ? | pending (1) | review required | 0d ago |
