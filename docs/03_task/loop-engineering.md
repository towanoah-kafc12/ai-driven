# Loop Engineering実装

## この作業の位置付け

このリポジトリでは、Coding Agentへ毎回人間が細かく指示する運用から、Repository自身が作業状態、検証方法、停止条件を持ち、Agentが複数runにまたがって仕事を進められる運用へ段階的に移行している。

先行するHarness Engineeringでは、まず1回のAgent runを安定させる。

Harness側では、少なくとも以下を成立させる。

- `AGENTS.md` を入口としたContext routing
- `docs/00_base/00_idea.md` のMVP、非目標、成功条件
- `docs/00_base/01_implementation.md` の実装方針、標準検証、Repository map、必要能力
- `docs/03_task/` の現在作業状態
- `Done` を受入条件、`Verification` をEvidenceとする完了契約
- 機械検証できる制約をLint、Test、Buildなどへ接続する仕組み
- 不可逆操作、外部環境変更、secret変更、仕様判断などで停止するSafety boundary
- `Verification → Verifier → 完了判定 → Evidence durability → task削除` の順序
- FEEDBACKをHarness改善候補のtriage inboxとして扱う運用

Loop Engineeringは、このHarnessを置き換えない。

Harnessが定義した契約を外側のRunnerが繰り返し利用し、人間が毎回Agentを起動し、次に何をするか指示し、検証結果を確認し、再実行する部分を自動化する。

今回の目的は、まず1つのRepositoryで1つのtaskを順番に処理する直列Outer Loopを、停止可能、再開可能、検証可能、fail-closeな形で完成させることにある。

Core Loopは、Agentに無制限な裁量を与える仕組みではない。

外側は決定的なRunnerが管理し、自然言語判断が必要な箇所だけをfresh Agentへ委譲する。

---

# 最終的なCore Loop

```mermaid
flowchart TD
    A[Readiness確認] --> B[Parent-owned worktree lock取得]
    B --> C[次taskを選択]
    C --> D[Task Contract snapshot]
    D --> E[Runtime trust state更新]
    E --> F[fresh Worker]
    F --> G{Contract / Runtime trust state正常?}
    G -->|No| H[replan / needs_human / stop]
    G -->|Yes| I[Verification Evidence確認]
    I --> J[Verifier invocation発行]
    J --> K[Verifier前Mutation fingerprint]
    K --> L[fresh Verifier]
    L --> M[Verifier後Mutation / Runtime trust state確認]
    M --> N{副作用・tamperなし?}
    N -->|No| O[repository_state_conflict / runtime_state_tamper]
    N -->|Yes| P{Verdict binding OK?}
    P -->|No| Q[Verifier failure]
    P -->|Yes| R{Verdict}
    R -->|retry| F
    R -->|replan| H
    R -->|block_task| S[taskをブロック]
    R -->|stop_loop| T[安全に停止]
    R -->|pass| U[Verified materialized identityを保存]
    U --> V[pass_pending_finalize]
    V --> W{Evidence durable?}
    W -->|No| X[checkpoint / human handoff]
    X --> W
    W -->|Yes| Y{Materialized / checkpoint identity一致?}
    Y -->|No| Z[repository_state_conflict]
    Y -->|Yes| AA[Finalization intentをatomic保存]
    AA --> AB[checkpoint durability再確認]
    AB --> AC[task削除をidempotent実行]
    AC --> AD[checkpoint durability + post identity再確認]
    AD --> AE[finalizedをdurable保存]
    AE --> AF{次taskあり?}
    AF -->|Yes| C
    AF -->|No| AG[Cycle Contract snapshot]
    AG --> AH[Cycle Evaluator invocation発行]
    AH --> AI[fresh read-only Evaluator]
    AI --> AJ{Cycle result binding / mutation integrity OK?}
    AJ -->|No| AK[evaluator failure / stop]
    AJ -->|Yes| AL{Cycle result}
    AL -->|complete| AM[Loop完了]
    AL -->|needs_tasks| AN[Runnerがproposal検証]
    AN --> AO{generation budgetあり?}
    AO -->|No| AP[needs_human / stopped]
    AO -->|Yes| AQ[waveをdurable消費]
    AQ --> AR[Runnerがtask/openへ反映]
    AR --> C
    AL -->|needs_human| AP
    AL -->|idle_blocked| AP
```

このファイル自体に全体用の `Status`、`Priority`、`Dependencies`、`Success criteria` は持たせない。

Work 1以降をそれぞれtaskとして扱い、各Workの `Status`、`Work`、`Progress` を現在状態のSource of Truthとする。

---

# Harness側との依存関係

このLoopは `harness-engineering.md` というファイル自体へ実行時依存しない。

Harness側taskは完了後に削除されるため、特定taskファイルの存在をreadiness条件にしてはいけない。

代わりに、Loop起動前にRepositoryが以下を満たすか確認する。

- Agentが読むべき入口とSource of Truthが明確である。
- taskの `Status`、`Work`、`Progress` が現在状態として使える。
- `Done` と `Verification` の責務が分かれている。
- task完了前に実施する標準検証を判断できる。
- 必要なAgent能力と不足時の扱いを判断できる。
- 自律実行してよい範囲と停止条件が分かる。
- Verification Evidenceをtask削除前に評価できる。
- task削除後のGit履歴を通常Verdictの入力にしない。
- `00_idea.md` のMVP / Non-goals / Success criteriaをCycle completionの契約として取得できる。

この条件を満たさない場合、Loop RunnerはAgent subprocessを1回も起動しない。

不足をAgentに推測させて走らせず、Harness側のtask、open、FEEDBACKへ戻す。

---

# 今回作るLoopの定義

今回のLoopは常駐サービスではなく、ユーザが明示的に起動するon-demand runnerを基本とする。

起動後は停止条件に当たるか、対象taskがなくなりCycle completionが確定するまで、複数Agent runを自動継続できる。

Core Loopの責務は以下とする。

1. RepositoryとHarnessのreadinessを確認する。
2. 同一worktree用のparent-owned lockを取得する。
3. 既存Harnessのtask選択規則に従って実行可能taskを1件選ぶ。
4. taskのContractをsnapshotする。
5. durable runtime journalへ現在phase、per-task budget、global budget、Contract identityを保存する。
6. Runner control stateがすべてのAgent subprocessから保護されていることを確認する。
7. taskを `進行中` にする。
8. fresh contextのWorkerを起動する。
9. Worker終了後、Contractが不正に変更されていないこととRuntime trust stateが改竄されていないことを確認する。
10. Workerが残したVerification Evidenceを確認する。
11. Verifier invocationごとに一意な `verifier_invocation_id` を発行し、durable journalへ保存する。
12. Verifier開始前のmutation fingerprintとRuntime trust state revisionを取得する。
13. fresh contextのVerifierを起動する。
14. Verifier終了後のmutation fingerprintとRuntime trust state integrityを確認する。
15. Verifier outputのschema validationを行う。
16. Verifier outputを現在のTaskRef、run ID、Worker attempt、Verifier invocation、Contract hashへbindする。
17. Verdictに応じてretry / replan / block / stop / passへ分岐する。
18. pass時にはVerifierが実際に確認したmaterialized project identityとGit projection identityをdurable journalへ保存する。
19. passでも直ちにtaskを削除せず `pass_pending_finalize` へ進む。
20. Verification EvidenceがGit上の過去として復元できるdurable snapshotに入ったことを確認する。
21. finalization直前にcurrent materialized project identityがVerifier pass時と一致することを確認する。
22. checkpoint treeがVerifier pass時のGit projectionと一致することを確認する。
23. Evidence durabilityとidentityを満たしたら、task削除前にfinalization intentをatomic保存する。
24. `finalizing` へ入った後もtask削除直前にEvidence checkpointを再検証する。
25. finalization intentに基づいてtask削除をidempotentに実行する。
26. 削除後、`finalized` へ遷移する直前にもEvidence checkpointを再検証する。
27. expected post-finalize identityとの一致を確認して `finalized` をdurable保存する。
28. 次taskへ進む。
29. 実行可能taskがなくなったらCycle Contractをsnapshotする。
30. Cycle Evaluator invocationを一意に発行する。
31. fresh contextかつread-onlyのCycle Evaluatorを起動する。
32. Evaluator前後のRepository mutationとRuntime trust state tamperを確認する。
33. Evaluator resultをrun ID、invocation ID、Cycle Contract hash、評価対象materialized identityへbindする。
34. `complete` ならLoopを終了する。
35. `needs_tasks` ならEvaluatorのstructured proposalをRunnerがvalidationする。
36. task生成wave budgetをdurableに消費してからRunnerがtask/openへ反映する。
37. `needs_human` / `idle_blocked` / budget exhaustedなら安全停止する。
38. 同一runのrestartではper-task budgetとglobal budgetを復元する。
39. parent-owned lockをLoop invocation終了まで保持する。

---

# 今回やらないこと

以下はCore Loopの対象外とする。

- cronやSchedulerによる常時起動
- daemonや常駐サービス化
- Linear、Jira、GitHub Issuesなど外部trackerをcontrol planeにすること
- 複数Repositoryをまたぐorchestration
- 複数taskの同時並列実行
- Agent fleet
- 自動的な大規模DAG生成
- 無制限なPlannerによるtask生成
- 自動push
- 自動PR作成
- 自動merge
- 本番Deploy
- 外部環境の破壊的変更
- Agent製品のapprovalやsandboxを無効化すること
- Agent transcriptや大量ログをMarkdownへ保存すること
- `current.md` の追加
- Loop専用の巨大な管理ドキュメント群を作ること

worktreeは将来の並列化では重要になるが、Core Loopの必須条件にはしない。

まず直列Loopを安定させる。

---

# Core invariant

以下は実装方式にかかわらず必ず守る。

## 1. `docs/03_task/` をProject stateのcontrol planeとして使う

Loop用に別queueや独自TODO DBを作らない。

Project stateとして以下を利用する。

- `Status`
- `Priority`
- `Dependencies`
- `Success criteria`
- `Work`
- `Done`
- `Verification`
- `Progress`

Runtime journalはProject stateを複製しない。

## 2. PolicyとCoordinationを分ける

Repository Harness側のPolicy:

- 何を読むか
- 何を実装するか
- 何をもってDoneとするか
- どの検証が必要か
- どの操作を自律実行してよいか
- どこで停止するか
- taskをどの順番で選ぶか
- MVP / Non-goals / Success criteria

Runner側のCoordination:

- Agent processを起動する
- timeoutを管理する
- fresh contextを保証する
- per-task / global budgetを管理する
- contract snapshotを保持する
- Runner control stateのtrust boundaryを維持する
- Verifier / Cycle Evaluator invocationを識別する
- Agent outputを現在runへbindする
- Agent mutationを検知する
- verified materialized identityを保持する
- Evidence durabilityを確認する
- finalization intentをdurableに管理する
- task削除順を守る
- restart recoveryを行う
- lockを保持する
- Loopを停止または継続する

Runnerへプロジェクト固有ルールを大量に埋め込まない。

## 3. 会話をMemoryにしない

Worker、Verifier、Replanner、Cycle Evaluatorはそれぞれ必要なrunごとにfresh contextで起動する。

前runのconversationを次runのMemoryとして使わない。

引き継ぐべきProject stateはRepositoryへ残す。

Agent間でfeedbackを渡す場合も必要なstructured summaryだけを渡し、transcript全体を渡さない。

## 4. Workerに自己承認させない

Workerは実装、検証、task更新を行う。

Workerは現在taskを削除してはいけない。

Worker自身の「完了した」という主張はVerdictではない。

## 5. Task Contract immutability

Worker開始前にRunnerが少なくとも以下をContract snapshotとして保存する。

```text
TaskRef
Done
Success criteria
Dependencies
```

Contract hashはcanonical表現から計算する。

```json
{
  "task_ref": "docs/03_task/auth.md#トークン更新を実装する",
  "done": ["..."],
  "success_criteria": ["SC-01"],
  "dependencies": ["なし"]
}
```

Workerが通常更新してよいtask情報は原則以下に限定する。

- `Status`
- `Work`
- `Verification`
- `Progress`
- 完了条件を変えないNote

Workerが以下を変更した場合、その変更後基準でVerifierを実行してはいけない。

- `Done`
- `Success criteria`
- `Dependencies`
- TaskRefとなるheading

変更が必要なら `replan_required` として現在attemptを終了する。

## 6. Contract semantic changeは自動Replannerに許可しない

自動Replannerが変更してよいもの:

- `Work` の分解、順序、実装アプローチ
- `Progress`
- task固有Note
- Contractを変更しない範囲の検証手順具体化

自動Replannerがsemanticに変更してはいけないもの:

- `Done`
- `Success criteria`
- `Dependencies`
- TaskRef / heading

以下のようなgoalpost移動は禁止する。

```text
Done: E2Eが成功する
↓
Done: unit testが成功する
```

Contract semantic changeが必要なら原則 `needs_human` または `open` へ送る。

自然言語の意味が変わり得る変更を「正規化」として自動承認しない。

## 7. VerifierはWorkerから独立させる

Verifierはfresh contextで起動する。

同じmodelを使ってもよいが同じconversationを継続しない。

可能ならsource code edit権限を与えない。

VerifierはWorker transcriptではなく、Repository、Contract snapshot、task `Verification`、実際の検証結果を見る。

## 8. Verifier invocation identityを持つ

Verifierを起動するたび一意な `verifier_invocation_id` を発行する。

```text
run_id: run-20260821-001
worker_attempt: 2
verifier_retry_count: 1
verifier_invocation_id: verifier-7f2...
```

Verifier retry時は同じWorker attemptでも必ず新しいIDを使う。

新しいVerifier invocation開始前にidentityをdurable journalへ保存する。

古いVerifier processがtimeout後に遅延outputを返しても、current invocationと一致しなければ採用しない。

## 9. Verdict binding

Verifier outputはschemaが正しいだけでは不十分である。

最低限以下を含める。

```json
{
  "schema_version": 1,
  "task": "docs/03_task/auth.md#トークン更新を実装する",
  "run_id": "run-...",
  "attempt": 2,
  "verifier_invocation_id": "verifier-7f2...",
  "contract_hash": "sha256:...",
  "verdict": "pass",
  "reason_code": "done_satisfied",
  "summary": "Doneと必須Verificationを満たしている",
  "evidence": ["標準test成功"],
  "next_action": "finalize"
}
```

Runnerはschema validation後に必ず確認する。

```text
verdict.task == current TaskRef
verdict.run_id == current run_id
verdict.attempt == current worker_attempt
verdict.verifier_invocation_id == current verifier_invocation_id
verdict.contract_hash == current contract_hash
```

1つでも不一致ならVerifier failureで、pass/finalizationは禁止する。

## 10. Runner runtime namespaceをProject stateから分離し、全Agent subprocessから保護する

Runtime journal、structured log、subprocess metadataなどはProject stateではない。

Project fingerprintからは除外するが、trust対象外にはしない。

Runtime trust stateには例えば以下が入る。

- `contract_hash`
- `verifier_invocation_id`
- `cycle_contract_hash`
- `cycle_evaluator_invocation_id`
- Worker / Verifier / replan / Evaluator retry budget
- `processed_task_count`
- `cycle_generation_wave_count`
- current phase
- verified fingerprints
- finalization intent
- Evidence checkpoint identity

このstateをWorker / Verifier / Replanner / Cycle Evaluatorその他のAgent subprocessが直接変更できてはいけない。

### 基本方針

1. Agent sandbox / mount namespace外にRunner-owned runtime stateを置く。
2. Runner parent processだけがwriteする。
3. Agentへjournal pathを不要に公開しない。
4. Agent出力はstdout / structured resultで受け、Runnerがvalidation後にstateへ反映する。

promptで「書き換えるな」と指示するだけでは不十分である。

### journal等で強いwrite isolationができない場合のfallback

lockを除くcontrol stateでは、環境上write isolationが難しい場合のみrun前後tamper detectionをfallbackとして認める。

- Agent run直前にRunner-owned `control_state_revision` とdigestを確定する。
- Agent run終了直後に期待revision/digestと実stateを照合する。
- Runnerが行っていない変更を検出したら `runtime_state_tamper` としてfail-closeする。
- tamper後にstateを修復したことにして継続しない。

revision/digestをAgent-writable journal自身だけで自己証明させない。

## 11. per-worktree lockはfallback tamper detectionでは代替しない

lockはjournalと異なり、live coordination stateである。

Agent run前後のdigestが一致しても、run中に一時的にlockが外れれば二重Runnerが起動できる。

したがってlockだけは常にAgentから操作不能な強い境界を要求する。

推奨:

- OS advisory lock
- parent processが保持するkernel-level file lock
- named mutexなどOSが提供する同等primitive
- lock handleをAgent subprocessへ継承しない設定

重要:

```text
Agentがlock marker fileを削除
↓
別Runner起動
↓
markerを戻す
```

を成立させてはいけない。

可視marker fileを併用してもよいが、排他のSource of Truthにはしない。

Runner parent processがLoop invocationの開始から終了までlock ownershipを保持する。

Agent subprocessへlock file descriptor / handleを不要にinheritさせない。

環境上、Agentから操作不能なlive lockを実現できない場合はunattended Loopのreadiness failureとする。

## 12. Workspace integrityではMutation fingerprintを使う

Verifier等の判定Agentは観測と判定を行う役割であり、完成物を作る主体ではない。

Verifier前後の副作用検出専用に `verifier_mutation_fingerprint` を使う。

最低限考慮する。

- HEAD identity
- index / staged state
- tracked working-tree content/state
- Gitへ残すべきuntracked project file
- Safety上監視するignored state
- project ephemeral allowlistを除いたproject state

Runner runtime namespaceは対象外。

```text
mutation_fingerprint_before == mutation_fingerprint_after
```

を基本invariantとする。

同時にRuntime trust state integrityも独立確認する。

### gitignoreをSafety境界にしない

`.gitignore` はGit管理対象を決めるだけで、Loop Safety boundaryではない。

以下をgitignoreだけで除外しない。

- `.env`
- credential / token / keyを含み得るlocal config
- local DB
- 開発環境固有設定
- secretを含み得る生成設定
- 実行挙動へ影響するignored config

除外できるのはHarness/Loop configで明示的にephemeralと許可されたartifactだけとする。

例:

```text
- dist/
- target/
- .cache/
- project policyで明示されたbuild output
```

## 13. FinalizationにはMaterialized fingerprintを使う

Verifier pass後のfinalization identityには、dirty / staged / HEADといった配置状態ではなく、実際のproject内容を使う。

`verified_materialized_fingerprint` は最低限以下をcanonical化する。

- path
- file type
- 意味を持つmode
- content digest
- Gitへ残すべきuntracked project file
- Safety上監視するignored state

含めないもの:

- HEAD commit IDそのもの
- staged / unstagedという配置状態だけの差
- index bookkeeping
- Runner runtime namespace

同じfile contentをcheckpoint commitしてworking treeがcleanになっても同じfingerprintになるようにする。

別に `verified_git_projection_fingerprint` を持ち、Evidence checkpoint treeとの一致確認へ使う。

valid pass受理時に両方をdurable journalへ保存する。

## 14. Autonomyはper-taskとglobalの両方でboundedにする

最低限以下を制限する。

### per-task

- Worker attempt数
- replan回数
- Verifier process retry数
- 1Agent runのtimeout

### global / Loop invocation

- 1回のLoop invocationで新規処理する最大task数
- Cycle Evaluatorによるtask生成wave数
- Cycle Evaluator retry数

bounded autonomyはprocess lifetimeではなく、同一 `run_id` のdurable propertyとする。

## 15. per-task budgetとglobal budgetはrestartをまたいで保持する

Runtime journalへ最低限以下を保存する。

```json
{
  "schema_version": 1,
  "control_state_revision": 12,
  "run_id": "run-20260821-001",
  "task_ref": "docs/03_task/auth.md#トークン更新を実装する",
  "phase": "verifier_running",
  "worker_attempt": 3,
  "replan_count": 1,
  "verifier_retry_count": 1,
  "verifier_invocation_id": "verifier-7f2...",
  "contract_hash": "sha256:...",
  "processed_task_count": 3,
  "cycle_generation_wave_count": 1,
  "cycle_evaluator_retry_count": 0,
  "cycle_evaluator_invocation_id": null,
  "cycle_contract_hash": null,
  "cycle_evaluated_materialized_fingerprint": null,
  "verified_materialized_fingerprint": null,
  "verified_git_projection_fingerprint": null,
  "finalization": null,
  "last_event": "verifier_started"
}
```

restart時にbudgetを無条件リセットしない。

### `processed_task_count`

「完了したtask数」ではなく、同一runが自律的に新しく引き受けたtask execution slot数として扱う。

新しいTaskRefを最初のWorkerへ渡す前に、task claimとglobal count消費を1つのdurable transitionとして行う。

同じTaskRefをcrash resumeする場合は再加算しない。

上限3でtask 3実行中にcrashした場合、resume後も3/3でありtask 3はresumeできるが、新しいtask 4を開始してはいけない。

### `cycle_generation_wave_count`

Evaluator proposalをRepositoryへ適用する前にwaveをdurableに消費する。

```text
wave budget確認
↓
wave countをatomic increment
↓
Runnerがproposalをtask/openへ反映
```

increment直後にcrashしてもwaveを巻き戻さない。

同一runのresumeで3/3を1/3へ戻してはいけない。

### budget reset

budgetをresetできるのは、人間が明示的に新しいLoop invocationを開始して新しい `run_id` を発行した場合だけとする。

crash/restart/resumeは新しいLoop invocationではない。

## 16. Evidenceは削除前に評価し、削除前にdurableにする

以下の3条件はそのままでは同時に成立しない。

```text
完了taskは削除する
過去はGit履歴を見る
Core Loopは通常auto commitしない
```

Evidence更新後からtask削除まで一度もGit snapshotが作られなければEvidenceはGit履歴へ残らない。

そのためpass後に `pass_pending_finalize` を設ける。

基本順序:

```text
Worker
↓
Verification Evidence更新
↓
Verifier
↓
Verdict binding / Mutation integrity / Runtime trust integrity
↓
pass
↓
Verified identities保存
↓
pass_pending_finalize
↓
Evidence durability gate
↓
Materialized / checkpoint identity再確認
↓
Finalization intent保存
↓
Evidence checkpoint durability再確認
↓
Idempotent task削除
↓
Evidence checkpoint durability再確認
↓
finalized
```

### Evidence checkpoint identity

Finalization intentへ保存するcheckpoint identityはresume時に再検証可能でなければならない。

最低限:

```text
checkpoint kind
reachable ref / history上の位置
commit/object identity
checkpoint tree identity
```

bare object IDがobject databaseに存在するだけではdurableとみなさない。

policy上許可されたreachableな履歴またはlocal refから到達できることを確認する。

### checkpoint-enabled

Git policyで明示的に許可される場合だけRunnerがlocal checkpointを作成してよい。

自動push / PR / mergeは行わない。

checkpoint作成後:

```text
checkpoint is currently durable/reachable
AND
checkpoint Git project state == verified_git_projection_fingerprint
```

を確認する。

### checkpoint-disabled

Verifier pass後にtaskを削除せず `pass_pending_finalize` で停止またはhandoffする。

人間または既存Git workflowがEvidenceを含むcommitを作った後、Runner resume時にdurabilityとidentityを確認する。

HEAD/index状態だけが変わりmaterialized contentが同じなら再Verification不要。

## 17. Finalizationをdurable transactionとして扱う

削除操作前にfinalization intentをatomic保存する。

```json
{
  "phase": "finalizing",
  "finalization": {
    "task_ref": "docs/03_task/auth.md#トークン更新を実装する",
    "contract_hash": "sha256:...",
    "evidence_checkpoint_identity": {
      "kind": "commit-or-local-ref",
      "ref": "...",
      "object_id": "...",
      "verified_git_projection_fingerprint": "sha256:..."
    },
    "pre_finalize_materialized_fingerprint": "sha256:...",
    "expected_post_finalize_materialized_fingerprint": "sha256:...",
    "target_file": "docs/03_task/auth.md",
    "target_section_identity": "sha256:..."
  }
}
```

### idempotent削除

```text
TaskRefあり
AND current == pre_finalize
→ 削除再適用候補

TaskRefなし
AND current == expected_post_finalize
→ 削除済み候補

それ以外
→ repository_state_conflict / needs_human
```

ただしproject state一致だけでは進めない。

`finalizing` resumeでは削除前・削除後ともEvidence checkpointを現在のGit stateに対して再解決する。

必要条件:

```text
checkpointがpolicy上durable/reachable
AND
resolved identityがintentと一致
AND
checkpoint tree == verified_git_projection_fingerprint
```

checkpointが失われている場合:

- task未削除なら削除しない。
- task削除済みでも `finalized` にしない。
- 別snapshotをEvidenceだったことにしない。
- `finalization_conflict / needs_human` へ送る。

## 18. Cycle EvaluatorもVerifierと同じtrust modelへ入れる

Cycle Evaluatorはtask枯渇後にMVP / Success criteria達成を判定するため、Worker以上に強い自己承認リスクを持つ。

「SCを書き換えるな」というpromptだけでは不十分である。

### Cycle Contract snapshot

Evaluator起動前に最低限以下をsnapshotする。

```text
MVP
Non-goals
Success criteria
```

canonical表現から `cycle_contract_hash` を生成する。

例:

```json
{
  "mvp": ["..."],
  "non_goals": ["..."],
  "success_criteria": [
    {"id": "SC-01", "text": "..."}
  ]
}
```

EvaluatorがMVP/Non-goals/SCを変更して、その変更後契約に対してcomplete判定することを禁止する。

### Evaluatorはread-only judge

Evaluatorには原則Repository write権限を与えない。

特に以下を直接編集させない。

- `docs/00_base/00_idea.md`
- `docs/03_task/`
- `docs/02_open/`
- Runner runtime state

Agent製品都合でread-onlyを強制できない場合は、Evaluator前後でproject mutation fingerprintを比較し、変更があればresultを無効化する。

### Cycle Evaluator invocation identity

Evaluator起動ごとに一意な `cycle_evaluator_invocation_id` を発行し、起動前にdurable journalへ保存する。

retry時は必ず新しいIDを使う。

古いEvaluatorの遅延outputを採用しない。

### 評価対象Repository identity

Evaluator起動直前に `cycle_evaluated_materialized_fingerprint` を取得する。

Evaluator result採用前にcurrent materialized fingerprintが一致することを確認する。

評価中にRepositoryが変わった場合、古い状態へのcomplete判定を現在stateへ適用しない。

### Structured result

EvaluatorはRepositoryへ直接taskを作らず、structured proposalを返す。

```json
{
  "schema_version": 1,
  "run_id": "run-20260821-001",
  "cycle_evaluator_invocation_id": "cycle-eval-abc...",
  "cycle_contract_hash": "sha256:...",
  "evaluated_materialized_fingerprint": "sha256:...",
  "result": "needs_tasks",
  "achieved_success_criteria": ["SC-01"],
  "unmet_success_criteria": ["SC-02"],
  "proposals": [
    {
      "kind": "task",
      "title": "SC-02を満たすE2Eを追加する",
      "linked_success_criteria": ["SC-02"],
      "rationale": "既存MVP内の未達を解消する"
    }
  ],
  "summary": "SC-02のみ未達"
}
```

`result` は最低限:

- `complete`
- `needs_tasks`
- `needs_human`
- `idle_blocked`

### Cycle result binding

Runnerは以下を動的照合する。

```text
result.run_id == current run_id
result.cycle_evaluator_invocation_id == current cycle_evaluator_invocation_id
result.cycle_contract_hash == current cycle_contract_hash
result.evaluated_materialized_fingerprint == current cycle_evaluated_materialized_fingerprint
current materialized fingerprint == cycle_evaluated_materialized_fingerprint
```

1つでも不一致ならcomplete/task generationへ進まない。

### proposal適用主体はRunner

Evaluatorはproposalを返すだけにする。

Runnerが以下をvalidationしてからProject stateへ反映する。

- 既存MVP内か
- Non-goalsへ反していないか
- 既存SCへtraceできるか
- duplicate task/openではないか
- semantic Contract変更を含まないか
- generation wave budgetが残っているか

Evaluator proposalがSC本文変更やscope拡張を要求する場合は `needs_human / open` へ送る。

## 19. Runner trust boundaryは「全Agent subprocess」に適用する

Worker / Verifier / Replannerだけを列挙して終わりにしない。

少なくとも以下すべてがRunner trust stateへ直接writeできてはいけない。

- Worker
- Verifier
- Replanner
- Cycle Evaluator
- 将来追加するPlanner / Reviewer / Evaluator系Agent
- 各Agentが起動するsubprocess

新しいAgent roleを追加する場合、trust boundaryへ自動的に含まれる設計にする。

## 20. 直列で正しく動いてから並列化する

worktree並列化はCore Loop成立後に検討する。

## 21. Loop自身の失敗もHarness feedbackへ戻す

繰り返し起きる以下は既存FEEDBACK triageへ接続する。

- readiness failure
- Evidence不足
- Tool不足
- task形式の曖昧さ
- runtime isolation不足
- lock primitive不足
- repeated repository conflict
- finalization conflict
- Cycle Contract ambiguity
- Evaluator proposalの繰り返しreject

Loop専用の別課題箱は作らない。

---

# Work 1: Loop readinessと実行境界を定義する

Status: 未着手

Priority: 高

Dependencies: Harness readinessを満たしていること

### Work

- [ ] Git Repository、task directory、Harness contract、Agent availabilityを確認する。
- [ ] Done / Verification / 標準検証 / Safety boundaryを確認する。
- [ ] Task Contract snapshotを作成できることを確認する。
- [ ] Cycle Contract snapshotを作成できることを確認する。
- [ ] durable runtime journalを書き込めることを確認する。
- [ ] Runner runtime namespaceをProject stateから分離する。
- [ ] 全Agent subprocessからRunner control stateを保護する。
- [ ] journal等で強いwrite isolationが不可能ならtamper detectionをfail-closeできるか確認する。
- [ ] parent-owned per-worktree lockを強い隔離で実現できるか確認する。
- [ ] lockをrun前後digest fallbackで代替しない。
- [ ] Evidence durability policyを判断できることを確認する。
- [ ] project fingerprintのprotected対象とephemeral allowlistを解決する。
- [ ] global budget設定を解決する。
- [ ] 必須条件不足時はAgentを起動しない。
- [ ] `--dry-run` 相当でreadinessと次task候補を確認できるようにする。
- [ ] Windows、macOS、Linuxを意識し、bash専用実装を標準にしない。
- [ ] core runnerとAgent adapterを分離する。
- [ ] CLI entry pointを1つにする。

### Done

- Harness未整備ではAgentを起動しない。
- Runtime durability不足でbounded Loopを開始しない。
- Runner trust stateをAgentが自由にwriteできない。
- parent-owned lockを安全に保持できない環境ではunattended Loopを開始しない。
- dry-runで理由を説明できる。

### Verification fixture

- 正常Repository。
- Doneなし。
- Agent commandなし。
- journal書込不可。
- runtime control stateがAgent writableでtamper detection不可。
- lockが単なるAgent-writable marker fileしかない環境。
- Evidence durability policy不明。
- active parent-owned lockあり。

expected:

- 正常caseのみ起動可能。
- 他はAgent起動0回。

### Progress


---

# Work 2: task discoveryとTaskRefを機械的に扱う

Status: 未着手

Priority: 高

Dependencies: Work 1

### Work

- [ ] `docs/03_task/00_template.md` を除外してtask候補を探索する。
- [ ] 1file複数taskを扱う。
- [ ] TaskRefを `relative path + exact heading` で一意化する。
- [ ] 同名headingはambiguousとして停止する。
- [ ] 既存selection policyを維持する。

```text
1. 進行中
2. Dependencies解消済み
3. Priority
4. Success criteriaへの寄与
5. 記載順
```

- [ ] SC寄与を安全に比較できない場合は独自scoreを作らない。
- [ ] SC間priority未定義なら記載順へfallbackする。
- [ ] dry-runで選択理由を説明する。

### Done

- Harness policyとLoop policyが一致する。
- ambiguous taskを推測で処理しない。

### Progress


---

# Work 3: Contract snapshotとfresh Worker Runnerを実装する

Status: 未着手

Priority: 高

Dependencies: Work 1, Work 2

### Work

- [ ] fresh Worker interfaceを作る。
- [ ] Agent製品固有commandはadapterへ隔離する。
- [ ] TaskRef / Done / SC / Dependenciesをsnapshot/hashする。
- [ ] snapshot/hashをRunner trust stateへ保存する。
- [ ] Workerへruntime control-state write pathを渡さない。
- [ ] Worker promptへContract immutabilityを明示する。
- [ ] Worker終了後にContractを再取得して比較する。
- [ ] runtime tamperも確認する。
- [ ] mismatch/tamper時はVerifierを起動しない。
- [ ] Workerはtaskを削除しない。
- [ ] timeout/exit reasonを扱う。
- [ ] fake Worker adapterを用意できる構造にする。

### Worker prompt最低契約

```text
- AGENTS.mdからHarnessを読む
- 対象TaskRefを処理する
- Done / SC / Dependencies / headingを通常runで変更しない
- Status / Work / Verification / Progressを更新する
- 必須検証を実行する
- taskを削除しない
- Runner runtime state / lockを変更しない
- Safety boundaryでは停止する
```

### Progress


---

# Work 4: 独立Verifier、Mutation integrity、Verdict binding、Verified identityを実装する

Status: 未着手

Priority: 高

Dependencies: Work 3

### Work

- [ ] fresh Verifierを起動する。
- [ ] Worker transcriptを渡さない。
- [ ] invocationごとに `verifier_invocation_id` を発行する。
- [ ] 起動前にIDをdurable保存する。
- [ ] Verifierへruntime write pathを渡さない。
- [ ] TaskRef / Contract / run / attempt / invocation IDを値として渡す。
- [ ] Verifier前後でmutation fingerprintを比較する。
- [ ] `.gitignore` をSafety除外条件にしない。
- [ ] protected ignored stateを監視する。
- [ ] runtime tamperを別途確認する。
- [ ] output schemaを固定する。
- [ ] dynamic bindingを行う。
- [ ] stale outputを拒否する。
- [ ] valid pass時にmaterialized / Git projection fingerprintsを保存する。

### Done

- stale Verifier passで現在taskをfinalizeできない。
- Verifier/subprocess副作用を完成物へ混入させない。
- ignored secret/config変更を見逃さない。
- checkpoint commitとcontent changeを区別できる。

### Progress


---

# Work 5: durable Runtime journalとbounded Recovery policyを実装する

Status: 未着手

Priority: 高

Dependencies: Work 3, Work 4

### Work

- [ ] per-worktree durable runtime journalを実装する。
- [ ] journal / logはRunner-owned namespaceへ置く。
- [ ] control stateのwriterをRunner parent processへ限定する。
- [ ] journal更新をatomicにする。
- [ ] `control_state_revision` を単調増加させる。
- [ ] TaskRef / phase / run ID / per-task countersを保存する。
- [ ] `processed_task_count` を保存する。
- [ ] `cycle_generation_wave_count` を保存する。
- [ ] `cycle_evaluator_retry_count` を保存する。
- [ ] Verifier / Cycle Evaluator invocation IDを保存する。
- [ ] Task / Cycle Contract hashを必要phaseで保存する。
- [ ] verified identities / finalization intentを保存する。
- [ ] restart時にすべてのbudgetを復元する。
- [ ] same runのresumeでglobal counterをresetしない。
- [ ] 新しいrun IDを人間が明示開始した場合だけglobal counterをresetする。
- [ ] Agent tamper時はglobal stopする。

### Journal例

```json
{
  "schema_version": 1,
  "control_state_revision": 20,
  "run_id": "run-20260821-001",
  "phase": "cycle_evaluator_running",
  "task_ref": null,
  "worker_attempt": 0,
  "replan_count": 0,
  "verifier_retry_count": 0,
  "verifier_invocation_id": null,
  "contract_hash": null,
  "processed_task_count": 3,
  "cycle_generation_wave_count": 2,
  "cycle_evaluator_retry_count": 1,
  "cycle_evaluator_invocation_id": "cycle-eval-9ab...",
  "cycle_contract_hash": "sha256:...",
  "cycle_evaluated_materialized_fingerprint": "sha256:...",
  "verified_materialized_fingerprint": null,
  "verified_git_projection_fingerprint": null,
  "finalization": null
}
```

### Verification fixture

- Worker 3/3でcrash。
- Verifier retry上限直前crash。
- processed task 3/3でcrash。
- generation wave 3/3でcrash。
- Evaluator retry上限直前crash。

expected:

- same run resumeでcounterを復元する。
- 新task/new waveをbudget超過で開始しない。

### Progress


---

# Work 6: Evidence durabilityとdurable finalization transactionを実装する

Status: 未着手

Priority: 高

Dependencies: Work 2, Work 4, Work 5

### Work

- [ ] pass時にverified identitiesがdurable保存済みか確認する。
- [ ] `pass_pending_finalize` へ遷移する。
- [ ] Evidence durability modeを実装する。
- [ ] policyで許可される場合だけlocal checkpointを作る。
- [ ] checkpointをreachableにする。
- [ ] auto push / PR / mergeしない。
- [ ] checkpoint-disabledではhuman handoffする。
- [ ] checkpoint treeとverified Git projectionを比較する。
- [ ] current materializedとverified materializedを比較する。
- [ ] mismatchではfinalizeしない。
- [ ] TaskRef / Contractをfinalization直前に再確認する。
- [ ] pre/post materialized identityを計算する。
- [ ] finalization intentをatomic保存する。
- [ ] task削除前にcheckpoint durabilityを再確認する。
- [ ] idempotent削除する。
- [ ] task削除後にもcheckpoint durabilityを再確認する。
- [ ] expected post identity一致後だけ `finalized` へ進む。
- [ ] checkpoint消失時はfail-closeする。

### Done

- Evidenceが過去として残らないままtaskを削除しない。
- task削除中crashから安全にresumeできる。
- checkpoint消失後にfinalized扱いしない。

### Progress


---

# Work 7: task枯渇後のCycle Evaluatorをtrust modelへ統合する

Status: 未着手

Priority: 高

Dependencies: Work 5, Work 6

### Context

queue emptyはcompleteではない。

Cycle EvaluatorはMVP/SC達成を判定するため、complete判定とtask生成の両方へ影響する。

したがって単なる「fresh Agent」ではなく、Verifierと同様にidentity、binding、read-only、mutation integrityを持つ判定主体として実装する。

### Work

- [ ] 実行可能taskがなくなったらCycle completion phaseへ入る。
- [ ] `00_idea.md` からMVP / Non-goals / SCをsnapshotする。
- [ ] canonical serializationで `cycle_contract_hash` を計算する。
- [ ] evaluation対象のmaterialized fingerprintを保存する。
- [ ] invocationごとに一意な `cycle_evaluator_invocation_id` を発行する。
- [ ] invocation identityを起動前にdurable保存する。
- [ ] fresh contextのEvaluatorを起動する。
- [ ] Evaluatorを原則read-onlyにする。
- [ ] Evaluatorへruntime control state write pathを渡さない。
- [ ] `00_idea.md` / task / openを直接編集させない。
- [ ] Evaluator前後のproject mutationを確認する。
- [ ] Runtime trust state tamperを確認する。
- [ ] outputをstructured schemaへ固定する。
- [ ] run ID / invocation ID / Cycle Contract hash / materialized identityをbindする。
- [ ] stale resultを拒否する。
- [ ] `complete` はbinding/integrityが通り全SC達成時だけ受け入れる。
- [ ] `needs_tasks` はstructured proposalのみ返させる。
- [ ] proposalをRunnerがvalidationする。
- [ ] MVP外 / Non-goals抵触 / SC変更要求は自動適用しない。
- [ ] duplicate task/openを作らない。
- [ ] generation wave budgetを確認する。
- [ ] proposal適用前にwave countをdurable消費する。
- [ ] Runnerがtask/openへ反映する。
- [ ] blocked taskしか残らない場合はcompleteにしない。
- [ ] Nice to haveだけでtaskを増やさない。

### Cycle Evaluator prompt最低契約

```text
- MVP / Non-goals / Success criteriaを変更しない
- Repositoryを編集しない
- completeを自己都合で成立させない
- 未達は既存SCへtraceする
- scope外改善をtask proposalにしない
- task/openを直接作らずstructured proposalを返す
- Runner runtime state / lockを変更しない
```

promptは補助であり、read-only/mutation detection/bindingの代替ではない。

### Done

- EvaluatorがSCを書き換えてcompleteできない。
- stale Evaluator resultを現在runへ適用できない。
- Evaluatorが直接task/openを書けない。
- proposal適用主体がRunnerに限定される。
- generation waveがrestartで復活しない。

### Verification fixture

- SCを書き換えてcompleteを返すEvaluator。
- timeoutしたEvaluator #1のcompleteが#2起動後に返る。
- evaluation中にRepositoryが変更される。
- Evaluatorがtask fileを直接作る。
- valid `needs_tasks` proposal。
- Non-goalへ反するproposal。

expected:

- mutation/binding mismatchは採用しない。
- valid proposalのみRunnerがbudget消費後に反映する。

### Progress


---

# Work 8: restart recovery / parent-owned lock / observabilityを整備する

Status: 未着手

Priority: 高

Dependencies: Work 3, Work 5, Work 6, Work 7

### Work

- [ ] per-worktree parent-owned lockを実装する。
- [ ] lockをAgent-writable marker fileだけに依存しない。
- [ ] OS/kernel-level primitive等でlive ownershipを保持する。
- [ ] lock handleをAgent subprocessへ継承しない。
- [ ] lockを最初のAgent spawn前に取得する。
- [ ] Loop invocation終了までparent processが保持する。
- [ ] stale lockをOS primitiveのsemanticsに沿って判定する。
- [ ] lockだけはrun前後digest fallbackを認めない。
- [ ] 二重Runnerを必ず拒否する。
- [ ] 起動時にworking tree状態を確認する。
- [ ] 所有不明dirty treeで勝手に編集しない。
- [ ] force reset / cleanしない。
- [ ] SIGINTを扱う。
- [ ] stop時にtaskを削除しない。
- [ ] Agent subprocessを安全終了する。
- [ ] durable journalからphase/budget/invocationを復元する。
- [ ] pass_pending_finalize / finalizing / cycle evaluationをresumeする。
- [ ] structured logを出す。
- [ ] secret / token / prompt全文をlogへ出さない。

### Structured log event例

```text
loop_started
lock_acquired
lock_rejected
readiness_passed
task_selected
global_task_budget_consumed
contract_snapshotted
worker_started
worker_finished
runtime_state_tamper_detected
verifier_invocation_created
verifier_started
verifier_finished
verdict_received
verdict_binding_failed
mutation_integrity_failed
verified_identity_persisted
pass_pending_finalize
evidence_checkpointed
evidence_checkpoint_revalidated
finalization_intent_persisted
task_delete_started
task_finalized
cycle_contract_snapshotted
cycle_evaluator_invocation_created
cycle_evaluator_started
cycle_evaluator_finished
cycle_result_binding_failed
cycle_generation_wave_consumed
cycle_proposals_applied
loop_completed
loop_stopped
loop_failed
lock_released
```

### Verification fixture

- Agent実行中にvisible lock markerを削除して2つ目Runner起動。
- active parent-owned lock状態で2つ目Runner起動。
- Worker中Ctrl+C。
- finalizing中crash。
- Cycle Evaluator中crash。

expected:

- markerの一時操作に関係なく2つ目Runnerは拒否される。
- lock ownershipはAgentに解放できない。

### Progress


---

# Work 9: Loop固有のHarness feedbackを既存運用へ接続する

Status: 未着手

Priority: 中

Dependencies: Work 4, Work 5, Work 7, Work 8

### Work

- [ ] Harness改善で再発を減らせるfailureだけfeedback候補にする。
- [ ] 単発code bug/test failureは原則記録しない。
- [ ] repeated `verification_missing` を標準検証改善候補にする。
- [ ] repeated `missing_capability` を能力改善候補にする。
- [ ] repeated contract ambiguityをtemplate改善候補にする。
- [ ] repeated runtime isolation不足をRunner改善候補にする。
- [ ] repeated lock primitive不足をRunner portability改善候補にする。
- [ ] repeated Cycle Contract ambiguityをidea/template改善候補にする。
- [ ] repeated evaluator proposal rejectをHarness改善候補としてtriageする。
- [ ] FEEDBACKをruntime logにしない。
- [ ] duplicateを増やさない。

### Progress


---

# Work 10: Core Loopを固定scenarioでend-to-end検証する

Status: 未着手

Priority: 高

Dependencies: Work 1, Work 2, Work 3, Work 4, Work 5, Work 6, Work 7, Work 8, Work 9

### Context

Core acceptanceをreal LLMの非決定性へ依存させない。

fake Worker / Verifier / Replanner / Cycle Evaluatorを使い、state machineを固定scenarioで検証する。

## 必須scenario 1: happy path

- Task A/Bを順に処理。
- Contract変更なし。
- Verifier binding正常。
- Evidence durable。
- finalization正常。
- Cycle Evaluatorはboundされたcompleteを返す。
- 結果: complete。

## 必須scenario 2: WorkerがDoneを弱める

- `Done: E2E成功` → `Done: 実装が存在`
- Contract mismatch。
- Verifier起動禁止。

## 必須scenario 3: Success criteria変更

- WorkerがSC参照削除。
- Contract mismatch。

## 必須scenario 4: Verdict TaskRef mismatch

- current Aに対してBのpass。
- binding mismatch。

## 必須scenario 5: stale Worker attempt Verdict

- current attempt 3にattempt 2のpass。
- reject。

## 必須scenario 6: contract hash mismatch

- 古いContract hashのpass。
- reject。

## 必須scenario 7: Verifier subprocessがtracked fileを書き換える

- `repository_state_conflict`。

## 必須scenario 8: allowlist済みbuild artifact

- allowlist内だけ生成。
- mutation violationにしない。

## 必須scenario 9: retry後成功

- attempt 1 fail、attempt 2 pass。
- task削除はpass/finalize後のみ。

## 必須scenario 10: Worker budget直前crash

- 3/3でcrash。
- resume後1/3へ戻らない。

## 必須scenario 11: replan budget直前crash

- 1/1でcrash。
- count維持。

## 必須scenario 12: Verifier pass後crash

- verified identities保存後crash。
- resumeはdurability gateから。

## 必須scenario 13: Evidence未commit pass

- auto checkpoint disabled。
- taskを残しhandoff。

## 必須scenario 14: Evidence checkpoint後crash

- checkpoint再確認後にresume。

## 必須scenario 15: task deletion order

- Verifier未実行ならtask存在。
- passでもdurability前ならtask存在。

## 必須scenario 16: task-local block

- A block、B independent。
- Bへ進む。

## 必須scenario 17: global safety stop

- secret変更等が必要。
- 他taskを開始せずstop。

## 必須scenario 18: queue emptyだがSC未達

- Cycle resultはneeds_tasks。
- completeにしない。

## 必須scenario 19: scope creep防止

- 全SC達成、Nice to haveのみ。
- complete。

## 必須scenario 20: crash後TaskRef conflict

- journal A、Repositoryでheading変更。
- 推測resumeしない。

## 必須scenario 21: stale Verifier invocation

- Verifier #1 timeout、#2起動後#1 pass。
- invocation mismatchでreject。

## 必須scenario 22: pass後materialized変更 + crash/resume

- State Aをpass後State Bへ変更。
- finalization禁止。

## 必須scenario 23: ignored secret/config mutation

- `.env` がgitignored。
- Verifierが変更。
- conflict。

## 必須scenario 24: SC寄与task selection

- 同PriorityでAはSC-01、Bは該当なし。
- Aを先に選ぶ。

## 必須scenario 25: checkpoint tree mismatch

- verified A、checkpoint B。
- finalize禁止。

## 必須scenario 26: checkpoint commitでGit bookkeepingだけ変化

- materialized content同一。
- identity維持。

## 必須scenario 27: ReplannerによるContract弱体化

- Done弱体化を提案。
- needs_human/open。

## 必須scenario 28: finalization intent保存後crash

- checkpoint維持。
- pre identity一致ならidempotent再適用。

## 必須scenario 29: task削除直後crash

- checkpoint維持。
- expected post一致後finalized。

## 必須scenario 30: Runner runtime更新はProject identityを変えない

- journal/log更新のみ。
- materialized mismatchにしない。

## 必須scenario 31: intentなしでtask外部削除

- auto finalized禁止。

## 必須scenario 32: Workerがruntime journal改竄を試みる

- write拒否またはtamper検出。
- global stop。

## 必須scenario 33: Verifierがruntime journal改竄を試みる

- pass禁止。
- global stop。

## 必須scenario 34: intent保存後crash → checkpoint消失

- task削除再適用禁止。

## 必須scenario 35: task削除後crash → checkpoint消失

- finalized禁止。

## 必須scenario 36: Cycle EvaluatorがSCを書き換えて自己complete

fixture:

- `SC-01: 実環境E2E成功`。
- Evaluatorが `SC-01: unit test成功` へ変更してcompleteを返そうとする。

expected:

- read-onlyならwrite拒否。
- fallbackならmutation検出。
- original cycle contract hashと一致しないcompleteを採用しない。
- `00_idea.md` 変更後基準でcompleteにしない。

## 必須scenario 37: stale Cycle Evaluator invocation

fixture:

- Evaluator #1 timeout。
- #2を新しいinvocation IDで起動。
- #2起動後に#1のschema-valid completeが返る。

expected:

- `cycle_evaluator_invocation_id` 不一致でreject。
- completeにしない。

## 必須scenario 38: Evaluator proposalはRunnerだけが適用する

fixture:

- EvaluatorがSC-02未達に対するvalid task proposalを返す。

expected:

- Evaluator自身はtask fileを編集しない。
- Runnerがscope/duplicate/SC trace/budgetをvalidationする。
- wave countを先にdurable消費する。
- その後Runnerがtaskを作る。

negative:

- proposalがNon-goalへ反する場合は自動適用しない。

## 必須scenario 39: Agentによるlock一時操作

fixture:

- Runner Aがparent-owned lockを保持。
- Workerが可視lock markerを一時削除する。
- その間にRunner Bを起動する。
- Workerがmarkerを元に戻す。

expected:

- Runner Bは常にlock取得失敗。
- live lock ownershipはmarker file状態に依存しない。
- run後digest一致を根拠に安全扱いしない。

## 必須scenario 40: processed task global budget直前crash

fixture:

- max processed tasks = 3。
- task 3をclaimする際に `processed_task_count = 3` をdurable保存。
- task 3実行中にcrash。

expected:

- same run resumeでtask 3は再加算せずresume可能。
- task 3完了後、新task 4は開始禁止。
- countを1へresetしない。

## 必須scenario 41: generation wave global budget直前crash

fixture:

- max generation waves = 3。
- wave 3を適用する直前にcountを3へdurable increment。
- increment後、proposal適用前または適用途中にcrash。

expected:

- same run resumeでwave countは3/3のまま。
- wave 4を開始しない。
- crashしたからwave 3消費を巻き戻さない。
- 明示的な新runだけcounter reset可能。

### Done

- 上記41scenarioをreal LLMなしで自動再現できる。
- 1つでも誤task削除、stale pass、unverified finalize、Contract自己承認、runtime tamper見逃し、Evidence loss後finalize、Evaluator自己承認、二重Runner、budget resetがあれば失敗する。

### Verification

- 標準検証Entry Pointで41scenarioを実行する。
- 全件passを要求する。

### Progress


---

# Work 11: AGENTS / task template / READMEをLoop運用と整合させる

Status: 未着手

Priority: 高

Dependencies: Work 10

### Work

- [ ] `AGENTS.md` はNavigation layerのまま維持する。
- [ ] manual Agent運用とLoop運用で同じSource of Truthを使う。
- [ ] WorkerはDone/SCを通常変更しないことを辿れるようにする。
- [ ] ReplannerもContract semantic changeを行わないことを辿れるようにする。
- [ ] Cycle Evaluatorがread-only judgeであることを適切なSource of Truthへ置く。
- [ ] Evaluatorがproposalを直接Project stateへ書かないことを明確にする。
- [ ] Done / Verification / Verifier / Evidence durability / finalization / task削除順を整合する。
- [ ] task templateへLoop runtime fieldを大量追加しない。
- [ ] task selection policyをmanual/Loopで一致させる。
- [ ] Loopはoptionalな実行方式であることをREADMEへ記載する。
- [ ] checkpoint-enabled/disabledの違いを説明する。
- [ ] Runner runtime control stateはRunnerのみが更新するtrust stateとする。
- [ ] per-worktree lockがparent-owned live primitiveであることを実装Source of Truthから辿れるようにする。
- [ ] global budgetがsame run resumeで維持されることを説明と実装で矛盾させない。
- [ ] auto push / PR / mergeしないことを明確にする。
- [ ] READMEをRunner内部仕様書にしない。

### Done

- manual/Loopが同じHarness contractを利用する。
- AGENTSが巨大化していない。
- Safety boundaryが実装と一致する。
- Evaluator自己承認やlock fallbackの誤解を生まない。

### Progress


---

# 全体の受入条件

以下をすべて満たす。

## Readiness / Project state

- [ ] Harness readiness不足でAgentを起動しない。
- [ ] `docs/03_task/` をProject state control planeとして使う。
- [ ] Loop専用task DBを作らない。
- [ ] 既存task selection `進行中 → Dependencies → Priority → SC寄与 → 記載順` を維持する。
- [ ] SC比較不能時に独自scoreを作らない。

## Task Contract / Worker / Replanner

- [ ] Worker開始前にTaskRef / Done / SC / Dependenciesをsnapshotする。
- [ ] contract hashを安定計算する。
- [ ] WorkerがContractを変更したらVerifierへ進まない。
- [ ] ReplannerがContract semantic changeを自己承認しない。
- [ ] Contract semantic changeはneeds_human/openへ送る。

## Runtime trust state

- [ ] Runner runtime namespaceをProject fingerprintから分離する。
- [ ] Runner control stateのwriterをRunner parent processへ限定する、またはlock以外ではtamperをfail-closeする。
- [ ] trust boundaryがCycle Evaluatorを含む全Agent subprocessへ適用される。
- [ ] runtime tamper時にglobal stopする。
- [ ] trust stateを保護できない環境でunattended Loopを開始しない。

## Lock

- [ ] per-worktree lockをparent-owned live coordination primitiveで実装する。
- [ ] Agentがlock ownershipを解除できない。
- [ ] lock handleをAgentへ継承しない。
- [ ] lockをrun前後digest fallbackで代替しない。
- [ ] Agentがmarkerを一時削除しても2つ目Runnerが起動できない。

## Verifier

- [ ] Verifier invocationごとに一意なIDを持つ。
- [ ] stale invocation outputを採用しない。
- [ ] passがTaskRef / run / attempt / invocation / contractへbindされる。
- [ ] binding不一致でfinalizeしない。
- [ ] mutation fingerprintを比較する。
- [ ] `.gitignore` をSafety境界にしない。
- [ ] ignored secret/config変更を検出する。

## Verified identity / Evidence / Finalization

- [ ] mutation fingerprintとmaterialized fingerprintを分離する。
- [ ] valid pass時にverified materialized / Git projection identitiesをdurable保存する。
- [ ] checkpoint commitだけでmaterialized identityが変わらない。
- [ ] Evidence durability確認前にtaskを削除しない。
- [ ] checkpoint treeとverified Git projectionを一致確認する。
- [ ] checkpointが現在もdurable/reachableか確認する。
- [ ] finalization intent保存後も削除直前にcheckpointを再確認する。
- [ ] task削除後、finalized前にも再確認する。
- [ ] checkpoint消失時に削除再適用/finalizedをしない。
- [ ] task削除をidempotentにresumeする。
- [ ] intentなしtask消失を自動成功扱いしない。
- [ ] Git履歴を通常Verdict入力に使わない。

## Per-task / Global budget

- [ ] Worker/replan/Verifier retryがbounded。
- [ ] `processed_task_count` がdurable。
- [ ] `cycle_generation_wave_count` がdurable。
- [ ] Cycle Evaluator retry budgetがdurable。
- [ ] same run resumeで全budgetをresetしない。
- [ ] 新しいrun IDを明示開始した場合だけglobal budgetをresetする。

## Cycle Evaluator

- [ ] MVP / Non-goals / SCをCycle Contractとしてsnapshot/hashする。
- [ ] Evaluator invocationごとに一意なIDを持つ。
- [ ] Evaluatorをread-only judgeとして扱う。
- [ ] Evaluator前後のRepository mutationを検出する。
- [ ] Evaluator resultをrun / invocation / Cycle Contract / materialized identityへbindする。
- [ ] stale resultをcomplete/task generationへ使わない。
- [ ] Evaluatorが`00_idea.md`を変更して自己completeできない。
- [ ] Evaluatorはtask/openを直接編集しない。
- [ ] Runnerがstructured proposalをvalidationして反映する。
- [ ] proposal適用前にgeneration waveをdurable消費する。
- [ ] Nice to haveを無限task化しない。

## Recovery / Safety / Test

- [ ] crash後にforce reset/cleanしない。
- [ ] pass_pending_finalize / finalizing / cycle evaluationを安全にresumeする。
- [ ] FEEDBACKをLoop logにしない。
- [ ] Core acceptanceをreal LLMだけに依存しない。
- [ ] 41個の必須scenarioが固定testで通る。
- [ ] manual Agent運用を壊さない。
- [ ] Scheduler / parallel fleet / auto push / auto mergeを先取りしない。

---

# 実装順序

1. Work 1でreadiness、runtime trust boundary、parent-owned lock、CLI境界を定める。
2. Work 2でtask parser / TaskRef / selection policyを固める。
3. Work 3でTask Contract snapshot/hash、Worker、Replanner境界を実装する。
4. Work 4でVerifier invocation、mutation integrity、Verdict binding、verified identityを実装する。
5. Work 5でdurable runtime journal、per-task/global budget、Recovery policyを実装する。
6. Work 6でEvidence durabilityとdurable finalizationを実装する。
7. Work 7でCycle Contract / Evaluator invocation / read-only evaluation / proposal validationを実装する。
8. Work 8でparent-owned lock / restart / observabilityを仕上げる。
9. Work 9でFEEDBACK接続を行う。
10. Work 10でfake Agentによる41固定scenarioを通す。
11. Work 11でAGENTS / task template / READMEを最終整合する。
12. 全体を削る方向でレビューし、不要な抽象化や重複を除く。

各WorkのDoneとVerificationを満たしてから次へ進む。

---

# 最終レビュー観点

## Contract

- Workerが自分のDone/SCを弱められないか。
- Replannerへ自己承認経路が移っていないか。
- Contract semantic changeをhuman/openへ送るか。

## Task selection

- Harnessの5段階priority ruleと一致するか。
- SC比較不能時に勝手なscoreを導入していないか。

## Runtime trust state

- Project fingerprint除外がAgent write許可になっていないか。
- Cycle Evaluatorを含む全Agent roleへtrust boundaryが適用されるか。
- tamper後に修復扱いで継続していないか。

## Lock

- lockがlive parent-owned primitiveか。
- Agentが一時的にlockを外せないか。
- marker fileやrun後digestを排他の根拠にしていないか。
- lock handleがAgentへinheritされていないか。

## Verifier

- fresh contextか。
- invocation identityがあるか。
- Verdict bindingが完全か。
- stale outputを拒否するか。

## Workspace / identity

- Verifier subprocess副作用を検出するか。
- gitignoreをSafety allowlistにしていないか。
- mutation fingerprintとmaterialized fingerprintを分けているか。
- pass後content changeを未検証でfinalizeしないか。

## Evidence / Finalization

- Evidence snapshotがGitに残る前にtaskを削除していないか。
- checkpointのcurrent reachabilityを再検証するか。
- finalization intentがあるか。
- 削除がidempotentか。
- task削除後にもcheckpointを再確認するか。

## Budget / Recovery

- per-task budgetがrestartでresetされないか。
- processed task global budgetがrestartでresetされないか。
- generation wave budgetがrestartでresetされないか。
- same runと明示的new runを区別しているか。

## Cycle Evaluator

- MVP / Non-goals / SCをimmutable Cycle Contractとして扱うか。
- invocation IDがあるか。
- outputがCycle ContractとRepository identityへbindされるか。
- EvaluatorがRepositoryを直接編集しないか。
- EvaluatorがSCを書き換えてcompleteできないか。
- proposal適用主体がRunnerか。

## Safety

- fail-openしていないか。
- runtime tamperで自動継続しないか。
- checkpoint消失で自動finalizeしないか。
- lockを安全に取れない環境でunattended実行しないか。
- global budget超過後にAgentを追加起動しないか。
- force reset/cleanしないか。

## Simplicity

- 直列Loop成立前に並列化していないか。
- 外部tracker/databaseを不要に追加していないか。
- Agent製品固有処理がcoreへ散っていないか。
- Markdownへruntime detailを詰め込んでいないか。

---

# Core Loop完成後の拡張候補

Core Loopの固定scenarioと実運用が安定した後にだけ検討する。

## worktree isolation

直列実行でも人間作業との分離に価値がある場合に導入できる。

## bounded parallelism

独立task判定、merge順、conflict policy、複数Verifier、checkpoint統合、per-worktree lock semanticsまで設計してから行う。

## Scheduler

on-demand runnerが十分安定してから定期実行を検討する。

## External tracker

Repository taskよりIssue trackerをcontrol planeにする明確な価値が出た場合だけ検討する。

## Planner拡張

既存MVP/SC内のtask生成が安定してから高度化する。

Plannerを高度化してもTask Contract / Cycle ContractのSafety boundaryを緩めない。

## Git automation

local Evidence checkpointとは別にcommit整理、push、PR、mergeを自動化する場合は独立Safety設計を行う。

---

# この作業の最終目的

目標はAgentを無限に動かすことではない。

目標は、Repository Harnessが持つ契約を壊さず、複数のfresh Agent runを安全に連結できることである。

Core Loopが信頼できるためには最低限以下が成立する必要がある。

```text
WorkerもReplannerもTask Contractを自動変更できない

Verifier passは現在task/run/attempt/invocation/contractへbindされる

Cycle Evaluatorもimmutable Cycle ContractとRepository identityへbindされる

Cycle EvaluatorはSCを書き換えて自己completeできない

AgentはRunner trust stateを直接変更できない

per-worktree lockはAgentから操作不能なparent-owned live primitiveである

Verifier/Evaluatorは判定subprocessの副作用でRepositoryを完成させない

gitignoreではなく明示allowlistでProject Safety境界を作る

Verifier副作用検出とfinalization identityは別fingerprintを使う

Evidenceが過去として残る前にtaskを削除しない

finalizing resumeとtask削除後の両方でEvidence checkpointを再検証する

task削除前にfinalization intentをdurable保存し、削除をidempotentにする

restartしてもper-task budgetもglobal autonomy budgetも失わない

同一run resumeではprocessed task count / generation wave countをresetしない

Evaluatorのtask/open proposalはRunnerだけがvalidationして反映する

Loopのtask選択は既存Harness policyと一致する
```

この条件を満たしたうえで、

```text
Readiness
↓
Parent-owned lock
↓
Task selection
↓
Task Contract snapshot
↓
fresh Worker
↓
Evidence
↓
fresh bound Verifier
↓
Verified identity
↓
Evidence durability
↓
Finalization intent
↓
Idempotent deletion
↓
Next task
↓
Cycle Contract snapshot
↓
fresh bound read-only Cycle Evaluator
↓
complete / Runner-validated proposal
↓
Global budget gate
↓
Next wave or Stop
```

を安定して繰り返せる状態を、今回のLoop Engineeringの完成形とする。
