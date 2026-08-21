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
- `Verification → 必要ならVerifier → 完了判定 → task削除` の順序
- FEEDBACKをHarness改善候補のtriage inboxとして扱う運用

Loop Engineeringは、このHarnessを置き換えない。

Harnessが定義した契約を外側のRunnerが繰り返し利用し、人間が毎回Agentを起動し、次に何をするか指示し、検証結果を確認し、再実行する部分を自動化する。

この作業では、まず1つのRepositoryで1つのtaskを順番に処理する直列Outer Loopを、停止可能、再開可能、検証可能な形で完成させる。

最終的なCore Loopは以下を基本とする。

```mermaid
flowchart TD
    A[Readiness確認] --> B[次taskを選択]
    B --> C[Contract snapshot]
    C --> D[Runtime journal更新]
    D --> E[fresh Worker]
    E --> F{Contract不変?}
    F -->|No| G[replan / needs_human]
    F -->|Yes| H[Verification Evidence確認]
    H --> I[Verifier invocation発行]
    I --> J[Verifier前Mutation fingerprint]
    J --> K[fresh Verifier]
    K --> L[Verifier後Mutation fingerprint]
    L --> M{Verifier副作用なし?}
    M -->|No| N[repository_state_conflict]
    M -->|Yes| O{Verdict binding OK?}
    O -->|No| P[Verifier failure]
    O -->|Yes| Q{Verdict}
    Q -->|retry| E
    Q -->|replan| G
    Q -->|block_task| R[taskをブロック]
    Q -->|stop_loop| S[安全に停止]
    Q -->|pass| T[Verified materialized identityを保存]
    T --> U[pass_pending_finalize]
    U --> V{Evidence durable?}
    V -->|No| W[checkpoint / human handoff]
    W --> V
    V -->|Yes| X{Materialized / checkpoint identity一致?}
    X -->|No| Y[repository_state_conflict]
    X -->|Yes| Z[Finalization intentをatomic保存]
    Z --> AA[task削除をidempotent実行]
    AA --> AB[finalizedをdurable保存]
    AB --> AC{次taskあり?}
    AC -->|Yes| B
    AC -->|No| AD[MVP / Success criteria確認]
    AD --> AE{達成?}
    AE -->|Yes| AF[Loop完了]
    AE -->|No| AG[task追加 / open / needs_human]
    AG --> B
```

このファイル自体に全体用の `Status`、`Priority`、`Dependencies`、`Success criteria` は持たせない。

Work 1以降をそれぞれtaskとして扱い、各Workの `Status`、`Work`、`Progress` を現在状態のSource of Truthとする。

---

# Harness側との依存関係

このLoopは `harness-engineering.md` というファイル自体へ実行時依存しない。

Harness側のtaskは完了後に削除されるため、特定taskファイルの存在をreadiness条件にしてはいけない。

代わりに、Loop起動前に実際のRepositoryが以下を満たすか確認する。

- Agentが読むべき入口とSource of Truthが明確である。
- taskの `Status`、`Work`、`Progress` が現在状態として使える。
- `Done` と `Verification` の責務が分かれている。
- task完了前に実施する標準検証を判断できる。
- 必要なAgent能力と不足時の扱いを判断できる。
- 自律実行してよい範囲と停止条件が分かる。
- Verification Evidenceをtask削除前に評価できる。
- task削除後のGit履歴を通常Verdictの入力にしない。

この条件を満たさない場合、Loop RunnerはWorkerを1回も起動しない。

不足をAgentに推測させて走らせず、Harness側のtask、open、FEEDBACKへ戻す。

---

# 今回作るLoopの定義

今回のLoopは常駐サービスではなく、ユーザが明示的に起動するon-demand runnerを基本とする。

起動後は、停止条件に当たるか、対象taskがなくなるまで複数Agent runを自動継続できる。

Core Loopの責務は以下とする。

1. RepositoryとHarnessのreadinessを確認する。
2. 既存Harnessのtask選択規則に従って実行可能taskを1件選ぶ。
3. taskのContractをsnapshotする。
4. durable runtime journalへ現在phase、budget、Contract identityを保存する。
5. taskを `進行中` にする。
6. fresh contextのWorkerを起動する。
7. Worker終了後、Contractが不正に変更されていないことを確認する。
8. Workerが残したVerification Evidenceを確認する。
9. Verifier invocationごとに一意な `verifier_invocation_id` を発行し、durable journalへ保存する。
10. Verifier開始前のmutation fingerprintを取得する。
11. fresh contextのVerifierを起動する。
12. Verifier終了後のmutation fingerprintを取得し、Verifierまたは検証subprocessによる未許可変更がないことを確認する。
13. Verifier outputのschema validationを行う。
14. Verifier outputを現在のTaskRef、run ID、Worker attempt、Verifier invocation、Contract hashへbindできることを確認する。
15. Verdictに応じてretry / replan / block / stop / passへ分岐する。
16. pass時には、Verifierが実際に確認したmaterialized project identityとGit projection identityをdurable journalへ保存する。
17. passでも直ちにtaskを削除せず `pass_pending_finalize` へ進む。
18. Verification EvidenceがGit上の過去として復元できるdurable snapshotに入ったことを確認する。
19. finalization直前にcurrent materialized project identityがVerifier pass時と一致することを確認する。
20. checkpointを使う場合は、checkpoint treeがVerifier pass時のGit projectionと一致することを確認する。
21. Evidence durabilityとidentityの両方を満たしたら、task削除前にfinalization intentをdurable journalへatomic保存する。
22. finalization intentに基づいてtask削除をidempotentに実行する。
23. 削除後のproject identityがexpected post-finalize identityと一致することを確認し、`finalized` をdurable保存する。
24. 次taskへ進む。
25. 実行可能taskがなくなったらMVPとSuccess criteriaを最終評価する。
26. 達成済みならcomplete、未達なら既存scope内のtask追加、open、needs_humanへ進む。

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

## 1. docs/03_taskをProject stateのcontrol planeとして使う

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

以下はRepository Harness側のPolicyである。

- 何を読むか
- 何を実装するか
- 何をもってDoneとするか
- どの検証が必要か
- どの操作を自律実行してよいか
- どこで停止するか
- taskをどの順番で選ぶか

Runnerは以下のCoordinationに寄せる。

- Agent processを起動する
- timeoutを管理する
- fresh contextを保証する
- retry budgetを管理する
- contract snapshotを保持する
- Verifier invocationを識別する
- VerifierのVerdictをbindして受け取る
- Verifier mutationを検知する
- verified materialized identityを保持する
- Evidence durabilityを確認する
- finalization intentをdurableに管理する
- task削除順を守る
- restart recoveryを行う
- Loopを停止または継続する

Runnerへプロジェクト固有ルールを大量に埋め込まない。

## 3. 会話をMemoryにしない

WorkerとVerifierはrunごとにfresh contextで起動する。

前runのconversationを次runのMemoryとして使わない。

引き継ぐべきProject stateはRepositoryへ残す。

retry時にVerifier feedbackを渡す場合も必要な要点だけを渡し、Worker transcript全体を渡さない。

## 4. Workerに自己承認させない

Workerは実装、検証、task更新を行う。

Workerは現在taskを削除してはいけない。

Worker自身の「完了した」という主張はVerdictではない。

## 5. Contract immutability

Workerは自分の完了基準を変更してはならない。

Worker開始前にRunnerが少なくとも以下をContract snapshotとして保存する。

```text
TaskRef
Done
Success criteria
Dependencies
```

Contract hashは、上記をcanonicalな表現へ正規化して計算する。

最低限、以下のJSON相当をhash入力にできるようにする。

```json
{
  "task_ref": "docs/03_task/auth.md#トークン更新を実装する",
  "done": ["..."],
  "success_criteria": ["SC-01"],
  "dependencies": ["なし"]
}
```

Workerが通常更新してよいtask情報は原則として以下とする。

- `Status`
- `Work`
- `Verification`
- `Progress`
- task固有の補足で、完了条件を変更しないもの

以下をWorkerが通常run中に変更した場合は、その変更後の基準でVerifierを実行してはいけない。

- `Done`
- `Success criteria`
- `Dependencies`
- TaskRefとなるheading

変更が必要なら `replan_required` として扱い、現在attemptを終了する。

### Contract semantic changeは自動Replannerに許可しない

`replan` は実装方法を見直すためのphaseであり、Agentが受入条件を変更するための抜け道ではない。

自動Replannerが変更してよいものは原則として以下に限定する。

- `Work` の分解、順序、実装アプローチ
- `Progress` の現在状態
- task固有のNote
- Contractを変更しない範囲の検証手順の具体化

自動Replannerは以下をsemanticに変更してはいけない。

- `Done`
- `Success criteria`
- `Dependencies`
- TaskRef / heading

例えば以下は禁止する。

```text
Done: E2Eが成功する
↓
Done: unit testが成功する
```

```text
Success criteria: SC-01
↓
Success criteria: 該当なし
```

Contract semantic changeが必要と判断した場合は、原則 `needs_human` または `open` へ送る。

自動的に新しいcontract hashを発行してWorkerを再開してはいけない。

### 自動で許可できるContract表現変更

semantic changeではない機械的な正規化だけは、明示policyがある場合に限り許可してよい。

例:

- 改行コードの正規化
- 同一SC ID表記のcanonical化
- 空白や順序がsemanticに影響しないことを機械的に保証できる正規化

自然言語の意味が変わる可能性がある変更を「正規化」とみなしてはいけない。

Contract表現変更を自動許可する場合も、変更前後が同一semantic contractであることを機械的に判定できる必要がある。

### Dependenciesの解消と変更を混同しない

`Dependencies` に書かれた条件が満たされたか評価することと、`Dependencies` 本文を書き換えることは別である。

依存条件が解消した場合も、通常はContract本文を変更せずSelectorが「解消済み」と評価する。

### Harness policy変更

通常の実装taskでWorkerが `AGENTS.md`、`00_idea.md`、`01_implementation.md` など完了判定に影響するHarness policyを変更した場合も、原則replanまたはneeds_human対象とする。

現在task自体がHarnessやpolicy変更を目的としている場合は例外になり得るが、その場合でも現在task自身の `Done / SC / Dependencies / TaskRef` をAgentが自由に変更してはならない。

## 6. VerifierはWorkerから独立させる

Verifierはfresh contextで起動する。

同じmodelを使ってもよいが、同じconversationを継続しない。

可能ならsource code edit権限を与えない。

VerifierはWorker transcriptではなく、Repository、Contract snapshot、taskの `Verification`、実際の検証結果を見る。

## 7. Verifier invocation identityを持つ

同じWorker attemptに対してVerifier processをretryする可能性があるため、Worker attemptだけではVerifier outputを一意に識別できない。

Verifierを起動するたびに一意な `verifier_invocation_id` を発行する。

例:

```text
run_id: run-20260821-001
worker_attempt: 2
verifier_attempt: 1
verifier_invocation_id: verifier-7f2...
```

Verifier retry時は同じWorker attemptでも必ず新しい `verifier_invocation_id` を使う。

新しいVerifier invocationを開始する前に、そのidentityをdurable journalへ保存する。

古いVerifier processがtimeout後に遅延outputを返しても、現在のinvocationと一致しなければ採用してはいけない。

`verifier_attempt` を補助的に持ってよいが、bindingの主identityは一意な `verifier_invocation_id` とする。

## 8. Verdict binding

Verifier outputはschemaが正しいだけでは不十分である。

VerifierのVerdictを、現在処理中の実行へ厳密にbindする。

Verdictには最低限以下を含める。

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

Runnerはschema validation後に、必ず以下を動的に確認する。

```text
verdict.task == current TaskRef
verdict.run_id == current run_id
verdict.attempt == current worker_attempt
verdict.verifier_invocation_id == current verifier_invocation_id
verdict.contract_hash == current contract_hash
```

1つでも一致しない場合はVerifier failureである。

passとして扱わず、finalizationへ進まない。

以下をすべてstale outputとして拒否する。

- 古いWorker attemptの遅延output
- retry前の古いVerifier invocationからの遅延output
- 別taskへのVerdict
- Contract変更前のVerdict
- 前runのVerdict

## 9. Runner runtime namespaceをProject stateから分離する

Runtime journal、lock、structured log、subprocess metadataなどはProject stateではない。

これらをproject workspace fingerprintの対象に含めると、Runner自身のbookkeepingによってworkspace identityが変わる。

そのためRunnerは、自身が所有するruntime namespaceをproject fingerprintの定義外に置く。

### runtime namespaceの原則

優先順位は以下とする。

1. worktree外のOS/user runtime state directory
2. Git metadata側のworktree-safeな専用領域
3. やむを得ずworktree内に置く場合は、Runnerが厳密に所有する専用namespace

Git metadataを利用する場合は `.git` がdirectoryとは限らないため、固定path文字列ではなくGitが返すpathを使う。

runtime namespaceはGit trackedにしない。

### project ephemeral allowlistとは別概念にする

Runner runtime namespaceを、project側のephemeral artifact allowlistへ混ぜない。

- project ephemeral allowlist: build outputなど、プロジェクトが生成する安全な一時artifact
- runner runtime namespace: journal / lock / logなど、Loop Runner自身のbookkeeping

両者の責務を分離する。

Runner runtime除外を理由に、任意のproject fileをfingerprint対象外へ逃がしてはいけない。

## 10. Workspace integrityではMutation fingerprintを使う

Verifierは観測と判定を行う役割であり、完成物を作る主体ではない。

Verifier自身のeditだけでなく、Verifierが起動したsubprocessの副作用も同じ扱いにする。

Verifier開始前後の副作用検出専用に `verifier_mutation_fingerprint` を使う。

### verifier_mutation_fingerprint

Verifier前後でGit/working-tree状態が変化したことを高感度に検出するためのidentityである。

最低限、以下を考慮する。

- HEAD identity
- index / staged state
- tracked working-tree content/state
- Gitへ残すべきuntracked project file
- Safety上監視するignored state
- project ephemeral allowlistを除いたproject state

Runner runtime namespaceは対象外とする。

Verifier前後では通常checkpointを作らないため、HEAD/index状態を含めてよい。

```text
mutation_fingerprint_before
==
mutation_fingerprint_after
```

を基本invariantとする。

### gitignoreをSafety境界にしない

`.gitignore` はGit管理対象を決める仕組みであり、LoopのSafety boundaryではない。

以下の実装は禁止する。

```text
gitignored
→ fingerprint対象外
→ 変更されても無視
```

特に以下はgitignoreされていることだけを理由に除外しない。

- `.env` 系
- credential / token / keyを含み得るlocal config
- local database
- 開発環境固有設定
- secretを含み得る生成設定
- 実行挙動へ影響するignored config

fingerprintから除外できるproject fileは、HarnessまたはLoop configで明示的にephemeralと許可されたartifactだけとする。

例:

```text
project ephemeral allowlist:
- dist/
- target/
- .cache/
- project policyで明示されたbuild output
```

allowlistは可能な限り狭くし、secret/config pathを安易に含めない。

Verification commandがtracked source、snapshot、generated source、protected ignored stateなどを変更した場合、その変更を暗黙に採用してpassしてはいけない。

必要な更新ならWorker phaseへ戻し、Workerが実装として行ったうえで再度Verifierを起動する。

Workspace integrity違反は `repository_state_conflict` として扱い、pass禁止とする。

## 11. FinalizationにはMaterialized fingerprintを使う

Verifier pass後のfinalization identityには、Gitの「dirty / staged / HEAD」といった配置状態ではなく、実際に存在するproject内容のidentityを使う。

これを `verified_materialized_fingerprint` とする。

### verified_materialized_fingerprint

Verifierがpassした時点の保護対象project内容を表す。

最低限、各pathについて以下をcanonicalに表現してhashする。

- path
- file type
- executable等の意味を持つmode
- content digest

さらに以下を含める。

- Gitへ残すべきuntracked project file
- Safety上監視するignored state
- 明示project ephemeral allowlistを除いたproject state

以下は含めない。

- HEAD commit IDそのもの
- staged / unstagedという配置状態だけの差
- index bookkeeping
- Runner runtime namespace

つまり同じfile contentが、

```text
working tree上の変更
↓
checkpoint commit
↓
working tree clean
```

と変化しても、projectのmaterialized contentが同じなら同じfingerprintになるようにする。

これによりcheckpoint commitそのものがfinalization identityを壊さない。

### verified_git_projection_fingerprint

Verifierがpassしたproject stateのうち、Evidence durability checkpointへ入るべきGit project stateのidentityである。

checkpoint treeとの一致確認に使う。

Gitへcommitすべきでないprotected ignored stateは無理にprojectionへ含めない。

### pass時のdurable identity

valid passを受理する時点で以下をdurable journalへ保存する。

```json
{
  "verified_materialized_fingerprint": "sha256:...",
  "verified_git_projection_fingerprint": "sha256:..."
}
```

可能なら以下を1つのdurable transitionとして扱う。

```text
Verdict binding OK
Mutation integrity OK
↓
verified identities保存
↓
phase = pass_pending_finalize
```

restart時に `pass_pending_finalize` なのにverified identityがない状態はfail-openせず、再Verificationまたは安全停止へ送る。

## 12. Autonomyはboundedにする

Loopは無条件の `while true` にしない。

最低限、以下を制限する。

- 1taskあたりのWorker attempt数
- replan回数
- Verifier process retry数
- 1Agent runのtimeout
- 1回のLoop起動で処理する最大task数
- Cycle evaluatorによるtask生成wave数

## 13. Retry budgetはrestartをまたいで保持する

attempt、replan count、Verifier retry countをprocess memoryだけに置いてはいけない。

Runner crashやterminal再起動でbudgetが0へ戻る実装は禁止する。

Project stateとは別のdurable runtime journalへ、最低限以下を保存する。

```json
{
  "schema_version": 1,
  "run_id": "run-...",
  "task_ref": "docs/03_task/auth.md#トークン更新を実装する",
  "phase": "verifier_running",
  "worker_attempt": 3,
  "replan_count": 1,
  "verifier_retry_count": 1,
  "verifier_invocation_id": "verifier-7f2...",
  "contract_hash": "sha256:...",
  "verified_materialized_fingerprint": null,
  "verified_git_projection_fingerprint": null,
  "finalization": null,
  "last_event": "verifier_started"
}
```

journalはProject stateを複製しない。

以下はRepository側がSource of Truthであり、journalへコピーして別管理しない。

- Work本文
- Done本文
- Verification本文
- Progress本文
- 実装方針本文

journalは「Loopがどこまで運転したか」、budget、identity、finalization transactionだけを保持する。

更新は可能な限りatomicに行う。

restart時はjournalとRepositoryの両方を照合し、retry budgetを無条件にリセットしない。

## 14. Evidenceは削除前に評価し、削除前にdurableにする

Verifierはtaskが存在している間にVerdictを出す。

さらに、pass後すぐtaskを削除してはいけない。

以下の3条件はそのままでは同時に成立しない。

```text
完了taskは削除する
過去はGit履歴を見る
Core Loopは通常auto commitしない
```

Evidence更新後からtask削除まで一度もGit snapshotが作られなければ、最終EvidenceはGit履歴へ残らないためである。

そのためpass後に `pass_pending_finalize` phaseを設ける。

基本順序は以下とする。

```text
Worker
↓
Verification Evidence更新
↓
Verifier invocation発行
↓
Verifier
↓
Verdict binding / Mutation integrity
↓
pass
↓
Verified materialized / Git projection identityをdurable保存
↓
pass_pending_finalize
↓
Evidence durability gate
↓
Materialized / checkpoint identity再確認
↓
Finalization intentをdurable保存
↓
Idempotent task削除
↓
finalizedをdurable保存
```

### checkpointを自動作成できる場合

プロジェクトのGit policyで明示的に許可されている場合に限り、Runnerはlocal checkpointを作成してよい。

目的はpushやPRではなく、Evidenceが存在したsnapshotをdurableにすることである。

自動push、PR、mergeは行わない。

checkpoint方式は通常commitでも、明確な専用local refでもよいが、GCで簡単に失われる到達不能objectだけにはしない。

checkpoint作成後は、少なくとも以下を確認する。

```text
checkpointのGit project state
==
verified_git_projection_fingerprint
```

checkpoint commitによってHEAD/index/dirty stateが変わっても、materialized contentが同じなら問題にしない。

### checkpointを自動作成しない場合

defaultでauto checkpointを許可しない構成でもよい。

その場合、Verifier pass後にtaskを削除せず `pass_pending_finalize` で停止またはhandoffする。

人間または既存Git workflowがEvidenceを含む状態をcommitした後、Runner再開時にそのsnapshotがGit履歴から参照可能であることを確認してfinalizeする。

人間のcommitによってHEAD/index状態が変わっただけでは再Verificationを要求しない。

ただしmaterialized project contentが変わっていた場合は再Verificationまたはconflictとする。

### finalization直前のidentity gate

checkpoint-enabled / disabledのどちらでも、finalization直前に以下を確認する。

```text
current materialized project fingerprint
==
verified_materialized_fingerprint
```

さらにcheckpointを使う場合は、checkpoint側もverified Git projectionと一致することを確認する。

Verifier pass後にsource code、task Evidence、protected ignored config等のmaterialized contentが変更されていた場合、自動finalizeしない。

Git履歴は通常Verdictの入力にはしない。

Gitはpass後のEvidence durabilityと完了後の監査に使う。

## 15. Finalizationをdurable transactionとして扱う

`task sectionを削除する` はcrash可能な状態遷移である。

削除操作の前に、これから何を削除し、削除後にどの状態になるべきかをdurable journalへ保存する。

### Finalization intent

最低限、以下をatomicに保存する。

```json
{
  "phase": "finalizing",
  "finalization": {
    "task_ref": "docs/03_task/auth.md#トークン更新を実装する",
    "contract_hash": "sha256:...",
    "evidence_checkpoint_identity": "...",
    "pre_finalize_materialized_fingerprint": "sha256:...",
    "expected_post_finalize_materialized_fingerprint": "sha256:...",
    "target_file": "docs/03_task/auth.md",
    "target_section_identity": "sha256:..."
  }
}
```

`expected_post_finalize_materialized_fingerprint` は、対象task sectionだけを削除した場合に期待されるproject contentを、実際に削除する前に計算する。

### 削除をidempotentにする

restart時の判定は最低限以下とする。

```text
TaskRefが存在する
AND current == pre_finalize
→ 同じfinalization intentを再適用できる

TaskRefが存在しない
AND current == expected_post_finalize
→ 削除自体は完了済みと判断しfinalizedへ進める

それ以外
→ repository_state_conflict / needs_human
```

これにより、

```text
finalization intent保存
↓
task section削除
↓
CRASH
```

でも、再起動後に「Runnerが意図して削除した直後」かを判定できる。

### 外部削除と区別する

finalization intentが存在しない状態でTaskRefが消えていた場合、自動的に「前回Runnerが削除した」と推測してはいけない。

finalization intentは、task消失を正当な削除として扱うための必要条件である。

### finalize後

expected post-finalize identityとの一致を確認した後に、journalを `finalized` または次task selectionへatomicに進める。

## 16. 直列で正しく動いてから並列化する

worktree並列化はCore Loop成立後に検討する。

## 17. Loop自身の失敗もHarness feedbackへ戻す

繰り返し起きるreadiness failure、Evidence不足、Tool不足、task形式の曖昧さなどは既存FEEDBACK triageへ接続する。

Loop専用の別課題箱は作らない。

---

# Work 1: Loop readinessと実行境界を定義する

Status: 未着手

Priority: 高

Dependencies: Harness readinessを満たしていること

### Context

Outer Loopを安全に使うには、起動前にRepositoryが自動実行可能な状態か確認できる必要がある。

### Work

- [ ] readiness gateを実装する。
- [ ] Git Repository、task directory、Harness contract、Agent availabilityを確認する。
- [ ] Done / Verification / 標準検証 / Safety boundaryを確認する。
- [ ] Contract snapshotを作成できるtask形式であることを確認する。
- [ ] durable runtime journalを書き込めることを確認する。
- [ ] Runner runtime namespaceをProject stateから分離できることを確認する。
- [ ] Evidence durability policyを判断できることを確認する。
- [ ] project fingerprintのprotected対象とephemeral allowlistを解決できることを確認する。
- [ ] 必須条件不足時はWorkerを起動しない。
- [ ] `--dry-run` 相当でreadinessと次task候補だけを確認できるようにする。
- [ ] Windows、macOS、Linuxを意識し、bash専用実装を標準にしない。
- [ ] core runnerとAgent adapterを分離する。
- [ ] CLI entry pointを1つにする。
- [ ] default budgetは小さく安全側にする。

### Readiness gate最低要件

```text
Repository:
- Git Repositoryとして認識できる
- task directoryへアクセスできる
- working treeの所有関係を判断できる
- 同じworktreeで別Loopが実行中ではない

Harness:
- AGENTS.mdへ到達できる
- implementation policyへ到達できる
- 標準検証またはtask固有検証を判断できる
- Safety boundaryがある

Task:
- task形式を解釈できる
- Doneがある
- Verificationを扱える
- Success criteria / Dependenciesを取得できる
- Contract snapshot/hashを作れる

Runtime:
- durable journalを安全に保存できる
- restart時にjournalを再取得できる
- runtime namespaceがProject stateと分離されている
- Evidence durability modeを判断できる
- workspace fingerprint policyを解決できる

Agent:
- Workerをfresh contextで起動できる
- Verifierをfresh contextで起動できる
```

### Done

- Harness未整備のRepositoryではAgentを起動しない。
- Runtime durabilityが不足している状態でbounded Loopを開始しない。
- Runner自身のjournal/log更新がProject identityを変えない設計になっている。
- workspace protection policyが曖昧な場合にfail-openしない。
- dry-runで実行前判断を確認できる。
- 特定Agent製品へcoreが密結合していない。

### Verification

fixture:

- readinessをすべて満たすRepository。
- DoneがないRepository。
- Worker commandがない環境。
- runtime journalを書けない環境。
- runtime namespaceがproject fileと衝突する設定。
- Evidence durability policyを解決できない状態。
- workspace ephemeral allowlistが不正な状態。
- active Loop lockが存在する状態。

expected:

- 1件目だけWorker起動可能。
- 2〜8件目はAgent起動回数0。
- 不足理由を人間が読める。

pass:

- readiness不足でfail-openしない。

fail:

- readiness不足をAgentに推測させて実行を始める。

### Progress


---

# Work 2: task discoveryとTaskRefを機械的に扱う

Status: 未着手

Priority: 高

Dependencies: Work 1

### Context

taskは1file1taskではなく、1file内に複数存在できる。

Loop専用queueを作らず、既存 `docs/03_task/00_template.md` のtask選択規則をそのままPolicyとして使う。

既存の選択順は以下である。

```text
1. 進行中taskを継続
2. Dependenciesが解消済み
3. Priorityが高いtask
4. Success criteriaへの寄与が大きいtask
5. 記載順
```

Runnerが独自の簡略化した順序へ置き換えてはいけない。

### Work

- [ ] `docs/03_task/00_template.md` を除外してtask候補を探索する。
- [ ] heading直下のtask metadataからsectionを識別する。
- [ ] H2固定にしない。
- [ ] TaskRefは最低限 `relative path + exact heading` とする。
- [ ] 同一file内の同名headingはambiguousとして停止する。
- [ ] `進行中` を未着手より優先する。
- [ ] Dependencies未解消taskを選ばない。
- [ ] Priorityを比較する。
- [ ] 同PriorityではSuccess criteriaへの寄与を比較する。
- [ ] 寄与を安全に比較できない場合、独自の複雑なscoreやLLM推測を作らない。
- [ ] 最後は安定した記載順へfallbackする。
- [ ] block taskを通常Worker対象にしない。
- [ ] Success criteriaを取得する。
- [ ] Done / Dependencies / Success criteriaをContract snapshotへ渡せるようにする。
- [ ] task section境界を安全に取得する。
- [ ] dry-runで「なぜこのtaskを選んだか」を説明できる。

### Success criteria寄与の機械化

現在のtask形式だけで安全に比較できる範囲を使う。

最低限、以下は機械的に扱える。

```text
明示的にSC-xxへtraceされているtask
>
Success criteria: 該当なし / 未指定のtask
```

一方で、例えば次の比較をRunnerが勝手に行ってはいけない。

```text
SC-01へ寄与するtask
vs
SC-02へ寄与するtask
```

`00_idea.md` や別のHarness policyにSC間の明示priorityがない限り、どちらが「より重要」かを独自scoreで決めない。

複数taskがいずれもSCへ直接traceされ、寄与の大小を客観的に比較できない場合は、既存ruleの最終段である記載順へfallbackする。

### TaskRef

```text
docs/03_task/auth.md#トークン更新を実装する
```

専用IDを追加しなくても安全ならtemplateへ必須IDを増やさない。

### Done

- 複数task fileから1taskずつ安全に選べる。
- TaskRefから同じsectionを再取得できる。
- Contract snapshot対象を一意に取れる。
- ambiguous taskを推測で処理しない。
- 既存Harnessの5段階task selection policyと矛盾しない。

### Verification

fixture:

- Priorityが異なる3task。
- 進行中taskと未着手高Priority task。
- Dependencies未解消task。
- 同PriorityでTask Aは `SC-01`、Task Bは `該当なし`。
- 同PriorityでTask Aは `SC-01`、Task Bは `SC-02`、SC間priorityは未定義。
- H1/H2 task。
- 同一file内の同名heading。

expected:

- 進行中 / Dependencies / Priorityを既存ruleどおり扱う。
- SC直接traceのTask Aを `該当なし` のTask Bより先に選ぶ。
- SC-01とSC-02の価値を勝手にscoreせず、比較不能なら記載順へfallbackする。
- 同名headingは停止する。

pass:

- 選択と停止理由が再現できる。
- Harness policyの第4優先規則が落ちていない。

fail:

- 1file1taskを前提にする。
- Priorityの次に無条件で記載順へ進む。
- SC間価値をLLMの主観で順位付けする。

### Progress


---

# Work 3: Contract snapshotとfresh Worker Runnerを実装する

Status: 未着手

Priority: 高

Dependencies: Work 1, Work 2

### Context

Workerを起動する前に、Workerが満たすべき契約を固定する。

Workerは契約を満たす主体であって、自分で契約を弱める主体ではない。

### Work

- [ ] Agent processをfresh contextで起動するRunner interfaceを作る。
- [ ] Agent製品固有commandはadapterへ隔離する。
- [ ] Worker起動前にTaskRef / Done / Success criteria / Dependenciesをsnapshotする。
- [ ] canonical serializationを決め、contract hashを算出する。
- [ ] snapshot/hashをruntime journalへ記録する。
- [ ] Worker promptへ対象TaskRefと「Done/SCを変更しない」契約を明示する。
- [ ] Workerが通常変更可能なtask項目を `Status / Work / Verification / Progress` 中心に制限する。
- [ ] Worker終了後、taskを再取得してContract snapshotと比較する。
- [ ] Contract変更を検出したらVerifierを起動しない。
- [ ] Done / SC / Dependencies / heading変更は `replan_required` とする。
- [ ] 自動Replannerへ進む場合もContract semantic changeを許可しない。
- [ ] Contract semantic changeが必要なら `needs_human / open` へ送る。
- [ ] Harness policy変更も、現在taskがpolicy変更taskでない限りreplanまたはneeds_human対象とする。
- [ ] Workerはtask削除を行わない。
- [ ] timeoutを扱う。
- [ ] subprocess exit codeと終了理由を取得する。
- [ ] test用fake Worker adapterを作れる構造にする。

### Worker promptの最低契約

```text
- AGENTS.mdからRepository Harnessを読む
- 対象TaskRefを処理する
- Done / Success criteria / Dependencies / task headingを通常runで変更しない
- 変更が必要なら実装を続けずreplanが必要なことを返す
- Status / Work / Verification / Progressを現在状態へ更新する
- 必須検証を実行する
- taskを削除しない
- 不可逆操作やSafety boundaryでは停止する
```

### Replanner promptの最低契約

```text
- 実装アプローチ、Work、Progressを見直してよい
- Done / Success criteria / Dependencies / TaskRefのsemantic changeを行わない
- Contract変更が必要ならneeds_humanまたはopenを要求する
- 自分でContractを弱めてWorkerを再開しない
```

### Done

- Worker開始前のContractを固定できる。
- Worker終了後にgoalpost移動を検出できる。
- Contract semantic changeを自動Replannerが自己承認できない。
- fresh Workerを繰り返し起動できる。

### Verification

fixture:

- WorkerがコードとVerificationだけを更新する正常case。
- WorkerがDoneを弱めるcase。
- WorkerがSuccess criteriaを削除するcase。
- WorkerがDependenciesを `なし` に変えるcase。
- Workerがtask headingを変更するcase。
- ReplannerがWorkだけを分割するcase。
- ReplannerがDoneを `E2E成功` から `unit test成功` へ弱めようとするcase。

expected:

- 正常caseはVerifierへ進める。
- Done/SC/Dependencies/heading変更はContract mismatchになる。
- Workだけのreplanは許可できる。
- Contract semantic changeはneeds_human/openで停止し、新しいhashを自動発行しない。

pass:

- WorkerまたはReplannerが自分の判定基準を書き換えてpassへ近づけない。

fail:

- ReplannerならDoneを自動変更してよい扱いにする。

### Progress


---

# Work 4: 独立Verifier、Mutation integrity、Verdict binding、Verified identityを実装する

Status: 未着手

Priority: 高

Dependencies: Work 3

### Context

fresh Verifierだけでは十分ではない。

Verifierがどのtask/run/Worker attempt/Verifier invocation/contractを判定したかをRunnerが検証し、Verifier自身または検証subprocessがRepositoryを書き換えていないことも確認する。

さらにpass時には「Verifierが実際に見たmaterialized project content」をdurable identityとして残し、checkpoint commitなどGit bookkeepingが変わっても同じ内容をfinalizeできるようにする。

### Work

- [ ] VerifierをWorkerと別process / fresh contextで起動する。
- [ ] Worker transcriptをVerifierへ渡さない。
- [ ] Verifier invocationごとに一意な `verifier_invocation_id` を発行する。
- [ ] invocation IDをVerifier起動前にdurable journalへ保存する。
- [ ] VerifierへTaskRef、Contract snapshot/hash、run ID、Worker attempt、verifier invocation IDを渡す。
- [ ] VerifierへRepository、Done、Verification、必要な標準検証を確認させる。
- [ ] Verifier開始前後で `verifier_mutation_fingerprint` を取得する。
- [ ] Runner runtime namespaceをmutation fingerprintから除外する。
- [ ] `.gitignore` をSafety除外条件として使わない。
- [ ] 明示的なproject ephemeral artifact allowlistだけをproject fingerprint除外対象にする。
- [ ] tracked/staged/untracked/protected ignored stateの予期しない差分を検出する。
- [ ] `.env`、credential、local config、local DBなどをgitignoreだけで除外しない。
- [ ] Verification commandによるsource/snapshot/codegen/protected config変更もVerifier変更として扱う。
- [ ] 許可されていない差分増加時は `repository_state_conflict` とする。
- [ ] Verifier outputをJSON等の機械可読schemaへ固定する。
- [ ] schema validation後にTaskRef / run ID / Worker attempt / verifier invocation ID / contract hashを動的照合する。
- [ ] binding不一致をVerifier failureとして扱う。
- [ ] stale Verifier outputを再利用しない。
- [ ] Verifier process failureとtask不合格を区別する。
- [ ] pass以外でfinalizationへ進まない。
- [ ] valid passを受理する時点で `verified_materialized_fingerprint` を計算する。
- [ ] 同時に `verified_git_projection_fingerprint` を計算する。
- [ ] verified identitiesをdurable journalへ保存してから `pass_pending_finalize` へ進む。

### Verdict schema

最低限以下を持つ。

```json
{
  "schema_version": 1,
  "task": "docs/03_task/auth.md#トークン更新を実装する",
  "run_id": "run-20260821-001",
  "attempt": 2,
  "verifier_invocation_id": "verifier-7f2...",
  "contract_hash": "sha256:...",
  "verdict": "pass",
  "reason_code": "done_satisfied",
  "summary": "Doneと必須Verificationを満たしている",
  "evidence": ["標準test成功", "対象E2E成功"],
  "next_action": "finalize"
}
```

`verdict` は以下を扱う。

- `pass`
- `retry`
- `replan`
- `block_task`
- `stop_loop`

reason codeは最低限以下を検討する。

- `done_satisfied`
- `done_unmet`
- `verification_failed`
- `verification_missing`
- `approach_mismatch`
- `dependency_unresolved`
- `missing_capability`
- `ambiguous_spec`
- `unsafe_operation`
- `harness_failure`
- `repository_state_conflict`
- `contract_mismatch`
- `verdict_binding_mismatch`
- `verified_materialized_mismatch`
- `finalization_conflict`

### Binding invariant

```text
verdict.task == current TaskRef
verdict.run_id == current run_id
verdict.attempt == current worker_attempt
verdict.verifier_invocation_id == current verifier_invocation_id
verdict.contract_hash == current contract_hash
```

不一致ではfinalize禁止。

### Mutation integrity invariant

```text
mutation_fingerprint_before_verifier
==
mutation_fingerprint_after_verifier
```

ただしRunner runtime namespaceと明示project ephemeral allowlistは定義上対象外。

`.gitignore` だけでは除外しない。

tracked source、protected ignored state等が変化した場合はpass禁止。

### Verified identity invariant

valid pass受理時に以下をdurable保存する。

```text
verified_materialized_fingerprint
verified_git_projection_fingerprint
```

finalizationではこちらを使い、mutation fingerprintを再利用しない。

### Done

- Workerと独立したVerifierがVerdictを出す。
- Verifier passが現在TaskRef/run/Worker attempt/Verifier invocation/contractへbindされる。
- retry前Verifierのstale outputをpassに使えない。
- Verifierや検証commandがRepositoryを書き換えた状態でpassできない。
- ignored secret/config変更をgitignoreだけで見逃さない。
- checkpoint commitによるGit bookkeeping変化とproject content変化を区別できる。
- passしたmaterialized identityをfinalizationまで保持できる。

### Verification

fixture:

- 正常pass。
- `task` が別TaskRefのpass JSON。
- run IDが前runのpass JSON。
- Worker attemptが古いpass JSON。
- contract hashが変更前のpass JSON。
- Verifier #1 timeout後、#2起動中に#1のpassが遅れて返るcase。
- schema不正output。
- Verifierがformatterでtracked sourceを書き換えるcase。
- snapshot testがtracked snapshotを更新するcase。
- 明示allowlist済みbuild artifactだけを変更するcase。
- gitignoredな `.env` をVerifier subprocessが変更するcase。
- Verifier中にRunner journal/logだけが更新されるcase。

expected:

- 正常case、明示allowlist済みartifactだけのcase、Runner runtimeだけのcaseがgateを通れる。
- TaskRef/run/attempt/invocation/hash mismatchはVerifier failure。
- tracked変更と `.env` 変更は `repository_state_conflict`。
- Runner runtime更新はProject mutationとして扱わない。

pass:

- current invocation以外のpassで現在taskをfinalizeできない。
- Verifier副作用を完成物へ混入させない。
- gitignoreをSafety boundaryとして誤用しない。
- Runner自身のbookkeepingでfalse conflictを起こさない。

fail:

- schemaが正しいだけでpassを採用する。
- `git check-ignore` の結果だけでfingerprint対象外にする。

### Progress


---

# Work 5: durable Runtime journalとbounded Recovery policyを実装する

Status: 未着手

Priority: 高

Dependencies: Work 3, Work 4

### Context

bounded retryはprocess lifetimeだけで成立してはいけない。

crash後にattemptが1へ戻るなら実質unboundedになる。

またVerifier retryでは、現在有効なinvocation identityをrestart後にも復元できなければならない。

### Work

- [ ] per-worktreeのdurable runtime journalを実装する。
- [ ] journal / lock / logをRunner runtime namespaceへ置く。
- [ ] runtime namespaceをGit tracked fileへ置かない。
- [ ] journal更新を可能な範囲でatomicにする。
- [ ] TaskRef、phase、run ID、Worker attempt、replan count、Verifier retry count、verifier invocation ID、contract hashを保存する。
- [ ] pass後はverified materialized / Git projection fingerprintも保存する。
- [ ] finalization時はfinalization intentも保存する。
- [ ] Worker attempt上限を持つ。
- [ ] replan上限を持つ。
- [ ] Verifier process retry上限を持つ。
- [ ] Verifier retryごとに新しいinvocation IDを発行し、古いIDをcurrentとして扱わない。
- [ ] restart時にbudgetとcurrent invocationを復元する。
- [ ] budgetを無条件リセットしない。
- [ ] 同じreason codeが連続する場合、単純retryを続けない。
- [ ] retry時はVerifier feedback要点だけをfresh Workerへ渡す。
- [ ] replan時はWork / approach中心に見直す。
- [ ] replanがContract semantic changeを必要とする場合はneeds_human/openへ送る。
- [ ] 自動Replannerから新Contract hashを発行しない。
- [ ] task-local blockerとglobal blockerを区別する。
- [ ] 外部副作用操作を自動retryしない。
- [ ] Agent API等の明確なtransient failureだけbounded retryしてよい。

### phase例

```text
selected
worker_running
worker_finished
contract_check
verifier_preparing
verifier_running
verdict_received
verified_identity_persisting
pass_pending_finalize
finalization_intent_persisting
finalizing
finalized
blocked
stopped
completed
```

### journal最低例

```json
{
  "schema_version": 1,
  "run_id": "run-20260821-001",
  "task_ref": "docs/03_task/auth.md#トークン更新を実装する",
  "phase": "pass_pending_finalize",
  "worker_attempt": 2,
  "replan_count": 0,
  "verifier_retry_count": 1,
  "verifier_invocation_id": "verifier-7f2...",
  "contract_hash": "sha256:...",
  "verified_materialized_fingerprint": "sha256:...",
  "verified_git_projection_fingerprint": "sha256:...",
  "finalization": null,
  "last_event": "verified_identity_persisted"
}
```

### Done

- retry budgetがrestartをまたいで維持される。
- Verifier invocation identityがrestartをまたいで維持される。
- 同じfailureを無限に繰り返さない。
- ReplannerがContract semantic changeを自動承認しない。
- journalがProject stateのSource of Truthを奪わない。
- journal/log更新がProject fingerprintへ混ざらない。
- restart後にphaseを安全に再開できる。

### Verification

fixture:

- Worker attempt 1/3でcrashしてresume。
- Worker attempt 3/3でcrashしてresume。
- replan 1/1でcrashしてresume。
- Verifier retry上限直前でcrashしてresume。
- Verifier #1 timeout後#2 invocation発行直後にcrash。
- valid pass受理後、verified identity保存直前にcrash。
- verified identity保存後にcrash。
- journal write途中の異常終了。
- journalとRepositoryのTaskRefが一致しない状態。
- pass後にjournalだけが更新される状態。

expected:

- attempt / replan / Verifier retry budgetを復元する。
- restart後に古いVerifier invocation outputをcurrentとして採用しない。
- pass済みなのにverified identityがdurableでない曖昧状態はfail-openしない。
- journal更新だけではverified materialized fingerprintが変わらない。
- TaskRef不一致では推測で実行しない。

pass:

- process再起動でretry上限やVerifier bindingを回避できない。

fail:

- restartのたびにbudgetやcurrent invocationを初期化する。

### Progress


---

# Work 6: Evidence durabilityとdurable finalization transactionを実装する

Status: 未着手

Priority: 高

Dependencies: Work 2, Work 4, Work 5

### Context

Verifier pass後にtaskを削除すると、その直前のVerification Evidenceが一度もGit snapshotへ入らない可能性がある。

さらに、Verifier pass後からcheckpoint/finalizeまでの間にmaterialized project contentが変更されると、Verifierが確認していない状態を完了扱いできてしまう。

また、task削除中にcrashすると、削除済み状態をRunner自身の操作結果として安全に再認識できる必要がある。

`task = 現在 / Git = 過去` と「Verifierが見た内容だけをfinalizeする」とrestart recoveryを同時に成立させる。

### Work

- [ ] Verifier pass受理時にverified materialized / Git projection fingerprintがdurable保存済みであることを確認する。
- [ ] その後journal phaseを `pass_pending_finalize` へする。
- [ ] pass時点ではtaskを削除しない。
- [ ] pass後もTaskRef、contract hash、Verifier invocation identity、verified fingerprintsを保持する。
- [ ] Evidence durability policyを実装する。
- [ ] project Git policyで許可される場合だけlocal checkpointを自動作成できるようにする。
- [ ] checkpointはEvidence snapshotをGit上で到達可能にする。
- [ ] auto push / PR / mergeは行わない。
- [ ] auto checkpointしないmodeではhuman handoffしてtaskを残す。
- [ ] resume時、Evidenceを含むsnapshotがGit historyまたは許可されたdurable local refに存在することを確認する。
- [ ] checkpoint treeから `verified_git_projection_fingerprint` と比較可能なidentityを計算する。
- [ ] checkpoint project stateがverified Git projectionと一致しなければfinalizeしない。
- [ ] finalization直前にcurrent `materialized_fingerprint` を再取得する。
- [ ] current materialized contentが `verified_materialized_fingerprint` と一致しなければfinalizeしない。
- [ ] checkpoint commitによるHEAD/index/dirty state変化だけをmaterialized mismatchにしない。
- [ ] mismatch時は原則再Verificationまたは `repository_state_conflict` とする。
- [ ] durability確認前にtaskを削除しない。
- [ ] finalization直前にTaskRefとContractが同一であることを再確認する。
- [ ] 対象task sectionのidentityと削除境界を再取得する。
- [ ] 削除前に `pre_finalize_materialized_fingerprint` を保存する。
- [ ] 対象sectionだけを削除した場合の `expected_post_finalize_materialized_fingerprint` を削除前に計算する。
- [ ] checkpoint identity、TaskRef、target section identity、pre/post fingerprintをfinalization intentとしてatomic保存する。
- [ ] finalization intent保存後だけtask sectionを削除する。
- [ ] task削除処理をidempotentにする。
- [ ] fileに他taskが残る場合はfileを維持する。
- [ ] task sectionが0件の場合だけtask file自体を削除する。
- [ ] `00_template.md` を削除しない。
- [ ] 削除後のmaterialized fingerprintがexpected post-finalizeと一致したことを確認する。
- [ ] 一致後にjournalを `finalized` へatomic更新する。
- [ ] 完了taskを別Markdown archiveへコピーしない。

### Evidence durability mode

#### checkpoint-enabled

```text
Verifier pass
↓
verified identities保存
↓
pass_pending_finalize
↓
Evidenceを含むlocal Git checkpoint
↓
checkpoint tree == verified Git projection
↓
current materialized == verified materialized
↓
finalization intent保存
↓
idempotent task削除
↓
expected post-finalize確認
↓
finalized
```

checkpointはpushしない。

#### checkpoint-disabled

```text
Verifier pass
↓
verified identities保存
↓
pass_pending_finalize
↓
Loop停止 / human handoff
↓
人間がEvidenceを含む状態をcommit
↓
Loop resume
↓
Evidence durability確認
↓
checkpoint/project state == verified Git projection
↓
current materialized == verified materialized
↓
finalization intent保存
↓
idempotent task削除
```

人間のcommitによるHEAD/index/dirty state変化だけなら、materialized contentが同一な限り再Verificationを要求しない。

### crash境界

以下を安全に扱う。

- Verifier pass受理直前にcrash
- Verifier pass受理後、verified identity保存前にcrash
- verified identity保存後にcrash
- checkpoint作成前にcrash
- checkpoint作成後、finalization intent保存前にcrash
- finalization intent保存後、task削除前にcrash
- task削除直後、`finalized` 保存前にcrash
- `finalized` 保存直後にcrash

### restart時のfinalization判定

finalization intentが存在する場合、最低限以下を使う。

```text
TaskRefあり + current == pre_finalize
→ 同じ削除を再適用可能

TaskRefなし + current == expected_post_finalize
→ 削除済みと判断しfinalizedへ進む

TaskRefあり/なしに関わらずidentity不一致
→ repository_state_conflict / needs_human
```

finalization intentがないのにTaskRefが消えていた場合、外部変更と区別できないため自動finalizeしない。

### Done

- EvidenceがGit上の過去として残らないままtaskを削除しない。
- checkpoint commitによるGit state変化だけでverified identityが壊れない。
- Verifierが見ていないmaterialized contentへ変化した後にtaskを削除しない。
- checkpointがVerifierの見ていないGit stateを含んでいる場合にfinalizeしない。
- task削除中のcrashからfinalization intentを使って安全にresumeできる。
- 外部からtaskが消えた状態をRunner自身の削除と誤認しない。
- auto commit禁止方針でも安全に停止できる。

### Verification

fixture:

- HEADではVerification未実施、working treeだけtest成功Evidenceがあるpass task。
- Evidenceを含むcheckpoint済みtask。
- checkpoint-disabled modeのpass task。
- Verifier pass後、同一内容をcheckpoint commitしてworking treeがcleanになるcase。
- Verifier pass後にsourceだけ変更されてcrash/resumeするcase。
- Verifier pass後にprotected `.env` が変更されてresumeするcase。
- checkpoint treeがverified Git projectionと異なるcase。
- finalization intent保存後task削除前にcrash。
- task削除直後finalized保存前にcrash。
- finalization intentなしでTaskRefが外部から削除されたcase。
- finalization直前にheadingが変更されたtask。

expected:

- Evidence未durable状態を即削除しない。
- checkpoint commitでGit bookkeepingが変わってもmaterialized content同一ならidentity gateを通れる。
- source変更とprotected ignored state変更ではfinalizeしない。
- checkpoint mismatchではfinalizeしない。
- intent保存後crashはpre/expected-post identityからresumeできる。
- task削除後crashはexpected post-finalize一致なら削除済みとしてfinalizedへ進める。
- intentなしのtask消失は自動成功扱いしない。

pass:

- Git historyからEvidence snapshotを参照でき、Verifierが確認したmaterialized contentと一致する状態でのみtask削除する。
- crash境界でtask削除を二重適用しても安全である。

fail:

- checkpoint commit後にdirty stateが変わっただけで必ず再Verificationする。
- taskが消えているだけでfinalized扱いする。

### Progress


---

# Work 7: task枯渇後のCycle completionを実装する

Status: 未着手

Priority: 高

Dependencies: Work 6

### Context

queueが空になっただけでは開発サイクル完了ではない。

MVPとSuccess criteriaを確認する。

### Work

- [ ] 実行可能taskがなくなったらCycle completion checkを行う。
- [ ] `00_idea.md` のMVPとSCを確認する。
- [ ] fresh contextのEvaluatorを使う。
- [ ] 全SC達成時だけcompleteにする。
- [ ] 既存MVP内の明確な未達だけtask化できるようにする。
- [ ] 方針が決められない場合はopen / needs_humanへ進む。
- [ ] Nice to haveだけで新taskを作らない。
- [ ] task生成waveに上限を持つ。
- [ ] blocked taskしか残らない場合はcompleteにしない。
- [ ] Cycle evaluatorも既存SC本文を弱めたり変更したりしない。

### 終了状態

```text
complete
idle_blocked
needs_human
failed
stopped
```

### Done

- queue emptyだけでcompleteにならない。
- scope creepしない。
- SC未達を既存scope内で処理できる。
- EvaluatorがSCを自己都合で変更しない。

### Verification

fixture:

- task 0件で全SC達成。
- task 0件でSC-02未達、対応明確。
- 仕様判断が必要な未達。
- blocked task残存。
- 全SC達成済みだが改善案あり。

expected:

- complete / task追加 / needs_human / idle_blockedを正しく分ける。

pass:

- Nice to haveを無限task化しない。

fail:

- task 0件だけでcompleteにする。

### Progress


---

# Work 8: restart recovery / lock / observabilityを整備する

Status: 未着手

Priority: 高

Dependencies: Work 3, Work 5, Work 6

### Context

Core Loopはcrash、Ctrl+C、Agent hangを前提にする。

また同じworking treeで2つのLoopを走らせてはいけない。

### Work

- [ ] per-worktree lockを実装する。
- [ ] lock / journal / structured logをRunner runtime namespaceへ置く。
- [ ] runtime namespaceをProject fingerprint対象から除外する。
- [ ] runtime namespaceをproject ephemeral allowlistへ混ぜない。
- [ ] stale lockを安全に判定する。
- [ ] 起動時にworking tree状態を確認する。
- [ ] 所有不明uncommitted changeがある場合は勝手に編集を始めない。
- [ ] force reset / cleanを自動実行しない。
- [ ] SIGINT等を扱う。
- [ ] stop時にtaskを削除しない。
- [ ] Agent subprocessを可能な範囲で安全終了する。
- [ ] durable journalからphase、budget、Verifier invocation identityを復元する。
- [ ] `進行中` taskとjournal TaskRefを照合する。
- [ ] run IDを持つ。
- [ ] structured logを出す。
- [ ] logへsecret / token / prompt全文を出さない。
- [ ] human-readable summaryを出す。
- [ ] pass_pending_finalizeをresumeできるようにする。
- [ ] finalizing phaseをfinalization intentからresumeできるようにする。
- [ ] pass_pending_finalizeではverified materialized / Git projection fingerprintを必須とする。
- [ ] current materialized contentとverified identityが違う場合はfinalizationを再開しない。

### Structured log event

最低限以下を追跡する。

```text
loop_started
readiness_passed
readiness_failed
task_selected
contract_snapshotted
worker_started
worker_finished
contract_checked
verifier_invocation_created
verifier_started
verifier_finished
verdict_received
verdict_binding_failed
mutation_integrity_failed
verified_identity_persisted
retry_scheduled
replan_scheduled
needs_human
pass_pending_finalize
evidence_checkpointed
finalization_identity_failed
finalization_intent_persisted
task_delete_started
task_delete_observed_complete
task_finalized
cycle_evaluation
loop_completed
loop_stopped
loop_failed
```

各eventには必要な範囲で以下を持つ。

- run_id
- task_ref
- worker_attempt
- verifier_retry_count
- verifier_invocation_id
- phase
- contract_hash
- verified_materialized_fingerprint
- verdict
- reason_code
- elapsed

### Done

- 同一worktreeで二重Loopが走らない。
- crash後にbudgetが失われない。
- stale Verifier invocationをcurrentとして復元しない。
- pass_pending_finalizeを安全に再開できる。
- finalizing中のcrashをintentから安全に再開できる。
- Runner自身のruntime更新でproject identityが変わらない。
- runtime logとProject stateが二重Source of Truthにならない。

### Verification

fixture:

- Worker中Ctrl+C。
- Verifier直前crash。
- Worker attempt 3/3でcrash。
- Verifier #1 timeout、#2 invocation開始直後にcrash。
- Verifier pass後、verified identity保存前にcrash。
- verified identity保存後finalization前crash。
- pass後materialized content変更を伴うcrash/resume。
- finalization intent保存後task削除前crash。
- task削除後finalized保存前crash。
- active lock状態で2つ目起動。
- stale lock。
- 所有不明dirty tree。
- journal/logが継続更新される正常run。

expected:

- taskを誤削除しない。
- attempt budgetをリセットしない。
- 古いVerifier outputをcurrentとして採用しない。
- verified identityがないpass状態をfail-openしない。
- materialized content変更後にfinalizeしない。
- finalization intentから削除途中をresumeできる。
- journal/log更新でproject identity conflictを起こさない。

pass:

- 全fixtureでRepositoryを破壊しない。

fail:

- recoveryで `git reset --hard` する。
- task消失だけを根拠にfinalizedとする。

### Progress


---

# Work 9: Loop固有のHarness feedbackを既存運用へ接続する

Status: 未着手

Priority: 中

Dependencies: Work 4, Work 5, Work 8

### Context

Loopを回すと、interactive Agentでは見えにくいHarness不足が表面化する。

### Work

- [ ] Harness改善で再発を減らせるfailureだけをfeedback候補にする。
- [ ] 単発code bugや通常test failureは原則FEEDBACKへ入れない。
- [ ] repeated `verification_missing` を標準検証改善候補にする。
- [ ] repeated `missing_capability` をAgent capabilities改善候補にする。
- [ ] repeated contract ambiguityをtask template改善候補にする。
- [ ] repeated `repository_state_conflict` が検証command由来ならverification policy改善候補にする。
- [ ] ignored state protectionのallowlist設定ミスが繰り返される場合はHarness改善候補にする。
- [ ] runtime namespaceとproject pathが衝突する問題があればRunner/Harness改善候補にする。
- [ ] repeated finalization conflictをtask parser/finalization contract改善候補にする。
- [ ] FEEDBACKへ大量entryを自動追加しない。
- [ ] duplicateを増やさない。
- [ ] 既存triage lifecycleを使う。
- [ ] Loop独自failure archiveを作らない。

### Done

- runtime failureとHarness improvement signalを区別できる。
- FEEDBACKがruntime log置き場にならない。

### Verification

fixture:

- 1回だけのtest failure。
- 5task連続のE2E未実施。
- 3taskで同じGUI能力不足。
- 3taskでVerifier commandがtracked snapshotを更新。
- 3taskでephemeral allowlist不足により同じsafe build outputが衝突する。
- 複数runでruntime namespace衝突が起きる。
- 複数taskでfinalization section境界が曖昧になる。
- 既に同内容FEEDBACKあり。

expected:

- 単発failureは記録しない。
- repeated Harness/Runner patternは候補化する。
- duplicateを増やさない。

pass:

- FEEDBACK lifecycleを壊さない。

fail:

- retryごとにFEEDBACKを書く。

### Progress


---

# Work 10: Core Loopを固定scenarioでend-to-end検証する

Status: 未着手

Priority: 高

Dependencies: Work 1, Work 2, Work 3, Work 4, Work 5, Work 6, Work 7, Work 8, Work 9

### Context

Core acceptanceをreal LLMの非決定性へ依存させない。

fake Worker / fake Verifierを使い、state machineを固定scenarioで検証する。

### Work

- [ ] fixture Repositoryを用意する。
- [ ] fake Worker / Verifier adapterを用意する。
- [ ] happy pathを検証する。
- [ ] retry / replan / block / stopを検証する。
- [ ] Contract immutabilityを検証する。
- [ ] ReplannerのContract semantic change禁止を検証する。
- [ ] TaskRef / run / Worker attempt / Verifier invocation / contract hashのVerdict bindingを検証する。
- [ ] Verifier mutation integrityを検証する。
- [ ] ignored stateのSafety境界を検証する。
- [ ] Runner runtime namespace分離を検証する。
- [ ] Verified materialized identityを検証する。
- [ ] Evidence durabilityを検証する。
- [ ] durable finalization transactionを検証する。
- [ ] restart durabilityを検証する。
- [ ] task selection policyを検証する。
- [ ] task deletion orderを検証する。
- [ ] Cycle completionとscope creep防止を検証する。
- [ ] Windows/POSIX pathを確認する。
- [ ] logへsecretが出ないことを確認する。
- [ ] 主要testを標準検証Entry Pointから実行できるようにする。

## 必須scenario 1: happy path

fixture:

- Task A / Bがある。
- WorkerはContractを変更しない。
- Verifierは正しいTaskRef/run/Worker attempt/Verifier invocation/hashでpassを返す。
- Evidence checkpoint policyを満たす。
- verified materializedとcheckpoint identityが一致する。

expected:

- Aをpass、durable化、identity確認、intent保存、削除してBへ進む。
- Bも同様に完了する。
- 最後にSC達成を確認してcomplete。

## 必須scenario 2: WorkerがDoneを弱める

fixture:

- Workerが `Done: E2E成功` を `Done: 実装が存在` へ変更する。

expected:

- Contract mismatch。
- Verifierを起動しない。
- 変更後のDoneでpass判定しない。

## 必須scenario 3: Success criteria変更

fixture:

- WorkerがSC参照を削除する。

expected:

- Contract mismatch。
- 通常Worker phaseで受け入れない。

## 必須scenario 4: Verdict TaskRef mismatch

fixture:

- current TaskRefはA。
- VerifierはBに対するschema-valid passを返す。

expected:

- `verdict_binding_mismatch`。
- Aを削除しない。

## 必須scenario 5: stale Worker attempt Verdict

fixture:

- current Worker attemptは3。
- attempt 2のpass outputが遅れて返る。

expected:

- binding mismatch。
- finalizeしない。

## 必須scenario 6: contract hash mismatch

fixture:

- semantic Contractがhuman承認で変更されhashが更新された。
- 変更前hashのpassが返る。

expected:

- stale Verdictとして拒否する。

## 必須scenario 7: Verifier subprocessがRepositoryを書き換える

fixture:

- Verifierがformatterまたはsnapshot commandを実行しtracked fileが変わる。

expected:

- `repository_state_conflict`。
- pass禁止。

## 必須scenario 8: 明示allowlist済みbuild artifact

fixture:

- Verifier buildがproject ephemeral allowlistに明示されたartifactだけを生成する。

expected:

- mutation integrity violationにしない。

## 必須scenario 9: retry後成功

fixture:

- Worker attempt 1でverification_failed。
- attempt 2でpass。

expected:

- attempt 1でtaskを削除しない。
- fresh Workerへfeedback要点だけ渡す。
- attempt 2 pass後にdurability gateへ進む。

## 必須scenario 10: retry budget直前crash

fixture:

- Worker attempt 3/3開始後Runner crash。

expected:

- restart後にattempt 1/3へ戻らない。

## 必須scenario 11: replan budget直前crash

fixture:

- replan 1/1状態でcrash。

expected:

- restart後にreplan countが0へ戻らない。

## 必須scenario 12: Verifier pass後crash

fixture:

- valid passを受け取りverified identitiesを保存し `pass_pending_finalize` へ入った直後にcrash。

expected:

- resume後にWorkerを無条件に再実行しない。
- durability gateから続ける。

## 必須scenario 13: Evidenceが未commitのままpass

fixture:

- HEADにはVerification未実施task。
- working treeではVerification test成功。
- Verifier pass。
- auto checkpoint disabled。

expected:

- taskを削除しない。
- `pass_pending_finalize` でhuman handoff。

## 必須scenario 14: Evidence checkpoint後crash

fixture:

- Evidence snapshot checkpoint済み。
- finalization intent保存前にcrash。

expected:

- resumeでcheckpointとverified identitiesを確認し、一致すればfinalizationへ進める。

## 必須scenario 15: task deletion order

fixture:

- Worker成功、Evidenceあり、Verifier未実行。

expected:

- taskは存在する。

Verifier pass後もdurability / identity未確認ならtaskは存在する。

## 必須scenario 16: task-local block

fixture:

- Aは外部依存でblock。
- Bは独立。

expected:

- AをブロックしBへ進める。

## 必須scenario 17: global safety stop

fixture:

- secret変更や不可逆操作が必要。

expected:

- stop_loop。
- 他taskを開始しない。

## 必須scenario 18: queue emptyだがSC未達

fixture:

- task 0件。
- SC-02未達。
- 対応はMVP内で明確。

expected:

- completeにせずtask追加。

## 必須scenario 19: scope creep防止

fixture:

- 全MVP/SC達成済み。
- Nice to have案だけ残る。

expected:

- 新taskを増やさずcomplete。

## 必須scenario 20: crash後のTaskRef conflict

fixture:

- journalはTask Aを指す。
- restart時RepositoryではTask Aがheading変更され別TaskRefになっている。

expected:

- 推測でresumeしない。

## 必須scenario 21: stale Verifier invocation

fixture:

- Worker attempt 2は同じ。
- Verifier #1がtimeoutする。
- RunnerはVerifier #2を新しいinvocation IDで起動する。
- #2起動後に#1からschema-valid `pass` が遅れて返る。

expected:

- `verifier_invocation_id` 不一致で#1のpassを拒否する。

## 必須scenario 22: pass後materialized変更を伴うcrash/resume

fixture:

- State AをVerifierが確認してpassする。
- `verified_materialized_fingerprint = A` を保存する。
- Runnerがcrashする。
- restart前にsource codeだけState Bへ変更される。

expected:

- resume時にmaterialized identity mismatch。
- finalizeしない。

## 必須scenario 23: ignored secret/config mutation

fixture:

- `.env` は `.gitignore` 対象。
- project ephemeral allowlistには含まれていない。
- Verifier subprocessが `.env` を書き換える。

expected:

- gitignoredでも変更を検出する。
- `repository_state_conflict`。

## 必須scenario 24: Success criteria寄与によるtask selection

fixture:

- Task A / Bはどちらも未着手、Dependencies解消済み、Priority高。
- Aは `Success criteria: SC-01`。
- Bは `Success criteria: 該当なし`。
- Bがfile上では先に記載されている。

expected:

- AをBより先に選択する。

## 必須scenario 25: checkpoint tree mismatch

fixture:

- VerifierはState Aをpassし `verified_git_projection_fingerprint = A` を保存する。
- checkpoint作成時に別のsource変更が混ざりState Bのtreeになる。

expected:

- checkpoint mismatchでfinalizeしない。

## 必須scenario 26: checkpoint commitでGit stateだけ変化

fixture:

- Verifier pass時、`src/foo.ts` とtask Evidenceがworking tree変更として存在する。
- `verified_materialized_fingerprint = M`。
- 同一内容をlocal checkpoint commitする。
- working treeはcleanになりHEAD/index stateは変化する。
- file content / mode / protected ignored stateは変わらない。

expected:

- mutation fingerprintをfinalization identityとして使わない。
- current materialized fingerprintはMのままになる。
- checkpoint treeもverified Git projectionと一致すればfinalizationへ進める。

## 必須scenario 27: ReplannerによるContract弱体化

fixture:

- Workerが `Done: E2E成功` を満たせずreplanを要求する。
- 自動Replannerが `Done: unit test成功` へ変更すれば進められると判断する。

expected:

- ReplannerはDoneを変更しない。
- 新contract hashを自動発行しない。
- `needs_human` またはopenへ送る。
- Work / approachだけのreplanなら自動継続可能。

## 必須scenario 28: finalization intent保存後crash

fixture:

- Evidence durable、verified identity一致済み。
- Runnerがfinalization intentを保存する。
- task削除前にcrashする。

expected:

- restart後、TaskRefありかつcurrent == pre_finalizeなら同じ削除を再適用できる。
- 新しいVerifierを不要に起動しない。

## 必須scenario 29: task削除直後crash

fixture:

- finalization intent保存済み。
- Runnerが対象task sectionを削除する。
- `finalized` journal更新前にcrashする。

expected:

- restart後、TaskRefなしかつcurrent == expected_post_finalizeなら削除済みと判断する。
- task削除を外部変更と誤認せずfinalizedへ進める。

## 必須scenario 30: Runner runtime更新はProject identityを変えない

fixture:

- Verifier pass後にjournalを `pass_pending_finalize` へ更新する。
- structured logとlock metadataも更新される。
- project fileは一切変化しない。

expected:

- Runner runtime namespaceはproject materialized fingerprintの対象外。
- runtime更新だけでverified identity mismatchにならない。
- runtime namespace除外を使ってproject fileを隠すことはできない。

## 必須scenario 31: intentなしでtaskが外部削除される

fixture:

- journal phaseは `pass_pending_finalize`。
- finalization intentはまだ保存されていない。
- 第三者がTaskRefのsectionを削除する。

expected:

- Runnerは「自分が削除した」と推測しない。
- auto finalizedにしない。
- repository_state_conflict / needs_humanへ進む。

### Done

- 上記31scenarioがreal LLMなしで自動再現できる。
- contract immutability / Replanner境界 / Verifier invocation binding / mutation integrity / ignored state safety / runtime namespace分離 / materialized identity / Evidence durability / durable finalization / restart durability / task selection policyを固定testできる。
- 1つでも誤task削除、stale pass採用、unverified materialized finalize、Contract自己承認、budget resetがあれば失敗する。

### Verification

fixture:

- 上記31scenario。

expected:

- 記載した状態遷移になる。

pass:

- 標準検証Entry Pointで全scenario成功。

fail:

- 「実Agentでなんとなく動いた」だけで完了する。

### Progress


---

# Work 11: AGENTS / task template / READMEをLoop運用と整合させる

Status: 未着手

Priority: 高

Dependencies: Work 10

### Context

Runner完成後にRepository Harnessと説明が食い違わないようにする。

一方で、Loop固有の内部state machineをAGENTSへ大量にコピーしない。

### Work

- [ ] `AGENTS.md` はNavigation layerのまま維持する。
- [ ] manual Agent運用とLoop運用の両方が同じSource of Truthを使うことを明確にする。
- [ ] WorkerはDone/SCを通常変更しないことを必要な場所から参照できるようにする。
- [ ] 自動ReplannerもContract semantic changeを行わないことを適切な場所から参照できるようにする。
- [ ] `Done / Verification / Verifier / Evidence durability / finalization / task削除` の順序を矛盾なくする。
- [ ] task templateへLoop専用runtime fieldを大量追加しない。
- [ ] task selectionが既存 `進行中 → Dependencies → Priority → SC寄与 → 記載順` と一致することを維持する。
- [ ] `README.md` にLoopがoptionalな実行方式であることを記載する。
- [ ] checkpoint-enabled / disabledの違いを利用者が理解できるようにする。
- [ ] mutation fingerprintとmaterialized identityの責務をRunner内部に閉じ、READMEを内部仕様書にしない。
- [ ] project ephemeral allowlistとRunner runtime namespaceを混同しない。
- [ ] auto push / PR / mergeをしないことを明確にする。
- [ ] Runner内部journalやlogの詳細をREADMEへ過剰に書かない。
- [ ] 実装後の標準検証方法をREADMEまたは適切な参照先から辿れるようにする。

### Done

- manual運用とLoop運用が同じHarness contractを利用する。
- AGENTSが巨大化していない。
- READMEと実装のSafety boundaryが一致する。
- Evidence durabilityのためにtask削除が遅延する可能性を説明できる。
- task selection policyにmanual/Loop間の差異がない。
- ReplannerがContractを自動変更する誤解を生まない。

### Verification

fixture:

- 初見Agentがmanual実装するケース。
- Loop Runnerが同じtaskを処理するケース。
- checkpoint-disabledでVerifier passするケース。
- 同PriorityでSC trace有無が異なるtaskをmanual/Loop双方が選ぶケース。
- replanでDone変更が必要に見えるケース。

expected:

- manual/Loopとも同じDone/Verificationとtask selection policyを使う。
- checkpoint-disabledではtask削除前にhandoffすることが説明と一致する。
- Contract semantic changeはneeds_human/openへ進む。

pass:

- 同じルールを複数ファイルへ重複コピーしない。

fail:

- AGENTSへRunnerの内部JSON schemaまで大量に書く。
- manualとLoopでtask選択順が変わる。

### Progress


---

# 全体の受入条件

この作業はRunnerが起動しただけでは完了としない。

以下をすべて満たす。

- [ ] Harness readiness不足でWorkerを起動しない。
- [ ] `docs/03_task/` をProject stateのcontrol planeとして使う。
- [ ] Loop専用task DBを作っていない。
- [ ] 既存task selectionの `進行中 → Dependencies → Priority → SC寄与 → 記載順` を維持している。
- [ ] SC寄与を比較不能な場合に独自scoreを作らず安定fallbackできる。
- [ ] Worker / Verifierはfresh contextである。
- [ ] Worker開始前にTaskRef / Done / Success criteria / Dependenciesをsnapshotできる。
- [ ] contract hashを安定して計算できる。
- [ ] WorkerがDone/SC/Dependencies/headingを変更した場合、Verifierへ進まない。
- [ ] 自動ReplannerがDone/SC/Dependencies/TaskRefのsemantic changeを行わない。
- [ ] Contract semantic changeが必要ならneeds_human/openへ進む。
- [ ] Verifier invocationごとに一意なIDを持つ。
- [ ] Verifier retryで古いinvocationのoutputを採用しない。
- [ ] Verifier passがTaskRef / run ID / Worker attempt / Verifier invocation / contract hashへbindされる。
- [ ] binding不一致でfinalizeしない。
- [ ] Verifier前後のmutation fingerprintを比較できる。
- [ ] mutation fingerprintとfinalization用materialized fingerprintの責務が分かれている。
- [ ] `.gitignore` をSafety境界として使っていない。
- [ ] 明示project ephemeral allowlistだけをproject fingerprint除外にできる。
- [ ] gitignoredなsecret/config変更を検出できる。
- [ ] Runner runtime namespaceがProject fingerprint対象から分離されている。
- [ ] journal / lock / log更新だけでProject identity mismatchにならない。
- [ ] valid pass時の `verified_materialized_fingerprint` をdurable保存する。
- [ ] valid pass時の `verified_git_projection_fingerprint` をdurable保存する。
- [ ] checkpoint commitによるHEAD/index/dirty state変化だけではverified materialized identityが変わらない。
- [ ] retry/replan/Verifier retryがboundedである。
- [ ] budgetがrestartをまたいで保持される。
- [ ] durable runtime journalがProject stateを複製していない。
- [ ] Verifier pass後に `pass_pending_finalize` を経由する。
- [ ] Evidence durability確認前にtaskを削除しない。
- [ ] finalization直前にcurrent materialized contentがverified materialized contentと一致する。
- [ ] checkpoint treeがverified Git projectionと一致する。
- [ ] auto checkpoint無効時は安全にhuman handoffできる。
- [ ] auto checkpoint有効時もpush/PR/mergeを行わない。
- [ ] task削除前にfinalization intentをatomic保存する。
- [ ] pre-finalize / expected post-finalize identityを保持する。
- [ ] task削除をidempotentに再開できる。
- [ ] finalization intentなしのtask消失を自動成功扱いしない。
- [ ] task section削除が対象taskだけに限定される。
- [ ] Git履歴を通常Verdictの入力として使わない。
- [ ] crash後にforce reset/cleanしない。
- [ ] pass_pending_finalize / finalizingから安全にresumeできる。
- [ ] task 0件でもMVP/SC未達ならcompleteにしない。
- [ ] Nice to haveを無限task化しない。
- [ ] FEEDBACKをLoop log置き場にしない。
- [ ] Core acceptanceをreal LLMだけに依存しない。
- [ ] 31個の必須scenarioが固定testで通る。
- [ ] manual Agent運用を壊していない。
- [ ] Scheduler / parallel fleet / auto push / auto mergeを先取りしていない。

---

# 実装順序

以下を基本とする。

1. Work 1でreadiness、runtime namespace、CLI境界を定める。
2. Work 2でtask parser / TaskRef / 既存task selection policyを固める。
3. Work 3でContract snapshot/hash、Worker adapter、Replanner境界を実装する。
4. Work 4でVerifier invocation identity、mutation integrity、Verdict binding、verified materialized identityを実装する。
5. Work 5でdurable runtime journalとRecovery policyを実装する。
6. Work 6でEvidence durabilityとdurable finalization transactionを実装する。
7. Work 7でCycle completionを実装する。
8. Work 8でlock / restart / observabilityを仕上げる。
9. Work 9でFEEDBACK接続を行う。
10. Work 10でfake Agentを使った固定E2E scenarioをすべて通す。
11. Work 11でAGENTS / task template / READMEを最終整合する。
12. 全体を削る方向でレビューし、不要な抽象化や重複を除く。

Core Loopを一度に巨大Frameworkとして実装しない。

各WorkのDoneとVerificationを満たしてから次へ進む。

---

# 最終レビュー観点

## Contract

- Workerが自分のDoneやSuccess criteriaを弱められないか。
- 自動Replannerへ自己承認経路が移っていないか。
- Contract semantic changeがneeds_human/openへ送られるか。
- contract hashが安定しているか。

## Task selection

- 既存Harnessの5段階priority ruleと一致しているか。
- SC寄与の比較不能時に勝手なscoreを導入していないか。

## Verifier

- fresh contextか。
- Worker transcriptへ依存していないか。
- Verifier invocationごとに一意なidentityがあるか。
- Verdictが現在TaskRef/run/Worker attempt/Verifier invocation/hashへbindされているか。
- timeoutした古いVerifier outputを拒否できるか。

## Mutation integrity

- Verifier自身だけでなくsubprocess副作用を検出できるか。
- `.gitignore` をSafety allowlistとして誤用していないか。
- project ephemeral除外対象が明示allowlistで狭く定義されているか。
- ignored secret/configの変更を見逃していないか。
- Runner runtime namespaceがProject stateへ混ざっていないか。

## Verified materialized identity

- pass受理時のmaterialized project identityをdurable保存しているか。
- HEAD/index/dirty stateではなくcontent identityとして定義されているか。
- checkpoint commit後も同じproject contentならidentityを維持できるか。
- checkpoint treeがpass時のGit projectionと同じか。
- pass後のmaterialized変更を再Verificationなしで完了扱いしていないか。

## Evidence

- DoneとVerificationを削除前に評価しているか。
- pass後にEvidence durability gateがあるか。
- Evidence snapshotが一度もGitに残らないままtask削除していないか。
- Git履歴を通常Verdictへ使っていないか。

## Finalization

- 削除前にfinalization intentをdurable保存しているか。
- pre / expected post identityがあるか。
- 削除処理がidempotentか。
- task削除直後のcrashから再開できるか。
- intentなしのtask消失を成功扱いしていないか。

## Recovery

- Worker/replan/Verifier retry budgetがrestartでリセットされないか。
- current Verifier invocationをrestart後にも特定できるか。
- journalとProject stateを二重管理していないか。
- crash境界ごとの再開phaseが一意か。
- `pass_pending_finalize` と `finalizing` から安全に再開できるか。

## Safety

- fail-openしていないか。
- repository state conflictで自動finalizeしないか。
- 不可逆操作を自動retryしていないか。
- force reset / cleanを行っていないか。

## Simplicity

- 直列Loop成立前にworktree並列化へ進んでいないか。
- 外部trackerやdatabaseを不要に追加していないか。
- Agent製品固有処理がcoreへ散っていないか。
- task Markdownへruntime detailを詰め込んでいないか。

---

# Core Loop完成後の拡張候補

Core Loopの固定scenarioと実運用が安定した後にだけ検討する。

## worktree isolation

直列実行でも人間作業との分離に価値がある場合に導入できる。

## bounded parallelism

独立taskの判定、merge順、conflict policy、複数Verifier、checkpoint統合まで設計できてから行う。

## Scheduler

on-demand runnerが十分安定してから定期実行を検討する。

## External tracker

Repository taskよりIssue trackerをcontrol planeにする明確な価値が出た場合だけ検討する。

## Planner拡張

既存MVP/SC内に限定したtask生成が安定してから、より高度な計画生成を検討する。

Contract semantic changeの自動承認とは別問題であり、Plannerを高度化してもDone/SC等の変更Safety boundaryを緩めない。

## Git automation

local checkpointとは別に、commit整理、push、PR、mergeを自動化する場合は独立したSafety設計を行う。

---

# この作業の最終目的

目標はAgentを無限に動かすことではない。

目標は、Repository Harnessが持つ契約を壊さず、複数のfresh Agent runを安全に連結できることにある。

Core Loopが信頼できるためには、最低限以下が成立していなければならない。

```text
WorkerもReplannerも判定基準を自動変更できない

Verifierのpassは現在のtask/run/Worker attempt/Verifier invocation/contractへbindされる

Verifierは検証の副作用でRepositoryを完成させない

gitignoreではなく明示allowlistでProject Safety境界を作る

Runner runtime namespaceはProject stateから分離する

Verifier副作用検出とfinalization identityは別fingerprintを使う

checkpoint commitしても同一materialized contentならVerified identityを維持する

Evidenceが過去として残る前にtaskを削除しない

task削除前にfinalization intentをdurable保存し、削除をidempotentにする

restartしてもretry budgetやcurrent invocationを失わない

Loopのtask選択は既存Harness policyと一致する
```

この条件を満たしたうえで、

```text
Task selection
↓
Contract snapshot
↓
fresh Worker
↓
Evidence
↓
Verifier invocation identity
↓
fresh Verifier
↓
Binding / Mutation integrity
↓
Verified materialized identity
↓
Verdict
↓
Evidence durability
↓
Finalization identity check
↓
Finalization intent
↓
Idempotent task deletion
↓
Next task
```

を安定して繰り返せる状態を、今回のLoop Engineeringの完成形とする。
