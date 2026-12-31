# Open pull requests, 2026-12-31

47 open pull requests by @moezdil. Written every day by the daily-report workflow.

## Needs attention

- [NVIDIA/knavigator#353](https://github.com/NVIDIA/knavigator/pull/353) fix(results): do not count replacement pods as extra job pods: changes requested
- [Project-HAMi/HAMi-WebUI#333](https://github.com/Project-HAMi/HAMi-WebUI/pull/333) feat: add an AMD provider (draft): conflicts, no activity for 84 days
- [dsx-ai-factory/topograph#726](https://github.com/dsx-ai-factory/topograph/pull/726) fix(translate): split direct nodes off switches that also have child switches: changes requested
- [google/mantis#219](https://github.com/google/mantis/pull/219) fix(config): apply the budget from workflow.local.json: changes requested
- [google/mantis#222](https://github.com/google/mantis/pull/222) fix(pr_scan): redact credentials in annotations: changes requested
- [google/mantis#223](https://github.com/google/mantis/pull/223) fix(llm-gateway): redact a private key cut before its end line: changes requested
- [google/mantis#224](https://github.com/google/mantis/pull/224) fix(cost): keep newer content when backfilling an older campaign: changes requested
- [google/mantis#226](https://github.com/google/mantis/pull/226) fix(patch): apply every section of a file and keep crlf in the python fallback: changes requested
- [google/mantis#228](https://github.com/google/mantis/pull/228) fix(tools): report the exit code, timeout and stderr of a custom tool: changes requested
- [google/mantis#232](https://github.com/google/mantis/pull/232) fix(patch): report the first error when the retry fails too: changes requested
- [google/mantis#233](https://github.com/google/mantis/pull/233) fix(evolve): keep targets with the same directory name apart: changes requested
- [google/mantis#234](https://github.com/google/mantis/pull/234) fix(mcp): check files a diff lists without hunks: changes requested
- [google/mantis#235](https://github.com/google/mantis/pull/235) fix(knowledge): export paths relative to the repo for a sub-directory scan: changes requested
- [google/mantis#237](https://github.com/google/mantis/pull/237) fix(pr_scan): move known findings with a renamed file in the knowledge refresh: changes requested
- [google/mantis#238](https://github.com/google/mantis/pull/238) fix(knowledge): import both findings that share a signature: changes requested
- [google/mantis#239](https://github.com/google/mantis/pull/239) fix(database): keep two distant defects of one class apart: changes requested
- [moezdil/siltide#191](https://github.com/moezdil/siltide/pull/191) Restrict downloads to HTTPS and bound the DaemonSet's ephemeral storage: CI failing (1), no activity for 52 days

## All

| Pull request | Title | Open | Behind | Conflicts | CI | Review | Last activity |
|---|---|---|---|---|---|---|---|
| [NVIDIA/knavigator#330](https://github.com/NVIDIA/knavigator/pull/330) | fix(server): run one workflow at a time | 23d | 0 | no | passing (1) | approved | 5d ago |
| [NVIDIA/knavigator#349](https://github.com/NVIDIA/knavigator/pull/349) | fix(scripts): run the gang-scheduling and scaling benchmarks from any directory | 21d | 0 | no | passing (1) | approved | 5d ago |
| [NVIDIA/knavigator#353](https://github.com/NVIDIA/knavigator/pull/353) | fix(results): do not count replacement pods as extra job pods | 19d | 0 | no | passing (1) | changes requested | 2d ago |
| [NVIDIA/knavigator#364](https://github.com/NVIDIA/knavigator/pull/364) | fix(scripts): keep the YuniKorn admission controller off KWOK nodes | 13d | 0 | no | passing (1) | review required | 5d ago |
| [NVIDIA/knavigator#365](https://github.com/NVIDIA/knavigator/pull/365) | docs: let the examples and benchmarks run again on the same cluster | 13d | 0 | no | passing (1) | review required | 5d ago |
| [NVIDIA/knavigator#366](https://github.com/NVIDIA/knavigator/pull/366) | fix(scripts): make topology-model/run-kueue.sh honor -kubeconfig and -kubectx | 13d | 0 | no | passing (1) | review required | 5d ago |
| [NVIDIA/knavigator#367](https://github.com/NVIDIA/knavigator/pull/367) | fix(scripts): put the domain above the sub-domain in the topology-model Kueue Topology | 12d | 0 | no | passing (1) | review required | 5d ago |
| [NVIDIA/knavigator#370](https://github.com/NVIDIA/knavigator/pull/370) | fix(results): stop counting a late-seen pod deletion as overbooking | 10d | 0 | no | passing (1) | review required | 5d ago |
| [NVIDIA/knavigator#371](https://github.com/NVIDIA/knavigator/pull/371) | fix(build): fail make build when a binary does not compile | 3d | 0 | no | passing (1) | review required | 3d ago |
| [NVIDIA/knavigator#372](https://github.com/NVIDIA/knavigator/pull/372) | fix(engine): let CheckPod check nodeLabels without status | 3d | 0 | no | passing (1) | review required | 3d ago |
| [NVIDIA/knavigator#373](https://github.com/NVIDIA/knavigator/pull/373) | fix(engine): let Configure delete a namespace or PriorityClass that is absent | 3d | 0 | no | passing (1) | review required | 3d ago |
| [NVIDIA/knavigator#374](https://github.com/NVIDIA/knavigator/pull/374) | fix(engine): set _NAME_ for podNameFormat when the template names the object | 3d | 0 | no | passing (1) | review required | 3d ago |
| [NVIDIA/knavigator#375](https://github.com/NVIDIA/knavigator/pull/375) | fix(engine): name the object in the SubmitObj create error | 3d | 0 | no | passing (1) | review required | 3d ago |
| [NVIDIA/knavigator#376](https://github.com/NVIDIA/knavigator/pull/376) | fix(scripts): quote PATH and LD_LIBRARY_PATH in print_env.sh | 3d | 0 | no | passing (1) | review required | 3d ago |
| [NVIDIA/knavigator#377](https://github.com/NVIDIA/knavigator/pull/377) | fix(server): reject a posted workflow that fails validation | 3d | 0 | no | passing (1) | review required | 3d ago |
| [NVIDIA/knavigator#378](https://github.com/NVIDIA/knavigator/pull/378) | fix(results): do not count pods of no job as a job in evictions_by_priority | 3d | 0 | no | passing (1) | review required | 3d ago |
| [NVIDIA/knavigator#379](https://github.com/NVIDIA/knavigator/pull/379) | fix(engine): reject a duplicate SubmitObj task ID before it creates objects | 3d | 0 | no | passing (1) | review required | 3d ago |
| [NVIDIA/knavigator#380](https://github.com/NVIDIA/knavigator/pull/380) | fix(results): remove old partial files in a run without -results.report-interval | 3d | 0 | no | passing (1) | review required | 3d ago |
| [NVIDIA/knavigator#381](https://github.com/NVIDIA/knavigator/pull/381) | fix(config): name the workflow file in parse and validation errors | 3d | 0 | no | passing (1) | review required | 3d ago |
| [NVIDIA/knavigator#382](https://github.com/NVIDIA/knavigator/pull/382) | fix(scripts): honor a relative -kubeconfig in topology-shapes/run-kueue.sh | 3d | 0 | no | passing (1) | review required | 3d ago |
| [NVIDIA/knavigator#383](https://github.com/NVIDIA/knavigator/pull/383) | fix(engine): keep labels and annotations when Configure updates a config map | 3d | 0 | no | passing (1) | review required | 3d ago |
| [Project-HAMi/HAMi-WebUI#333](https://github.com/Project-HAMi/HAMi-WebUI/pull/333) | feat: add an AMD provider (draft) | 84d | 159 | yes | pending (1) | review required | 84d ago |
| [agent-substrate/substrate#3882](https://github.com/agent-substrate/substrate/pull/3882) | MicroVM restores keep sparse files sparse | 44d | 0 | no | passing (12) | review required | 3d ago |
| [agent-substrate/substrate#3915](https://github.com/agent-substrate/substrate/pull/3915) | atelet: return Unavailable when Run or Restore fails to reset actor dirs | 44d | 0 | no | passing (12) | review required | 3d ago |
| [dsx-ai-factory/topograph#726](https://github.com/dsx-ai-factory/topograph/pull/726) | fix(translate): split direct nodes off switches that also have child switches | 27d | 0 | no | passing (5) | changes requested | 0d ago |
| [google/mantis#219](https://github.com/google/mantis/pull/219) | fix(config): apply the budget from workflow.local.json | 3d | 15 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#222](https://github.com/google/mantis/pull/222) | fix(pr_scan): redact credentials in annotations | 3d | 15 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#223](https://github.com/google/mantis/pull/223) | fix(llm-gateway): redact a private key cut before its end line | 3d | 15 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#224](https://github.com/google/mantis/pull/224) | fix(cost): keep newer content when backfilling an older campaign | 3d | 15 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#226](https://github.com/google/mantis/pull/226) | fix(patch): apply every section of a file and keep crlf in the python fallback | 3d | 15 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#228](https://github.com/google/mantis/pull/228) | fix(tools): report the exit code, timeout and stderr of a custom tool | 3d | 15 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#232](https://github.com/google/mantis/pull/232) | fix(patch): report the first error when the retry fails too | 3d | 15 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#233](https://github.com/google/mantis/pull/233) | fix(evolve): keep targets with the same directory name apart | 3d | 15 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#234](https://github.com/google/mantis/pull/234) | fix(mcp): check files a diff lists without hunks | 2d | 15 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#235](https://github.com/google/mantis/pull/235) | fix(knowledge): export paths relative to the repo for a sub-directory scan | 2d | 15 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#237](https://github.com/google/mantis/pull/237) | fix(pr_scan): move known findings with a renamed file in the knowledge refresh | 2d | 0 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#238](https://github.com/google/mantis/pull/238) | fix(knowledge): import both findings that share a signature | 2d | 15 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#239](https://github.com/google/mantis/pull/239) | fix(database): keep two distant defects of one class apart | 2d | 15 | no | passing (6) | changes requested | 1d ago |
| [google/mantis#247](https://github.com/google/mantis/pull/247) | fix(main): scan the files at the repository root in cross-functional mode | 1d | 0 | no | passing (6) | review required | 1d ago |
| [google/mantis#248](https://github.com/google/mantis/pull/248) | fix(mcp): report an ambiguous symbol in find_callees | 1d | 0 | no | passing (6) | review required | 1d ago |
| [google/mantis#249](https://github.com/google/mantis/pull/249) | fix(index): name elixir functions that have a guard | 1d | 0 | no | passing (6) | review required | 1d ago |
| [google/mantis#250](https://github.com/google/mantis/pull/250) | fix(index): record the called name of a generic method call | 0d | 0 | no | passing (6) | review required | 0d ago |
| [google/mantis#251](https://github.com/google/mantis/pull/251) | fix(memory): count runs, not rows, for a recurring lineage | 0d | 0 | no | passing (6) | review required | 0d ago |
| [google/mantis#252](https://github.com/google/mantis/pull/252) | fix(database): keep concept ids across an okf export and import | 0d | 0 | no | passing (6) | review required | 0d ago |
| [moezdil/siltide#191](https://github.com/moezdil/siltide/pull/191) | Restrict downloads to HTTPS and bound the DaemonSet's ephemeral storage | 52d | 0 | no | failing (1) | - | 52d ago |
| [vllm-project/vllm-omni#10540](https://github.com/vllm-project/vllm-omni/pull/10540) | [Bugfix] Validate profile_prefix like vLLM 0.33 | 44d | 124 | no | passing (7) | review required | 2d ago |
| [vllm-project/vllm-omni#9594](https://github.com/vllm-project/vllm-omni/pull/9594) | [Model] Replace deprecated torch sdp_kernel in CovoAudio token2wav | 62d | 124 | no | passing (7) | review required | 2d ago |
