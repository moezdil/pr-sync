# Open pull requests, 2026-12-14

53 open pull requests by @moezdil. Written every day by the daily-report workflow.

## Needs attention

- [NVIDIA/knavigator#353](https://github.com/NVIDIA/knavigator/pull/353) fix(results): do not count replacement pods as extra job pods: changes requested
- [Project-HAMi/HAMi-WebUI#333](https://github.com/Project-HAMi/HAMi-WebUI/pull/333) feat: add an AMD provider (draft): conflicts, no activity for 66 days
- [Project-HAMi/HAMi#3672](https://github.com/Project-HAMi/HAMi/pull/3672) fix(vgpumonitor): leave out slots of processes that exited without cleanup: CI failing (1)
- [Project-HAMi/HAMi#3696](https://github.com/Project-HAMi/HAMi/pull/3696) fix(chart): order MIG allowlist entries by NVML name (draft): CI failing (1)
- [Project-HAMi/HAMi#3697](https://github.com/Project-HAMi/HAMi/pull/3697) test(e2e): check device cordon against the AMD mock (draft): CI failing (1)
- [Project-HAMi/HAMi#3700](https://github.com/Project-HAMi/HAMi/pull/3700) fix(device-plugin): skip a GPU that is lost or needs a reset at startup (draft): CI failing (1)
- [google/mantis#128](https://github.com/google/mantis/pull/128) fix(mcp): take a changed file's name as it is on posix: changes requested
- [google/mantis#150](https://github.com/google/mantis/pull/150) fix(gate): a rename or deletion only matches findings at the exact old path: changes requested
- [moezdil/siltide#191](https://github.com/moezdil/siltide/pull/191) Restrict downloads to HTTPS and bound the DaemonSet's ephemeral storage: CI failing (1), no activity for 35 days
- [vllm-project/vllm-omni#10540](https://github.com/vllm-project/vllm-omni/pull/10540) [Bugfix] Validate profile_prefix like vLLM 0.33: CI failing (1)

## All

| Pull request | Title | Open | Behind | Conflicts | CI | Review | Last activity |
|---|---|---|---|---|---|---|---|
| [NVIDIA/knavigator#315](https://github.com/NVIDIA/knavigator/pull/315) | fix(engine): replace a PriorityClass whose value changes | 9d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#324](https://github.com/NVIDIA/knavigator/pull/324) | fix(engine): count a pod once in CheckPod | 7d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#329](https://github.com/NVIDIA/knavigator/pull/329) | fix(cmd): keep the registry across the workflows of a run | 5d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#330](https://github.com/NVIDIA/knavigator/pull/330) | fix(server): run one workflow at a time | 5d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#331](https://github.com/NVIDIA/knavigator/pull/331) | fix(utils): read non-string YAML keys in CheckObj states | 5d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#332](https://github.com/NVIDIA/knavigator/pull/332) | fix(metrics): delete the occupancy of a node without allocatable | 5d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#333](https://github.com/NVIDIA/knavigator/pull/333) | fix(engine): reject an empty task instead of panicking | 5d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#334](https://github.com/NVIDIA/knavigator/pull/334) | fix(scripts): let the kuberay-operator install run twice | 5d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#335](https://github.com/NVIDIA/knavigator/pull/335) | fix(engine): keep backslashes in the pod name regexp | 5d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#336](https://github.com/NVIDIA/knavigator/pull/336) | fix(results): count preemption events in interim summaries | 5d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#337](https://github.com/NVIDIA/knavigator/pull/337) | fix(utils): read a relative certificate-authority from the kubeconfig's directory | 5d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#338](https://github.com/NVIDIA/knavigator/pull/338) | fix(engine): reject a template document that renders no object | 5d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#340](https://github.com/NVIDIA/knavigator/pull/340) | fix(results): drop stale summary gauges between pushes | 5d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#341](https://github.com/NVIDIA/knavigator/pull/341) | fix(benchmarks): match NonIndexed jobset pods in the combo workflows | 4d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#342](https://github.com/NVIDIA/knavigator/pull/342) | docs(volcano): the example workflow needs the normal-priority class | 4d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#344](https://github.com/NVIDIA/knavigator/pull/344) | fix(engine): check node labels of finished pods in CheckPod | 4d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#345](https://github.com/NVIDIA/knavigator/pull/345) | fix(engine): reject SubmitTrace accounts whose weights are missing or negative | 4d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#346](https://github.com/NVIDIA/knavigator/pull/346) | fix(results): keep preemption events past the event cap | 4d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#347](https://github.com/NVIDIA/knavigator/pull/347) | fix(scripts): apply the KWOK pod-complete override in install_kwok.sh | 4d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#348](https://github.com/NVIDIA/knavigator/pull/348) | fix(build): build Linux binaries for the image | 3d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#349](https://github.com/NVIDIA/knavigator/pull/349) | fix(scripts): run the gang-scheduling and scaling benchmarks from any directory | 3d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#350](https://github.com/NVIDIA/knavigator/pull/350) | fix(scripts): run the mixed and starvation benchmarks from any directory | 3d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#351](https://github.com/NVIDIA/knavigator/pull/351) | fix(engine): stop helm with SIGTERM so its release is not left locked | 3d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#352](https://github.com/NVIDIA/knavigator/pull/352) | fix(engine): clean up objects registered without nameFormat | 3d | 0 | no | passing (1) | approved | 0d ago |
| [NVIDIA/knavigator#353](https://github.com/NVIDIA/knavigator/pull/353) | fix(results): do not count replacement pods as extra job pods | 2d | 0 | no | passing (1) | changes requested | 0d ago |
| [NVIDIA/knavigator#357](https://github.com/NVIDIA/knavigator/pull/357) | fix(charts): keep DaemonSet pods running in the KWOK pod-complete override | 0d | 0 | no | passing (1) | review required | 0d ago |
| [NVIDIA/knavigator#358](https://github.com/NVIDIA/knavigator/pull/358) | fix(cmd): reject arguments left after the flags | 0d | 0 | no | passing (1) | review required | 0d ago |
| [NVIDIA/knavigator#359](https://github.com/NVIDIA/knavigator/pull/359) | fix(kai): let the MPIJob workflow reuse existing queues | 0d | 0 | no | passing (1) | review required | 0d ago |
| [Project-HAMi/HAMi-WebUI#333](https://github.com/Project-HAMi/HAMi-WebUI/pull/333) | feat: add an AMD provider (draft) | 66d | 153 | yes | pending (1) | review required | 66d ago |
| [Project-HAMi/HAMi#3672](https://github.com/Project-HAMi/HAMi/pull/3672) | fix(vgpumonitor): leave out slots of processes that exited without cleanup | 4d | 4 | no | failing (1) | - | 0d ago |
| [Project-HAMi/HAMi#3696](https://github.com/Project-HAMi/HAMi/pull/3696) | fix(chart): order MIG allowlist entries by NVML name (draft) | 3d | 4 | ? | failing (1) | review required | 0d ago |
| [Project-HAMi/HAMi#3697](https://github.com/Project-HAMi/HAMi/pull/3697) | test(e2e): check device cordon against the AMD mock (draft) | 3d | 4 | ? | failing (1) | review required | 0d ago |
| [Project-HAMi/HAMi#3700](https://github.com/Project-HAMi/HAMi/pull/3700) | fix(device-plugin): skip a GPU that is lost or needs a reset at startup (draft) | 3d | 4 | ? | failing (1) | review required | 0d ago |
| [agent-substrate/substrate#3882](https://github.com/agent-substrate/substrate/pull/3882) | MicroVM restores keep sparse files sparse | 27d | 0 | no | passing (12) | review required | 0d ago |
| [agent-substrate/substrate#3915](https://github.com/agent-substrate/substrate/pull/3915) | atelet: return Unavailable when Run or Restore fails to reset actor dirs | 26d | 0 | no | passing (12) | review required | 0d ago |
| [dsx-ai-factory/topograph#726](https://github.com/dsx-ai-factory/topograph/pull/726) | fix(translate): split direct nodes off switches that also have child switches | 10d | 0 | no | passing (3) | review required | 0d ago |
| [google/mantis#128](https://github.com/google/mantis/pull/128) | fix(mcp): take a changed file's name as it is on posix | 9d | 0 | no | passing (6) | changes requested | 0d ago |
| [google/mantis#146](https://github.com/google/mantis/pull/146) | fix(gvisor): listing a missing directory is a file not found error | 7d | 0 | no | passing (6) | review required | 1d ago |
| [google/mantis#150](https://github.com/google/mantis/pull/150) | fix(gate): a rename or deletion only matches findings at the exact old path | 6d | 0 | no | passing (6) | changes requested | 0d ago |
| [google/mantis#152](https://github.com/google/mantis/pull/152) | fix(gateway): redact a whole slack token and camelcase, typed and go credential assignments | 5d | 0 | no | passing (6) | review required | 1d ago |
| [google/mantis#153](https://github.com/google/mantis/pull/153) | fix(pr_scan): a credential rejection keeps a block already found | 5d | 0 | no | passing (6) | review required | 0d ago |
| [google/mantis#154](https://github.com/google/mantis/pull/154) | fix(config): read MANTIS_MAX_INPUT_TOKENS the way the cli flag is read | 5d | 0 | no | passing (6) | approved | 0d ago |
| [google/mantis#155](https://github.com/google/mantis/pull/155) | fix(pr_scan): do not export over a base knowledge that could not be imported | 5d | 0 | no | passing (6) | review required | 0d ago |
| [google/mantis#156](https://github.com/google/mantis/pull/156) | fix(cost): backfill a campaign from its latest ledger row | 5d | 0 | no | passing (6) | review required | 0d ago |
| [google/mantis#158](https://github.com/google/mantis/pull/158) | fix(knowledge): skip a coverage field of the wrong type instead of failing the import | 4d | 0 | no | passing (6) | approved | 0d ago |
| [google/mantis#159](https://github.com/google/mantis/pull/159) | fix(main): drop planner targets under an excluded path | 4d | 0 | no | passing (6) | review required | 0d ago |
| [google/mantis#160](https://github.com/google/mantis/pull/160) | fix(database): match a campaign's scope by exact case | 4d | 0 | no | passing (6) | approved | 0d ago |
| [google/mantis#162](https://github.com/google/mantis/pull/162) | fix(configure): check-clean also refuses a real top-level project | 3d | 0 | no | passing (6) | approved | 0d ago |
| [google/mantis#163](https://github.com/google/mantis/pull/163) | fix(pr_scan): say that no changed file was fully audited | 1d | 0 | no | passing (6) | review required | 1d ago |
| [google/mantis#164](https://github.com/google/mantis/pull/164) | fix(mcp): report a cut caller list as truncated | 1d | 0 | no | passing (6) | review required | 1d ago |
| [moezdil/siltide#191](https://github.com/moezdil/siltide/pull/191) | Restrict downloads to HTTPS and bound the DaemonSet's ephemeral storage | 35d | 0 | no | failing (1) | - | 35d ago |
| [vllm-project/vllm-omni#10540](https://github.com/vllm-project/vllm-omni/pull/10540) | [Bugfix] Validate profile_prefix like vLLM 0.33 | 26d | 2 | ? | failing (1) | review required | 0d ago |
| [vllm-project/vllm-omni#9594](https://github.com/vllm-project/vllm-omni/pull/9594) | [Model] Replace deprecated torch sdp_kernel in CovoAudio token2wav | 45d | 0 | no | pending (5) | review required | 0d ago |
