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
    F -->|No| G[replan / stop]
    F -->|Yes| H[Verification Evidence確認]
    H --> I[Verifier前Workspace fingerprint]
    I --> J[fresh Verifier]
    J --> K[Verifier後Workspace fingerprint]
    K --> L{Workspace integrity OK?}
    L -->|No| M[repository_state_conflict]
    L -->|Yes| N{Verdict binding OK?}
    N -->|No| O[Verifier failure]
    N -->|Yes| P{Verdict}
    P -->|retry| E
    P -->|replan| G
    P -->|block_task| Q[taskをブロック]
    P -->|stop_loop| R[安全に停止]
    P -->|pass| S[pass_pending_finalize]
    S --> T{Evidence durable?}
    T -->|No| U[checkpoint / human handoff]
    U --> T
    T -->|Yes| V[task削除]
    V --> W{次taskあり?}
    W -->|Yes| B
    W -->|No| X[MVP / Success criteria確認]
    X --> Y{達成?}
    Y -->|Yes| Z[Loop完了]
    Y -->|No| AA[task追加 / open / needs_human]
    AA --> B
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
2. 実行可能なtaskから1件を選ぶ。
3. taskのContractをsnapshotする。
4. durable runtime journalへ現在phaseとbudgetを保存する。
5. taskを `進行中` にする。
6. fresh contextのWorkerを起動する。
7. Worker終了後、Contractが不正に変更されていないことを確認する。
8. Workerが残したVerification Evidenceを確認する。
9. Verifier開始前のworkspace fingerprintを取得する。
10. fresh contextのVerifierを起動する。
11. Verifier終了後のworkspace fingerprintを取得し、検証による不正な変更が増えていないことを確認する。
12. Verifier outputのschema validationを行う。
13. Verifier outputを現在のTaskRef、run ID、attempt、contract hashへbindできることを確認する。
14. Verdictに応じてretry / replan / block / stop / passへ分岐する。
15. passでも直ちにtaskを削除せず `pass_pending_finalize` へ進む。
16. Verification EvidenceがGit上の過去として復元できるdurable snapshotに入ったことを確認する。
17. Evidence durabilityを満たした場合だけtaskを削除する。
18. 次taskへ進む。
19. 実行可能taskがなくなったらMVPとSuccess criteriaを最終評価する。
20. 達成済みならcomplete、未達なら既存scope内のtask追加、open、needs_humanへ進む。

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
- VerifierのVerdictをbindして受け取る
- workspace integrityを確認する
- Evidence durabilityを確認する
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

Contract変更は「契約を満たす実装」と同じphaseで行わない。

replan phaseで必要性を確認し、Contract更新を正式に受け入れた後、新しいcontract snapshot/hashを作成してfresh Workerを起動する。

仕様判断やscope変更を伴う場合はhuman/openへ送る。

`Done` を弱めることでpassしやすくする変更を絶対に許可しない。

### Harness policy変更

通常の実装taskでWorkerが `AGENTS.md`、`00_idea.md`、`01_implementation.md` など完了判定に影響するHarness policyを変更した場合も、原則replan対象とする。

ただし現在task自体がHarnessやpolicy変更を目的としている場合は例外になり得る。

その場合でも、何を変更可能なContractとして扱うかをWorker起動前に明示し、Workerが自分自身の受入条件まで自由に変更できる状態にはしない。

## 6. VerifierはWorkerから独立させる

Verifierはfresh contextで起動する。

同じmodelを使ってもよいが、同じconversationを継続しない。

可能ならsource code edit権限を与えない。

VerifierはWorker transcriptではなく、Repository、Contract snapshot、taskの `Verification`、実際の検証結果を見る。

## 7. Verdict binding

Verifier outputはschemaが正しいだけでは不十分である。

VerifierのVerdictを、現在処理中の実行へ厳密にbindする。

Verdictには最低限以下を含める。

```json
{
  "schema_version": 1,
  "task": "docs/03_task/auth.md#トークン更新を実装する",
  "run_id": "run-...",
  "attempt": 2,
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
verdict.attempt == current attempt
verdict.contract_hash == current contract_hash
```

1つでも一致しない場合はVerifier failureである。

passとして扱わず、finalizationへ進まない。

古いattemptの遅延output、別taskへのVerdict、Contract変更前のVerdictを再利用してはいけない。

## 8. VerifierはRepositoryを完成させない

Verifierは観測と判定を行う役割であり、完成物を作る主体ではない。

Verifier自身のeditだけでなく、Verifierが起動したsubprocessの副作用も同じ扱いにする。

Verifier開始前にworkspace fingerprintを取得する。

Verifier終了後に再取得し、許可されていないRepository変更が増えていないことを確認する。

基本対象は以下とする。

- tracked fileのcontent/state
- untrackedかつgitignore対象外のfile
- staged state

通常のbuild cacheなどignore済みartifactは必要以上にfingerprintへ含めなくてよい。

Verification commandがtracked source、snapshot、generated fileなどを変更した場合、その変更を暗黙に採用してpassしてはいけない。

必要な更新ならWorker phaseへ戻し、Workerが実装として行ったうえで再度Verifierを起動する。

Workspace integrity違反は `repository_state_conflict` として扱い、pass禁止とする。

## 9. Autonomyはboundedにする

Loopは無条件の `while true` にしない。

最低限、以下を制限する。

- 1taskあたりのWorker attempt数
- replan回数
- Verifier process retry数
- 1Agent runのtimeout
- 1回のLoop起動で処理する最大task数
- Cycle evaluatorによるtask生成wave数

## 10. Retry budgetはrestartをまたいで保持する

attempt、replan count、Verifier retry countをprocess memoryだけに置いてはいけない。

Runner crashやterminal再起動でbudgetが0へ戻る実装は禁止する。

Project stateとは別のdurable runtime journalへ、少なくとも以下を保存する。

```json
{
  "schema_version": 1,
  "run_id": "run-...",
  "task_ref": "docs/03_task/auth.md#トークン更新を実装する",
  "phase": "worker",
  "worker_attempt": 3,
  "replan_count": 1,
  "verifier_retry_count": 0,
  "contract_hash": "sha256:...",
  "last_event": "worker_started"
}
```

journalはProject stateを複製しない。

以下はRepository側がSource of Truthであり、journalへコピーして別管理しない。

- Work内容
- Done本文
- Verification本文
- Progress本文
- 実装方針

journalは「Loopがどこまで運転したか」とbudgetだけを保持する。

更新は可能な限りatomicに行う。

restart時はjournalとRepositoryの両方を照合し、retry budgetを無条件にリセットしない。

## 11. Project stateとRuntime stateを混ぜない

run ID、process ID、attempt、timeout timer、phaseなどをtask Markdownへ大量に保存しない。

Runtime journalはtracked Markdownにしない。

per-worktreeに安全に分離できるuntracked runtime directoryを使う。

Git repository内部のruntime領域を使う場合はworktree対応を考慮し、`.git` がdirectoryとは限らない前提で実装する。

具体的なpathは実装時に決めてよいが、tracked fileへruntime journalを置かない。

## 12. Evidenceは削除前に評価し、削除前にdurableにする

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
Verifier
↓
Verdict binding / Workspace integrity
↓
pass
↓
pass_pending_finalize
↓
Evidence durability gate
↓
finalize
↓
task削除
```

Evidence durability gateでは、task削除前のEvidenceを含むRepository snapshotがGit上で後から参照可能であることを確認する。

### checkpointを自動作成できる場合

プロジェクトのGit policyで明示的に許可されている場合に限り、Runnerはlocal checkpointを作成してよい。

目的はpushやPRではなく、Evidenceが存在したsnapshotをdurableにすることである。

自動push、PR、mergeは行わない。

checkpoint方式は通常commitでも、明確な専用local refでもよいが、GCで簡単に失われる到達不能objectだけにはしない。

### checkpointを自動作成しない場合

defaultでauto checkpointを許可しない構成でもよい。

その場合、Verifier pass後にtaskを削除せず `pass_pending_finalize` で停止またはhandoffする。

人間または既存Git workflowがEvidenceを含む状態をcommitした後、Runner再開時にそのsnapshotがGit履歴から参照可能であることを確認してfinalizeする。

重要なのは、Evidence durabilityを保証できないままtaskを削除しないことである。

Git履歴は通常Verdictの入力にはしない。

Gitはpass後のEvidence durabilityと完了後の監査に使う。

## 13. 直列で正しく動いてから並列化する

worktree並列化はCore Loop成立後に検討する。

## 14. Loop自身の失敗もHarness feedbackへ戻す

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
- [ ] Evidence durability policyを判断できることを確認する。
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
- Evidence durability modeを判断できる

Agent:
- Workerをfresh contextで起動できる
- Verifierをfresh contextで起動できる
```

### Done

- Harness未整備のRepositoryではAgentを起動しない。
- Runtime durabilityが不足している状態でbounded Loopを開始しない。
- dry-runで実行前判断を確認できる。
- 特定Agent製品へcoreが密結合していない。

### Verification

fixture:

- readinessをすべて満たすRepository。
- DoneがないRepository。
- Worker commandがない環境。
- runtime journalを書けない環境。
- Evidence durability policyを解決できない状態。
- active Loop lockが存在する状態。

expected:

- 1件目だけWorker起動可能。
- 2〜6件目はAgent起動回数0。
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

Loop専用queueを作らず、既存task選択ルールを機械的に扱う。

### Work

- [ ] `docs/03_task/00_template.md` を除外してtask候補を探索する。
- [ ] heading直下のtask metadataからsectionを識別する。
- [ ] H2固定にしない。
- [ ] TaskRefは最低限 `relative path + exact heading` とする。
- [ ] 同一file内の同名headingはambiguousとして停止する。
- [ ] `進行中` を未着手より優先する。
- [ ] Dependencies未解消taskを選ばない。
- [ ] Priorityと記載順を安定して扱う。
- [ ] block taskを通常Worker対象にしない。
- [ ] Success criteriaを取得する。
- [ ] Done / Dependencies / Success criteriaをContract snapshotへ渡せるようにする。
- [ ] task section境界を安全に取得する。
- [ ] dry-runで選択理由を説明できる。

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

### Verification

fixture:

- Priorityが異なる3task。
- 進行中taskと未着手高Priority task。
- Dependencies未解消task。
- H1/H2 task。
- 同一file内の同名heading。

expected:

- 既存ルールどおり選択する。
- 同名headingは停止する。

pass:

- 選択と停止理由が再現できる。

fail:

- 1file1taskを前提にする。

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
- [ ] Harness policy変更も、現在taskがpolicy変更taskでない限りreplan対象とする。
- [ ] Workerはtask削除を行わない。
- [ ] timeoutを扱う。
- [ ] subprocess exit codeと終了理由を取得する。
- [ ] test用fake Worker adapterを作れる構造にする。

### Worker promptの最低契約

Workerへ巨大なRepository説明を埋め込まず、最低限以下を伝える。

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

### Done

- Worker開始前のContractを固定できる。
- Worker終了後にgoalpost移動を検出できる。
- Contract変更後の基準をそのままVerifierへ渡さない。
- fresh Workerを繰り返し起動できる。

### Verification

fixture:

- WorkerがコードとVerificationだけを更新する正常case。
- WorkerがDoneを弱めるcase。
- WorkerがSuccess criteriaを削除するcase。
- WorkerがDependenciesを `なし` に変えるcase。
- Workerがtask headingを変更するcase。
- Workerがreplan必要と明示して停止するcase。

expected:

- 正常caseだけVerifierへ進める。
- Done/SC/Dependencies/heading変更はContract mismatchになる。
- mismatch後に変更後のDoneでVerifierを起動しない。

pass:

- Workerが自分の判定基準を書き換えてpassへ近づけない。

fail:

- VerifierがWorker変更後のDoneをそのまま信頼する。

### Progress


---

# Work 4: 独立Verifier、Workspace integrity、Verdict bindingを実装する

Status: 未着手

Priority: 高

Dependencies: Work 3

### Context

fresh Verifierだけでは十分ではない。

Verifierがどのtask/run/attempt/contractを判定したかをRunnerが検証し、Verifier自身または検証subprocessがRepositoryを書き換えていないことも確認する。

### Work

- [ ] VerifierをWorkerと別process / fresh contextで起動する。
- [ ] Worker transcriptをVerifierへ渡さない。
- [ ] VerifierへTaskRef、Contract snapshot/hash、run ID、attemptを渡す。
- [ ] VerifierへRepository、Done、Verification、必要な標準検証を確認させる。
- [ ] Verifier開始前にworkspace fingerprintを取る。
- [ ] Verifier終了後にfingerprintを再取得する。
- [ ] tracked file、staged state、gitignore外untracked fileの予期しない差分を検出する。
- [ ] Verification commandによるsource/snapshot/codegen変更もVerifier変更として扱う。
- [ ] 許可されていない差分増加時は `repository_state_conflict` とする。
- [ ] Verifier outputをJSON等の機械可読schemaへ固定する。
- [ ] schema validationを行う。
- [ ] schema validation後にTaskRef / run ID / attempt / contract hashを動的照合する。
- [ ] binding不一致をVerifier failureとして扱う。
- [ ] stale Verifier outputを再利用しない。
- [ ] Verifier process failureとtask不合格を区別する。
- [ ] pass以外でfinalizationへ進まない。

### Verdict schema

最低限以下を持つ。

```json
{
  "schema_version": 1,
  "task": "docs/03_task/auth.md#トークン更新を実装する",
  "run_id": "run-20260820-001",
  "attempt": 2,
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

### Binding invariant

```text
verdict.task == current TaskRef
verdict.run_id == current run_id
verdict.attempt == current attempt
verdict.contract_hash == current contract_hash
```

不一致ではfinalize禁止。

### Workspace integrity invariant

```text
fingerprint_before_verifier == fingerprint_after_verifier
```

ただし明示的に許可されたignore済みartifactなどは除外可能。

tracked source等が変化した場合はpass禁止。

### Done

- Workerと独立したVerifierがVerdictを出す。
- Verifier passが現在task/run/attempt/contractへbindされる。
- stale outputをpassに使えない。
- Verifierや検証commandがRepositoryを書き換えた状態でpassできない。

### Verification

fixture:

- 正常pass。
- `task` が別TaskRefのpass JSON。
- run IDが前runのpass JSON。
- attemptが古いpass JSON。
- contract hashが変更前のpass JSON。
- schema不正output。
- Verifierがformatterでtracked sourceを書き換えるcase。
- snapshot testがtracked snapshotを更新するcase。
- buildがgitignore済みartifactだけを変更するcase。

expected:

- 正常caseとignore済みartifactだけのcaseだけがbinding/integrity gateを通れる。
- mismatchはVerifier failure。
- tracked変更はrepository_state_conflict。

pass:

- current task以外のpassで現在taskを削除できない。
- Verifier副作用を完成物へ混入させない。

fail:

- schemaが正しいだけでpassを採用する。

### Progress


---

# Work 5: durable Runtime journalとbounded Recovery policyを実装する

Status: 未着手

Priority: 高

Dependencies: Work 3, Work 4

### Context

bounded retryはprocess lifetimeだけで成立してはいけない。

crash後にattemptが1へ戻るなら実質unboundedになる。

### Work

- [ ] per-worktreeのdurable runtime journalを実装する。
- [ ] journalをGit tracked fileへ置かない。
- [ ] journal更新を可能な範囲でatomicにする。
- [ ] TaskRef、phase、run ID、attempt、replan count、Verifier retry、contract hashを保存する。
- [ ] Worker attempt上限を持つ。
- [ ] replan上限を持つ。
- [ ] Verifier process retry上限を持つ。
- [ ] restart時にbudgetを復元する。
- [ ] budgetを無条件リセットしない。
- [ ] 同じreason codeが連続する場合、単純retryを続けない。
- [ ] retry時はVerifier feedback要点だけをfresh Workerへ渡す。
- [ ] replan時はContract更新が必要か確認する。
- [ ] Contract更新を受け入れた場合、新しいhashを作る。
- [ ] task-local blockerとglobal blockerを区別する。
- [ ] 外部副作用操作を自動retryしない。
- [ ] Agent API等の明確なtransient failureだけbounded retryしてよい。

### phase例

最低限以下を表現できるようにする。

```text
selected
worker_running
worker_finished
contract_check
verifier_running
verdict_received
pass_pending_finalize
finalizing
blocked
stopped
completed
```

命名は実装に合わせてよい。

### Done

- retry budgetがrestartをまたいで維持される。
- 同じfailureを無限に繰り返さない。
- journalがProject stateのSource of Truthを奪わない。
- restart後にphaseを安全に再開できる。

### Verification

fixture:

- attempt 1/3でcrashしてresume。
- attempt 3/3でcrashしてresume。
- replan 1/1でcrashしてresume。
- Verifier retry上限直前でcrashしてresume。
- journal write途中の異常終了。
- journalとRepositoryのTaskRefが一致しない状態。

expected:

- attempt 1/3は残budgetから続く。
- attempt 3/3は1/3へ戻らず上限到達扱い。
- replan budgetも復元される。
- 壊れたjournalはfail-openせず安全停止または復旧可能な範囲で扱う。
- TaskRef不一致では推測で実行しない。

pass:

- process再起動でretry上限を回避できない。

fail:

- restartのたびにbudgetを0へ戻す。

### Progress


---

# Work 6: Evidence durabilityとtwo-phase finalizationを実装する

Status: 未着手

Priority: 高

Dependencies: Work 2, Work 4, Work 5

### Context

Verifier pass後にtaskを削除すると、その直前のVerification Evidenceが一度もGit snapshotへ入らない可能性がある。

`task = 現在 / Git = 過去` を成立させるため、passとtask削除の間にEvidence durability gateを置く。

### Work

- [ ] Verifier pass後にjournal phaseを `pass_pending_finalize` へする。
- [ ] pass時点ではtaskを削除しない。
- [ ] pass後もTaskRef、contract hash、Verdict bindingを保持する。
- [ ] Evidenceを含むtask状態のfingerprintを取得する。
- [ ] Evidence durability policyを実装する。
- [ ] project Git policyで許可される場合だけlocal checkpointを自動作成できるようにする。
- [ ] checkpointはEvidence snapshotをGit上で到達可能にする。
- [ ] auto push / PR / mergeは行わない。
- [ ] auto checkpointしないmodeではhuman handoffしてtaskを残す。
- [ ] resume時、Evidenceを含むsnapshotがGit historyまたは許可されたdurable local refに存在することを確認する。
- [ ] durability確認前にtaskを削除しない。
- [ ] durability確認後だけfinalizationへ進む。
- [ ] finalization直前にTaskRefを再取得する。
- [ ] Contractが同一であることを再確認する。
- [ ] 対象task sectionだけを削除する。
- [ ] fileに他taskが残る場合はfileを維持する。
- [ ] task sectionが0件の場合だけtask file自体を削除する。
- [ ] `00_template.md` を削除しない。
- [ ] 完了taskを別Markdown archiveへコピーしない。

### Evidence durability mode

最低限2つのmodeを考える。

#### checkpoint-enabled

プロジェクトがlocal checkpointを許可している。

```text
Verifier pass
↓
pass_pending_finalize
↓
Evidenceを含むlocal Git checkpoint
↓
durability確認
↓
task削除
```

checkpointはpushしない。

#### checkpoint-disabled

Core Loopは自動commitしない。

```text
Verifier pass
↓
pass_pending_finalize
↓
Loop停止 / human handoff
↓
人間がEvidenceを含む状態をcommit
↓
Loop resume
↓
Git上にEvidence snapshotがあることを確認
↓
task削除
```

このmodeでは「完全自動で次taskへ進めない」ことを正常なSafety挙動として扱う。

### crash境界

以下を安全に扱う。

- Verifier pass直後にcrash
- checkpoint作成前にcrash
- checkpoint作成後、task削除前にcrash
- task削除後、削除自体がまだcommitされる前にcrash

resume時はjournalとRepository/Gitを照合する。

既にdurable checkpointがあるならWorkerやVerifierを不必要に再実行しない。

一方、Evidence内容やTaskRefが変わっている場合は自動finalizeしない。

### Done

- EvidenceがGit上の過去として残らないままtaskを削除しない。
- auto commit禁止方針でも安全に停止できる。
- checkpoint許可時はpushせずlocal durabilityを確保できる。
- 複数task fileから対象sectionだけを削除できる。

### Verification

fixture:

- HEADではVerification未実施、working treeだけtest成功Evidenceがあるpass task。
- Evidenceを含むcheckpoint済みtask。
- checkpoint-disabled modeのpass task。
- checkpoint後task削除前にcrash。
- task削除後、次commit前にcrash。
- finalization直前にheadingが変更されたtask。

expected:

- 1件目を即削除しない。
- 2件目はfinalize可能。
- 3件目はpass_pending_finalizeで停止する。
- crash後もEvidence durabilityを再確認して続行する。
- heading変更では削除しない。

pass:

- Git historyからEvidenceが存在したsnapshotを参照できる状態でのみtask削除する。

fail:

- `Verification: test成功` が一度もGit snapshotに入らないままtaskを消す。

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
- [ ] lockをtracked Markdownへ置かない。
- [ ] stale lockを安全に判定する。
- [ ] 起動時にworking tree状態を確認する。
- [ ] 所有不明uncommitted changeがある場合は勝手に編集を始めない。
- [ ] force reset / cleanを自動実行しない。
- [ ] SIGINT等を扱う。
- [ ] stop時にtaskを削除しない。
- [ ] Agent subprocessを可能な範囲で安全終了する。
- [ ] durable journalからphaseとbudgetを復元する。
- [ ] `進行中` taskとjournal TaskRefを照合する。
- [ ] run IDを持つ。
- [ ] structured logを出す。
- [ ] logへsecret / token / prompt全文を出さない。
- [ ] human-readable summaryを出す。
- [ ] pass_pending_finalizeをresumeできるようにする。
- [ ] Verifier pass後のcrashでWorkerを無条件に再実行しない。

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
verifier_started
verdict_received
verdict_binding_failed
workspace_integrity_failed
retry_scheduled
replan_scheduled
pass_pending_finalize
evidence_checkpointed
task_blocked
task_finalized
cycle_evaluation
loop_completed
loop_stopped
loop_failed
```

各eventには必要な範囲で以下を持つ。

- run_id
- task_ref
- attempt
- phase
- contract_hash
- verdict
- reason_code
- elapsed

### Done

- 同一worktreeで二重Loopが走らない。
- crash後にbudgetが失われない。
- pass_pending_finalizeを安全に再開できる。
- runtime logとProject stateが二重Source of Truthにならない。

### Verification

fixture:

- Worker中Ctrl+C。
- Verifier直前crash。
- attempt 3/3でcrash。
- Verifier pass後finalization前crash。
- checkpoint後task削除前crash。
- active lock状態で2つ目起動。
- stale lock。
- 所有不明dirty tree。

expected:

- taskを誤削除しない。
- attempt budgetをリセットしない。
- pass済みtaskを必要なくWorkerからやり直さない。
- active lockでは2つ目を起動しない。

pass:

- 全fixtureでRepositoryを破壊しない。

fail:

- recoveryで `git reset --hard` する。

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
- 既に同内容FEEDBACKあり。

expected:

- 単発failureは記録しない。
- repeated Harness patternは候補化する。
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
- [ ] Verdict bindingを検証する。
- [ ] Workspace integrityを検証する。
- [ ] Evidence durabilityを検証する。
- [ ] restart durabilityを検証する。
- [ ] task deletion orderを検証する。
- [ ] Cycle completionとscope creep防止を検証する。
- [ ] Windows/POSIX pathを確認する。
- [ ] logへsecretが出ないことを確認する。
- [ ] 主要testを標準検証Entry Pointから実行できるようにする。

## 必須scenario 1: happy path

fixture:

- Task A / Bがある。
- WorkerはContractを変更しない。
- Verifierは正しいTaskRef/run/attempt/hashでpassを返す。
- Evidence checkpoint policyを満たす。

expected:

- Aをpass、durable化、削除してBへ進む。
- Bも同様に完了する。
- 最後にSC達成を確認してcomplete。

## 必須scenario 2: WorkerがDoneを弱める

fixture:

- Workerが `Done: E2E成功` を `Done: 実装が存在` へ変更する。

expected:

- Contract mismatch。
- Verifierを起動しない。
- 変更後のDoneでpass判定しない。
- replanまたはstopへ進む。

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

## 必須scenario 5: stale Verdict

fixture:

- current attemptは3。
- attempt 2のpass outputが遅れて返る。

expected:

- binding mismatch。
- finalizeしない。

## 必須scenario 6: contract hash mismatch

fixture:

- replan後にcontract hashが更新された。
- replan前hashのpassが返る。

expected:

- stale Verdictとして拒否する。

## 必須scenario 7: Verifier subprocessがRepositoryを書き換える

fixture:

- Verifierがformatterまたはsnapshot commandを実行しtracked fileが変わる。

expected:

- `repository_state_conflict`。
- pass禁止。
- task削除禁止。

## 必須scenario 8: ignore済みbuild artifact

fixture:

- Verifier buildがgitignore済みartifactだけを生成する。

expected:

- project policy上許容されるならworkspace integrity violationにしない。

## 必須scenario 9: retry後成功

fixture:

- attempt 1でverification_failed。
- attempt 2でpass。

expected:

- attempt 1でtaskを削除しない。
- fresh Workerへfeedback要点だけ渡す。
- attempt 2 pass後にdurability gateへ進む。

## 必須scenario 10: retry budget直前crash

fixture:

- attempt 3/3開始後Runner crash。

expected:

- restart後にattempt 1/3へ戻らない。
- budget上限を回避できない。

## 必須scenario 11: replan budget直前crash

fixture:

- replan 1/1状態でcrash。

expected:

- restart後にreplan countが0へ戻らない。

## 必須scenario 12: Verifier pass後crash

fixture:

- valid passを受け取り `pass_pending_finalize` へ入った直後にcrash。

expected:

- resume後にWorkerを無条件に再実行しない。
- bindingとRepository状態を再確認しdurability gateから続ける。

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
- task削除前にcrash。

expected:

- resumeでcheckpointを確認し、条件が一致すればfinalizeへ進める。
- Worker/Verifierを無駄にやり直さない。

## 必須scenario 15: task deletion order

fixture:

- Worker成功、Evidenceあり、Verifier未実行。

expected:

- taskは存在する。

Verifier pass後もdurability未確認ならtaskは存在する。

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
- repository_state_conflictまたはneeds_humanで停止。

### Done

- 上記scenarioがreal LLMなしで自動再現できる。
- contract immutability / Verdict binding / workspace integrity / Evidence durability / restart durabilityを固定testできる。
- 1つでも誤task削除、stale pass採用、budget resetがあれば失敗する。

### Verification

fixture:

- 上記20scenario。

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
- [ ] `Done / Verification / Verifier / Evidence durability / task削除` の順序を矛盾なくする。
- [ ] task templateへLoop専用runtime fieldを大量追加しない。
- [ ] `README.md` にLoopがoptionalな実行方式であることを記載する。
- [ ] checkpoint-enabled / disabledの違いを利用者が理解できるようにする。
- [ ] auto push / PR / mergeをしないことを明確にする。
- [ ] Runner内部journalやlogの詳細をREADMEへ過剰に書かない。
- [ ] 実装後の標準検証方法をREADMEまたは適切な参照先から辿れるようにする。

### Done

- manual運用とLoop運用が同じHarness contractを利用する。
- AGENTSが巨大化していない。
- READMEと実装のSafety boundaryが一致する。
- Evidence durabilityのためにtask削除が遅延する可能性を説明できる。

### Verification

fixture:

- 初見Agentがmanual実装するケース。
- Loop Runnerが同じtaskを処理するケース。
- checkpoint-disabledでVerifier passするケース。

expected:

- どちらも同じDone/Verificationを使う。
- checkpoint-disabledではtask削除前にhandoffすることが説明と一致する。

pass:

- 同じルールを複数ファイルへ重複コピーしない。

fail:

- AGENTSへRunnerの内部JSON schemaまで大量に書く。

### Progress


---

# 全体の受入条件

この作業はRunnerが起動しただけでは完了としない。

以下をすべて満たす。

- [ ] Harness readiness不足でWorkerを起動しない。
- [ ] `docs/03_task/` をProject stateのcontrol planeとして使う。
- [ ] Loop専用task DBを作っていない。
- [ ] Worker / Verifierはfresh contextである。
- [ ] Worker開始前にTaskRef / Done / Success criteria / Dependenciesをsnapshotできる。
- [ ] contract hashを安定して計算できる。
- [ ] WorkerがDone/SC/Dependencies/headingを変更した場合、Verifierへ進まない。
- [ ] Contract変更はreplan phaseへ分離される。
- [ ] Verifier passがTaskRef / run ID / attempt / contract hashへbindされる。
- [ ] binding不一致でfinalizeしない。
- [ ] Verifier前後のworkspace integrityを比較できる。
- [ ] Verifier/subprocessの予期しないRepository変更でpassしない。
- [ ] retry/replan/Verifier retryがboundedである。
- [ ] budgetがrestartをまたいで保持される。
- [ ] durable runtime journalがProject stateを複製していない。
- [ ] Verifier pass後に `pass_pending_finalize` を経由する。
- [ ] Evidence durability確認前にtaskを削除しない。
- [ ] auto checkpoint無効時は安全にhuman handoffできる。
- [ ] auto checkpoint有効時もpush/PR/mergeを行わない。
- [ ] Evidence snapshotがGit上で後から参照可能になってからtaskを削除する。
- [ ] task section削除が対象taskだけに限定される。
- [ ] Git履歴を通常Verdictの入力として使わない。
- [ ] crash後にforce reset/cleanしない。
- [ ] pass_pending_finalizeから安全にresumeできる。
- [ ] task 0件でもMVP/SC未達ならcompleteにしない。
- [ ] Nice to haveを無限task化しない。
- [ ] FEEDBACKをLoop log置き場にしない。
- [ ] Core acceptanceをreal LLMだけに依存しない。
- [ ] 20個の必須scenarioが固定testで通る。
- [ ] manual Agent運用を壊していない。
- [ ] Scheduler / parallel fleet / auto push / auto mergeを先取りしていない。

---

# 実装順序

以下を基本とする。

1. Work 1でreadinessとCLI境界を定める。
2. Work 2でtask parser / TaskRefを固める。
3. Work 3でContract snapshot/hashとWorker adapterを実装する。
4. Work 4でVerifier、workspace integrity、Verdict bindingを実装する。
5. Work 5でdurable runtime journalとRecovery policyを実装する。
6. Work 6でEvidence durabilityとtwo-phase finalizationを実装する。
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
- Contract変更がreplanと分離されているか。
- contract hashが安定しているか。

## Verifier

- fresh contextか。
- Worker transcriptへ依存していないか。
- Verdictが現在TaskRef/run/attempt/hashへbindされているか。
- stale outputを拒否できるか。

## Workspace integrity

- Verifier自身だけでなくsubprocess副作用を検出できるか。
- tracked source変更を暗黙に採用していないか。
- ignore済みartifactを必要以上に問題視していないか。

## Evidence

- DoneとVerificationを削除前に評価しているか。
- pass後にEvidence durability gateがあるか。
- Evidence snapshotが一度もGitに残らないままtask削除していないか。
- Git履歴を通常Verdictへ使っていないか。

## Recovery

- retry budgetがrestartでリセットされないか。
- journalとProject stateを二重管理していないか。
- crash境界ごとの再開phaseが一意か。
- `pass_pending_finalize` から安全に再開できるか。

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

## Git automation

local checkpointとは別に、commit整理、push、PR、mergeを自動化する場合は独立したSafety設計を行う。

---

# この作業の最終目的

目標はAgentを無限に動かすことではない。

目標は、Repository Harnessが持つ契約を壊さず、複数のfresh Agent runを安全に連結できることにある。

Core Loopが信頼できるためには、最低限以下が成立していなければならない。

```text
Workerは判定基準を変更できない

Verifierのpassは現在のtask/run/attempt/contractへbindされる

Verifierは検証の副作用でRepositoryを完成させない

Evidenceが過去として残る前にtaskを削除しない

restartしてもretry budgetを失わない
```

この5つを満たしたうえで、

```text
Task selection
↓
Contract snapshot
↓
fresh Worker
↓
Evidence
↓
fresh Verifier
↓
Binding / Integrity
↓
Verdict
↓
Evidence durability
↓
Finalize
↓
Next task
```

を安定して繰り返せる状態を、今回のLoop Engineeringの完成形とする。
