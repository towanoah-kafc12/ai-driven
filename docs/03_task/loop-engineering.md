# Loop Engineering実装

## この作業の位置付け

このリポジトリでは、Coding Agentへ毎回人間が細かく指示する運用から、Repository自身が作業状態、検証方法、停止条件を持ち、Agentが複数runにまたがって仕事を進められる運用へ段階的に移行している。

先行するHarness Engineeringでは、まず1回のAgent runを安定させることを目的としている。

具体的には、以下の状態を作る。

- `AGENTS.md` を入口としたContext routing
- `docs/00_base/00_idea.md` のMVP、非目標、成功条件
- `docs/00_base/01_implementation.md` の実装方針、標準検証、Repository map、必要能力
- `docs/03_task/` の現在作業状態
- `Done` を受入条件、`Verification` をEvidenceとする完了契約
- 機械検証できる制約をLint、Test、Buildなどへ接続する仕組み
- 不可逆操作、外部環境変更、secret変更、仕様判断などで停止するSafety boundary
- `Verification → 必要ならVerifier → 完了判定 → task削除` の順序
- FEEDBACKをHarness改善候補のtriage inboxとして扱う運用

Loop Engineeringは、このHarnessを置き換えるものではない。

Harnessが定義した契約を、外側のRunnerが繰り返し利用することで、人間が毎回Agentを起動し、次に何をするか指示し、検証結果を確認し、再実行する部分を自動化する。

この作業で作るLoopは、まず以下の直列Outer Loopを完成させる。

```mermaid
flowchart TD
    A[Readiness確認] --> B[次taskを選択]
    B --> C[Workerをfresh contextで実行]
    C --> D[標準検証とEvidence更新]
    D --> E[Verifierをfresh contextで実行]
    E --> F{Verdict}
    F -->|pass| G[taskを削除]
    G --> H{次taskあり}
    H -->|あり| B
    H -->|なし| I[MVPと成功条件を最終確認]
    I --> J{満たしている}
    J -->|Yes| K[Loop完了]
    J -->|No| L[task追加またはopen化]
    L --> B
    F -->|retry| C
    F -->|replan| M[方針を見直す]
    M --> C
    F -->|block task| N[taskをブロック]
    N --> H
    F -->|stop loop| O[安全に停止]
```

最初から並列Agent fleetや常駐Schedulerを作らない。

まず、1つのRepositoryで1つのtaskを順番に処理するLoopを、停止可能、再開可能、検証可能な形で完成させる。

このファイル自体に全体用の `Status`、`Priority`、`Dependencies`、`Success criteria` は持たせない。

Work 1以降をそれぞれtaskとして扱い、各Workの `Status`、`Work`、`Progress` を現在状態のSource of Truthとする。

## Harness側との依存関係

このLoopは、先行する `harness-engineering.md` というファイル自体へ実行時依存しない。

Harness側のtaskは完了後に削除される可能性があるため、Loopの開始条件を「特定ファイルが存在すること」にはしない。

代わりに、Loopを実行する前にHarness readinessを確認する。

最低限、以下を満たしている必要がある。

- Agentが読むべき入口とSource of Truthが明確である。
- taskの `Status`、`Work`、`Progress` が現在状態として使える。
- `Done` と `Verification` の責務が分かれている。
- task完了前に実施する標準検証が分かる。
- 必要なAgent能力と不足時の扱いが分かる。
- 自律実行してよい範囲と停止条件が分かる。
- Verification Evidenceをtask削除前に評価できる。
- task削除後のGit履歴を通常Verdictの入力にしない。

この条件を満たさない場合、Loop RunnerはWorkerを起動しない。

不足を自動的に推測して実行を続けるのではなく、Harness側のtaskまたはopenへ戻す。

## 今回作るLoopの定義

今回のLoopは、常駐サービスではなく、ユーザが明示的に起動するon-demand runnerを基本とする。

起動後は、停止条件に当たるか、対象taskがなくなるまで複数のAgent runを自動的に継続する。

最初の完成形は以下とする。

1. RepositoryとHarnessのreadinessを確認する。
2. 実行可能なtaskから1件を選ぶ。
3. taskを `進行中` にする。
4. fresh contextのWorkerを起動する。
5. Workerが実装、検証、task更新を行う。
6. Worker終了後、fresh contextのVerifierを起動する。
7. Verifierが `Done` と `Verification`、実際のRepository状態を確認する。
8. Verifierが機械可読なVerdictを返す。
9. passならtaskを削除する。
10. retryなら同じtaskをfresh Workerで再実行する。
11. replanなら方針を見直してからfresh Workerを実行する。
12. task固有のblockならtaskをブロックし、他に実行可能なtaskがあれば続ける。
13. Repository全体に関わる問題、安全上の問題、ユーザ判断が必要な場合はLoop全体を停止する。
14. taskがなくなったら、MVPと成功条件を満たしているか最終評価する。
15. 満たしていれば完了する。明確な不足があれば既存スコープ内のtaskを作る。方針が決められない場合はopenにして停止する。

## 今回やらないこと

以下は今回のCore Loopの対象外とする。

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

worktreeは将来の並列化では重要になるが、Core Loopを成立させるための必須条件にはしない。

まず直列Loopを安定させる。

## 設計原則

### 1. docs/03_taskをcontrol planeとして使う

このRepositoryにはすでにtask管理がある。

Loop用に別のqueueや独自TODOデータベースを作らない。

以下をそのまま利用する。

- `Status`
- `Priority`
- `Dependencies`
- `Success criteria`
- `Work`
- `Done`
- `Verification`
- `Progress`

Loop Runnerはtaskの外側からこの状態を読み、実行を調整する。

### 2. PolicyとCoordinationを分ける

開発上のルールはRepository側に置く。

例えば以下はPolicyである。

- 何を読むか
- 何を実装するか
- 何をもってDoneとするか
- どの検証が必要か
- どの操作を自律実行してよいか
- どこで停止するか
- taskをどの順番で選ぶか

これらは `AGENTS.md`、`docs/00_base/`、`docs/03_task/00_template.md` などのRepository HarnessをSource of Truthとする。

Loop Runner側の責務はCoordinationに寄せる。

- Agent processを起動する
- timeoutを管理する
- fresh contextを保証する
- retry回数を管理する
- VerifierのVerdictを受け取る
- task削除前後の順序を守る
- Loopを停止または継続する
- 実行状態を観測可能にする

Runnerへプロジェクト固有の実装ルールを大量に埋め込まない。

### 3. 会話をMemoryにしない

WorkerとVerifierはrunごとにfresh contextで起動する。

前のAgent conversationを次runのMemoryとして使わない。

引き継ぐべき情報はRepositoryへ残す。

- 現在のtask状態は `Status`、`Work`、`Progress`
- 完了条件は `Done`
- 検証Evidenceは `Verification`
- 実装方針は `01_implementation.md`
- 長期的な判断はdecision
- 未確定事項はopen

retry時にVerifier feedbackを渡す場合も、必要な要点だけを渡す。

Worker transcript全体を次のWorkerへ流さない。

### 4. Workerに自己承認させない

Workerは実装し、必要な検証を行い、taskを更新する。

Workerは現在taskを削除してはいけない。

Worker自身の「完了した」という主張はVerdictではない。

task削除は独立したVerifierがpassを返した後に行う。

### 5. VerifierはWorkerから独立させる

最低条件はfresh contextである。

同じmodelを使ってもよいが、同じconversationを継続してVerifierにしない。

可能であればVerifierはsource codeを編集できない設定にする。

ただしTest、Build、Lintなどの検証に必要なcommand実行は許可してよい。

VerifierはWorkerの会話履歴ではなく、Repository、taskの `Done` と `Verification`、必要な検証結果を見て判断する。

### 6. Autonomyは必ずboundedにする

Loopは `while true` を無条件に回す仕組みにしない。

最低限、以下を制限できるようにする。

- 1taskあたりのWorker attempt数
- replan回数
- Verifier異常時の再試行数
- 1Agent runのtimeout
- 1回のLoop起動で処理する最大task数

CLIやAgent側がtokenまたはcost上限を扱える場合は、それも利用できる設計にしてよい。

### 7. 同じ失敗を高速に繰り返さない

Verification failureが起きたら、ただ同じpromptを再送しない。

失敗を分類し、retry、replan、block、stopを使い分ける。

特に同じ失敗が繰り返される場合はretryを続けず、replanまたは停止へ切り替える。

### 8. Project stateとRuntime stateを混ぜない

Project stateのSource of TruthはRepositoryにある。

一方、以下はLoop processの一時的なRuntime stateである。

- run ID
- process ID
- 開始時刻
- elapsed time
- 現在のattempt番号
- timeout timer
- subprocessの終了code

これらをtask Markdownへ大量に保存しない。

再起動対応などでRuntime stateの永続化が必要になった場合も、Project stateと同じ情報を二重保存しない。

### 9. Git履歴を通常Verdictの入力にしない

Verifierはtaskが存在している間にVerdictを出す。

基本順序は固定する。

```text
Worker
↓
Verification Evidence更新
↓
Verifier
↓
Verdict
↓
passの場合のみtask削除
```

削除後にGit履歴から `Verification` を復元して通常判定する設計にはしない。

Git履歴は完了後の監査や例外的な調査に使う。

### 10. 直列で正しく動いてから並列化する

最初からworktreeと並列Agentを実装しない。

直列Loopで以下が安定してから検討する。

- task選択
- Worker実行
- Evidence
- Verifier
- retry / replan
- block / stop
- task削除
- restart recovery

並列化するとtask依存、Git競合、workspace cleanup、複数Verifier、merge順序など別の問題が増えるため、Core Loopと分ける。

### 11. Loop自身の失敗もHarness feedbackにする

Agentの失敗だけでなく、Loop Runnerが繰り返し止まる場合もHarness改善候補になり得る。

例:

- task形式が曖昧で選択できない
- 標準検証が定義されていない
- GUI確認能力がない
- 同じ依存関係を毎回解釈できない
- Verifierが同じEvidence不足を繰り返し指摘する

このような問題は既存のFEEDBACK triageへ接続する。

Loop専用の別課題箱は作らない。

---

# Work 1: Loop readinessと実行境界を定義する

Status: 未着手

Priority: 高

Dependencies: Harness readinessを満たしていること

### Context

Outer Loopを実装しても、起動前にRepositoryが自動実行可能な状態か判定できなければ安全に使えない。

特に、Harness側のtaskが完了するとそのtaskファイル自体が削除される可能性があるため、「harness-engineering.mdが存在するか」をreadiness判定に使わない。

実際に必要な契約が存在するかを確認する。

また、このRepositoryは特定の言語やAgent製品へ固定しないため、Loop Runnerの実装runtimeも理由なく特定project技術へ依存させない。

### Work

- [ ] Loop起動前のreadiness gateを定義する。
- [ ] readiness gateで最低限、task運用、Done、Verification、標準検証、必要能力、Safety boundaryを確認する。
- [ ] 必須契約が不足している場合、Workerを1回も起動せずに終了する。
- [ ] `--dry-run` 相当のmodeを用意し、Agentを起動せずにreadinessと次task候補を確認できるようにする。
- [ ] Runnerの実装runtimeを決める。
- [ ] Windows、macOS、Linuxでの利用を意識し、bash専用実装を標準にしない。
- [ ] 外部依存を増やさずに実装できるなら標準libraryを優先する。
- [ ] Python 3標準libraryは有力な第一候補としてよいが、Repository全体へ不要なPython依存を課すこととのトレードオフを確認して決定する。
- [ ] Runner codeが複数fileになるなら、既存source codeと混ざらないtooling用directoryへまとめる。
- [ ] 1fileで十分なら将来を予測してpackage構造を増やさない。
- [ ] LoopのCLI entry pointを1つにする。
- [ ] core runnerと特定Agent向け起動方法を分離できる構造にする。
- [ ] runtime configが必要な場合、Markdownの説明とmachine configへ同じ値を二重保存しない。
- [ ] default値を小さく安全側に置く。

### Readiness gateの最低要件

起動時に少なくとも以下を確認できること。

```text
Repository:
- Git Repositoryとして認識できる
- task directoryへアクセスできる
- 同じworktreeで別Loopが実行中ではない

Harness:
- AGENTS.mdへ到達できる
- implementation policyへ到達できる
- 標準検証またはtask固有の検証方法を判断できる
- Safety boundaryがある

Task:
- task形式を解釈できる
- Doneがある
- Verificationを扱える

Agent:
- Workerを起動する手段が利用可能
- Verifierをfresh contextで起動する手段が利用可能
```

### CLIの最低限の操作

具体的なoption名は実装runtimeに合わせてよいが、以下の操作を可能にする。

- readinessだけ確認する
- 次taskだけ表示する
- 1taskだけ処理する
- 複数taskをLoopする
- 最大task数を制限する
- attempt上限を指定またはdefault利用する
- timeoutを指定またはdefault利用する

常駐modeは不要。

### Done

- Harness未整備のRepositoryではAgentを起動しない。
- Loopの実行境界が明確である。
- 特定projectの言語やframeworkへRunnerが不要に結合していない。
- Agent固有処理をcore coordinationから分離できる。
- dry-runで実行前の判断を確認できる。

### Verification

fixture:

- Harness readinessをすべて満たすRepository。
- 標準検証が定義されていないRepository。
- taskにDoneがないRepository。
- Worker commandが利用できない環境。
- 同一RepositoryですでにLoopが実行中の状態。

expected:

- 1件目だけがWorker起動可能になる。
- 2〜5件目ではWorkerを起動しない。
- 何が不足しているか人間が読める理由を返す。
- dry-runではどのfixtureでもAgent processを起動しない。

pass:

- readiness不足時のAgent起動回数が0である。
- 同じfixtureから判定が再現できる。

fail:

- readiness不足をAgent自身に推測させて実行を開始する。
- dry-runなのにAgentを起動する。
- Agent製品固有の設定がcore runner全体へ散らばる。

### Progress


---

# Work 2: task discoveryと選択を機械的に扱えるようにする

Status: 未着手

Priority: 高

Dependencies: Work 1

### Context

現在のtask運用には、すでに選択順がある。

1. `進行中` のtaskを継続する。
2. 依存関係が解消済みのtaskを選ぶ。
3. Priorityが高いtaskを優先する。
4. 成功条件への寄与が大きいtaskを優先する。
5. 同じ場合は記載順で進める。

Loop Runnerはこの運用を無視して独自queueを作らない。

一方で、taskは1file1taskではなく、1file内に複数taskが存在できる。

`harness-engineering.md` やこのファイルのように、通常の `## <task名>` とは異なるheading levelを使うtaskも存在し得る。

そのため、固定line番号や「必ずH2」という前提でtaskを扱わない。

### Work

- [ ] `docs/03_task/00_template.md` を除外してtask候補を探索する。
- [ ] heading直下にtask metadataがあるsectionをtaskとして識別できるようにする。
- [ ] heading levelをH2だけに固定しない。
- [ ] taskの識別子として、最低限 `relative path + exact heading` を使う。
- [ ] 同じfile内で同一headingのtaskが複数ある場合はambiguousとして停止する。
- [ ] task実行中にheadingが変わった場合は同一taskと推測して削除せず、再解決する。
- [ ] `Status`、`Priority`、`Dependencies`、`Success criteria`、`Done`、`Verification`、`Progress` を必要な範囲で取得する。
- [ ] `ブロック` のtaskは通常のWorker対象にしない。
- [ ] `進行中` taskがある場合は新しい未着手taskより優先する。
- [ ] 明示的なtask依存は解決状況を確認する。
- [ ] 自然言語の外部条件など、機械的に解決できないDependenciesを勝手に解消済みと判断しない。
- [ ] Priorityと記載順を安定して扱う。
- [ ] 成功条件への寄与の比較が機械的に一意でない場合、独自の複雑なscoreを作らない。
- [ ] 必要なら小さなSelector Agentをfresh contextで使う案を検討できるが、単純なtask選択までLLM依存にしない。
- [ ] `--task` 相当で特定taskを指定できる場合も、blockやSafety boundaryを無視して強制実行しない。
- [ ] 選択結果をdry-runで説明できるようにする。

### TaskRef

内部では、例えば以下のようなtask referenceを扱えるようにする。

```text
docs/03_task/auth.md#トークン更新を実装する
```

専用IDを追加しなくても安全に扱えるなら、task templateへ新しい必須項目を増やさない。

将来heading変更や大規模task数で問題が出た場合にのみstable IDを検討する。

### task sectionの削除境界

後続のfinalizationでtaskを削除するため、section境界を正しく取得できる必要がある。

Markdown上では、現在taskのheadingから、次に現れる同levelまたは上位levelのheading直前までをそのsectionとして扱う方式を基本候補とする。

ただし実際のtemplateとfixtureで安全性を確認してから採用する。

### Done

- 1fileに複数taskがあっても1taskずつ選択できる。
- heading levelに不要に依存しない。
- task選択順が既存運用と矛盾しない。
- ambiguousなtaskを推測で処理しない。
- task削除に必要なsection境界を安全に特定できる。

### Verification

fixture:

- 1fileに未着手taskが3件あり、Priorityが高 / 中 / 低の順に異なる。
- `進行中` の中Priority taskと、未着手の高Priority taskが同時にある。
- 先行taskが残っているDependencies付きtask。
- 外部条件を自然言語で書いたDependencies付きtask。
- H1 headingのtaskとH2 headingのtaskが別fileに存在する。
- 同じfile内に同名headingが2件ある。

expected:

- Priority比較では高が選ばれる。
- 進行中taskが未着手高Priorityより先に選ばれる。
- 未解消Dependenciesのtaskは選ばれない。
- 外部条件を勝手に解消済みとしない。
- H1/H2のどちらもtaskとして解釈できる。
- 同名headingはambiguousとして自動実行しない。

pass:

- 全fixtureで選択または停止理由が一意に再現できる。
- TaskRefから元sectionを再取得できる。

fail:

- 1file1taskを前提にする。
- H2以外を無条件で無視する。
- DependenciesをLLMの推測だけで解消する。
- 同名taskの片方を適当に選ぶ。

### Progress


---

# Work 3: fresh Worker runを起動するAgent Runnerを作る

Status: 未着手

Priority: 高

Dependencies: Work 1, Work 2

### Context

Loop Engineeringの中心は、人間の代わりにAgentを繰り返しpromptすることである。

ただし、人間が毎回長いpromptを組み立てていた運用を、そのまま巨大な自動promptへ置き換えない。

Repository HarnessがすでにContext routingを持つため、Workerへの初期promptは役割と対象taskを明確にする程度に抑える。

詳細なRepository知識はAgent自身が `AGENTS.md` から辿る。

### Work

- [ ] Agent processをfresh contextで起動するRunner interfaceを作る。
- [ ] Agent製品固有のcommand、flag、prompt渡し方をadapter層へ隔離する。
- [ ] core runnerに `claude`、`codex`、`kiro` 固有処理を散らさない。
- [ ] 最初から全Agent製品へ対応しようとしない。
- [ ] 実際に利用できる1つのAgent adapterでend-to-endを成立させる。
- [ ] 2つ目以降のadapterはcore interfaceが十分であることを確認してから追加する。
- [ ] unit/integration testではreal LLMを呼ばず、fake runnerを使えるようにする。
- [ ] Worker promptに対象taskのTaskRefを含める。
- [ ] Workerへ `AGENTS.md` と関連Source of Truthを自分で読むよう指示する。
- [ ] Workerへ現在task以外へ不要にscopeを広げないよう指示する。
- [ ] Workerへ必要な標準検証を実行するよう指示する。
- [ ] Workerへ `Work`、`Verification`、`Progress` を現在状態へ更新するよう指示する。
- [ ] Workerへ現在taskを削除しないよう明示する。
- [ ] Workerへpush、merge、deployなど依頼されていない外部副作用を実行させない。
- [ ] Agent processのexit codeを取得する。
- [ ] stdout / stderrを扱えるようにする。
- [ ] timeout時にprocessを終了できるようにする。
- [ ] Windowsを含め、子processが残り続けない終了方法を確認する。
- [ ] secretsをlogへ展開しない。

### Worker promptの責務

Worker promptへプロジェクトルールを複製しない。

最低限、以下の意味を持てばよい。

```text
Role: Worker
Target: <TaskRef>

AGENTS.mdを入口に必要なContextを確認する。
対象taskだけを進める。
Harnessで定義された検証を行う。
現在状態をtaskへ更新する。
現在taskは削除しない。
Safety boundaryに当たったら作業を止め、理由をProgressへ残す。
```

retry時は、Verifierからのfeedback要点を追加してよい。

Workerの過去conversation全文は渡さない。

### Workerが終了したとき

process exit 0だけでtask完了とは判断しない。

Worker終了後は必ずRepositoryを再読込し、taskが存在していること、Verificationの状態、working treeの状態を確認してVerifierへ進む。

Workerがtaskを勝手に削除した場合はpass扱いにしない。

Harness contract違反として停止またはtask復旧を検討する。

### Done

- fresh contextのWorkerを繰り返し起動できる。
- core runnerが特定Agent CLIへ密結合していない。
- Workerがtask削除を担当しない。
- process異常とtask完了を区別できる。
- fake runnerでLoopの主要testを実行できる。

### Verification

fixture:

- 正常終了し、taskとVerificationを更新するfake Worker。
- exit 1で終了するfake Worker。
- timeoutするfake Worker。
- taskを誤って削除するfake Worker。
- stdoutへ大量のtextを出すfake Worker。

expected:

- 正常終了だけがVerifier段階へ進む。
- exit 1とtimeoutはfailure policyへ渡る。
- task削除は完了扱いにならない。
- 大量outputをtask Markdownへ自動転記しない。

pass:

- Worker processの成功とtaskの成功を別状態として扱える。
- timeout後にorphan processが残らない。

fail:

- exit 0だけでtaskを削除する。
- Worker conversationを次WorkerのMemoryとして使う。
- real LLMなしではtestできない構造にする。

### Progress


---

# Work 4: 独立Verifierと機械可読Verdictを実装する

Status: 未着手

Priority: 高

Dependencies: Work 3

### Context

現在のHarnessでは、`Done` が受入条件、`Verification` がEvidenceである。

Loopでは、このEvidenceをtask削除前に独立して評価する必要がある。

VerifierはWorkerと同じconversationを続けず、fresh contextで起動する。

Workerが「できた」と書いた内容をそのまま信用するのではなく、必要な範囲で実際のRepository状態と検証結果を確認する。

### Work

- [ ] Verifier用のAgent runをWorkerと別process / fresh contextで起動する。
- [ ] Verifier adapterはWorkerと同じAgent CLIを再利用できる設計にする。
- [ ] WorkerとVerifierで別modelやprofileを指定できる余地を残してよいが、必須にはしない。
- [ ] VerifierへWorker transcriptを渡さない。
- [ ] VerifierへTaskRef、Repository、Done、Verificationを確認させる。
- [ ] 必要な標準検証をVerifier自身が再実行できるようにする。
- [ ] すべてのtestを毎回二重実行する必要はない。高価な検証はEvidenceとproject policyを見て判断できるようにする。
- [ ] Verifierは原則source codeを編集しない。
- [ ] Agent製品がpermissionを分けられるならVerifierのedit権限を狭める。
- [ ] Verifierの最終出力を機械可読なschemaへ固定する。
- [ ] schema validationに失敗したoutputをpass扱いしない。
- [ ] Verifier process自体のfailureと「taskが不合格」というVerdictを区別する。
- [ ] pass以外ではtaskを削除しない。

### Verdict schema

具体的なserialize形式はJSONを第一候補とする。

最低限、以下を表現する。

```json
{
  "schema_version": 1,
  "task": "docs/03_task/auth.md#トークン更新を実装する",
  "verdict": "pass",
  "reason_code": "done_satisfied",
  "summary": "Doneと必須Verificationを満たしている",
  "evidence": [
    "標準test成功",
    "対象E2E成功"
  ],
  "next_action": "finalize"
}
```

`verdict` は少なくとも以下を扱う。

- `pass`
- `retry`
- `replan`
- `block_task`
- `stop_loop`

### verdictの意味

#### pass

`Done` を満たし、必要なVerification Evidenceがある。

task削除へ進める。

#### retry

基本方針は妥当だが、局所的な修正または検証不足がある。

fresh Workerへfeedback要点を渡して再実行する。

#### replan

実装方針、前提、taskのWork分解を見直す必要がある。

同じ修正を繰り返さず、一度方針を再検討してからWorkerを実行する。

#### block_task

現在task固有の未解決依存、ユーザ判断、必要能力不足などがあり、自動的に進められない。

taskを `ブロック` にして、他の独立taskがあればLoopを継続できる。

#### stop_loop

Repository全体のSafety問題、Harness破損、working tree不整合などがあり、他taskを続けることも危険である。

Loop全体を停止する。

### reason_code

reason_codeを無制限な自由文だけにしない。

最低限、以下の分類を検討する。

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

必要になってから追加する。

### Done

- Workerと独立したVerifierがtask削除前にVerdictを出す。
- Verdictをprogram側でvalidationできる。
- pass以外でtaskが削除されない。
- Verifier異常とtask不合格を区別できる。
- Workerの自己申告だけでpassにならない。

### Verification

fixture:

- Doneを満たし、標準test成功Evidenceがあるtask。
- 実装済みだが必須testが未実施のtask。
- test失敗Evidenceがあるtask。
- 実装方針自体が要件とずれているtask。
- 外部dependency待ちのtask。
- Verifierが壊れたJSONを返すケース。

expected:

- 1件目はpass。
- 2件目はretryまたはblockでありpassではない。
- 3件目はretry。
- 4件目はreplan。
- 5件目はblock_task。
- 6件目はVerifier failureでありpassではない。

pass:

- 全fixtureでtask削除可否が一意になる。
- invalid schemaからpassへfall backしない。

fail:

- VerifierがWorkerの「完了」という文章だけを見てpassする。
- Verifier失敗時にfail-openする。
- Verifierがsource codeを勝手に修正してからpassする。

### Progress


---

# Work 5: retry / replan / block / stopのRecovery policyを実装する

Status: 未着手

Priority: 高

Dependencies: Work 4

### Context

Loopの価値は複数runを自動継続できることだが、単純な無限retryはLoop Engineeringではない。

同じHarness failureや設計ミスを高速に繰り返すだけになる。

failureの種類に応じて、再実行、方針見直し、task block、Loop停止を分ける。

### Work

- [ ] Worker process failureとVerifier Verdictを別のfailure categoryとして扱う。
- [ ] 1taskあたりのattempt上限を持つ。
- [ ] replan回数に上限を持つ。
- [ ] Verifier process異常の再試行にも上限を持つ。
- [ ] defaultは小さく保守的にする。
- [ ] 参考defaultとしてWorker attempt 3回、replan 1回程度から開始し、実運用で調整する。
- [ ] 同じreason_codeまたは実質同じ失敗が連続した場合、retryを続けない。
- [ ] retry時はVerifier summaryとnext_actionの必要な要点だけを次Workerへ渡す。
- [ ] replan時はfresh contextで実装方針を再確認し、必要ならtaskのWork / Progressを現在状態へ更新する。
- [ ] replan Agentを別roleにするか、Workerをreplan modeで起動するかは実装を簡潔にできる方を選ぶ。
- [ ] replan中はsource code編集より先に方針確認を行う。
- [ ] task固有のblockでは `Status: ブロック` とProgressを更新する。
- [ ] block理由が方針未確定なら既存open運用へ接続する。
- [ ] Harness改善で解決すべき問題ならFEEDBACK triageへ接続する。
- [ ] Repository全体のSafety問題ではstop_loopする。
- [ ] 外部副作用を伴う操作を自動retryしない。
- [ ] networkやAgent APIの一時エラーなど明確なtransient failureだけ、必要なら短いbackoffを入れる。
- [ ] code/test failureに機械的なexponential backoffを使わない。
- [ ] attempt上限到達後にtaskを削除しない。

### failure分類

最低限、以下を区別する。

| 種類 | 基本動作 |
| --- | --- |
| Agent process一時失敗 | bounded retry |
| 局所的な実装不備 | retry |
| Verification不足 | retry |
| 方針や前提の誤り | replan |
| task固有dependency | block_task |
| 必要Tool / Skill不足 | block_taskまたはstop_loop |
| ユーザ判断が必要 | block_taskまたはstop_loop |
| 不可逆操作が必要 | stop_loop |
| Harness契約が壊れている | stop_loop + feedback候補 |
| Repository state不整合 | stop_loop |

### task-localとglobalを分ける

1taskがblockしただけで、独立した他taskまで必ず止める必要はない。

例えば外部API仕様の確認待ちでauth taskがblockしていても、独立したUI taskが実行可能ならLoopを続けられる。

一方、標準検証が壊れている、Repositoryが不整合、Safety boundaryが判定不能などの問題はglobal blockerとしてLoop全体を止める。

### Done

- retryが無限に続かない。
- 同じ失敗を繰り返したらreplanまたは停止へ進む。
- task-local blockerとglobal blockerを区別できる。
- attempt上限後にEvidenceなしで完了扱いしない。
- failureが既存のopen / FEEDBACK運用へ自然に接続する。

### Verification

fixture:

- 1回目のtest failure後、2回目で成功するtask。
- 同じverification_failedを3回繰り返すtask。
- Verifierがapproach_mismatchを返すtask。
- 外部仕様確認待ちのtaskと、独立した別taskがあるRepository。
- 標準検証command自体が壊れているRepository。
- 外部Deploy処理が失敗したケース。

expected:

- 1件目はretry後passへ進める。
- 2件目は無限retryせずreplanまたはblock/stopする。
- 3件目は単純retryではなくreplanする。
- 4件目は対象taskをblockし、独立taskを継続できる。
- 5件目はglobal blockerとしてLoopを止める。
- 6件目は自動で何度もDeployを再試行しない。

pass:

- 全fixtureがboundedなrun数で終了する。
- stop後にtask状態が失われない。

fail:

- `while true` で成功するまで無限に回す。
- 同じfailureをfeedbackなしで再実行する。
- global Harness failureをtask-local failureとして無視する。

### Progress


---

# Work 6: pass後のfinalizationと次taskへの遷移を実装する

Status: 未着手

Priority: 高

Dependencies: Work 2, Work 4, Work 5

### Context

現在のtask運用では、完了taskを削除し、file内のtaskがすべて完了したらfile自体も削除する。

この方針をLoopでも維持する。

ただし、削除前にVerifierのpassが必要である。

また、task fileは複数taskを含められるため、file全体を誤って削除しないようにする。

### Work

- [ ] Verifier pass後だけfinalizationを実行する。
- [ ] finalization直前にTaskRefからtaskを再取得する。
- [ ] Worker実行前に選択したtaskと同じtaskであることを確認する。
- [ ] headingが変わった、taskが消えた、section境界が曖昧などの場合は削除せず停止する。
- [ ] 対象task sectionだけを削除する。
- [ ] fileに他taskが残る場合はfileを維持する。
- [ ] taskが1件も残らない場合だけtask file自体を削除する。
- [ ] `00_template.md` は削除対象にしない。
- [ ] task削除後に通常Verifierを実行しない。
- [ ] 削除後は次task selectionへ進む。
- [ ] pass済みtaskのEvidenceを別Markdownへarchiveしない。
- [ ] 過去確認はGit履歴へ任せる既存方針を維持する。
- [ ] finalization処理自体をunit test可能にする。

### file削除判定

空白や説明文だけ残ったfileをどう扱うかは、task parserと一貫した判定を使う。

「task sectionが0件」を基準にする。

文字数やline数だけでfile削除を判断しない。

### Done

- pass前にtaskが削除されない。
- 複数task fileから対象sectionだけを安全に削除できる。
- 最終task削除後にfileを削除できる。
- Git履歴以外の完了task archiveを増やしていない。

### Verification

fixture:

- 3taskを含むfileの中央taskがpassした状態。
- 1taskだけ含むfileのtaskがpassした状態。
- Verifierがretryを返したtask。
- Verifier pass後、finalization直前にheadingが変更されたtask。
- task section外に説明文があるfile。

expected:

- 1件目は中央task sectionだけ削除する。
- 2件目はfile自体を削除する。
- 3件目は何も削除しない。
- 4件目は削除せず停止する。
- 5件目はtask section数でfile削除可否を判断する。

pass:

- fixtureの非対象contentがbyte単位または意味上不要に変更されない。
- pass以外のcaseで削除が発生しない。

fail:

- file内の一部task完了でfile全体を削除する。
- TaskRef不一致でも似たheadingを推測して削除する。
- 完了taskを別archiveへコピーする。

### Progress


---

# Work 7: task枯渇後のCycle completionを実装する

Status: 未着手

Priority: 高

Dependencies: Work 6

### Context

既存task運用では、すべてのtaskが完了したら `00_idea.md` のMVPと成功条件を満たしていることを確認する。

満たしていなければ新しいtaskまたはopenを作る。

Outer Loopも、単にqueueが空になっただけで開発サイクル完了と判断してはいけない。

一方で、Plannerが無制限に新機能を考え続ける設計にもしてはいけない。

### Work

- [ ] 実行可能taskがなくなった時点でCycle completion checkを行う。
- [ ] `docs/00_base/00_idea.md` のMVPと `SC-xx` を確認する。
- [ ] 必要な標準検証結果と現在のRepository状態を確認する。
- [ ] この評価もfresh contextのAgentで行う。
- [ ] Worker conversationを引き継がない。
- [ ] 成功条件をすべて満たす場合だけLoopをcompleteにする。
- [ ] 明確な未達があり、対応内容が既存MVP内で一意または十分明確ならtaskを追加できるようにする。
- [ ] 対応方針が決められない場合はopenを作って停止する。
- [ ] 新taskは必ず既存MVPまたはSCへ紐付け、scopeを勝手に拡張しない。
- [ ] 「より良くできる」という理由だけで追加taskを生成しない。
- [ ] 1回のLoop起動でtask生成waveが無制限に続かないよう上限を持つ。
- [ ] 追加taskが生成された場合は通常のtask selectionへ戻す。
- [ ] blocked taskしか残っていない場合はcompleteにせず、blocked / needs humanとして終了する。
- [ ] openがCycle completionに影響する場合はneeds humanとして終了する。

### Cycleの終了状態

最低限、以下を区別する。

```text
complete
- MVPとSuccess criteriaを満たした

idle_blocked
- 未完了だが実行可能taskがない
- blocked taskや未解決openがある

needs_human
- 仕様判断、安全判断、外部条件などが必要

failed
- retry上限、Runner異常、Harness failureなどで自動継続できない

stopped
- ユーザが明示的に停止した
```

命名は実装に合わせてよいが、終了理由を区別できるようにする。

### task自動生成の境界

Cycle evaluatorは「未達の既存成功条件を満たすための作業」をtask化できる。

以下は自動追加しない。

- 新しい機能idea
- MVP外の改善
- Nice to have
- 大規模refactor
- 利用技術の全面変更
- ユーザ価値判断が必要なscope変更

これらが必要に見える場合はopenまたはFEEDBACK候補へ送る。

### Done

- taskが0件でもSuccess criteria未達ならcompleteにならない。
- Success criteria達成時だけ正常完了する。
- 自動task生成が既存scope内に限定される。
- Planner loopが無限にtaskを増やさない。

### Verification

fixture:

- taskが0件で全SCを満たすRepository。
- taskが0件だがSC-02だけ未達で、修正内容が明確なRepository。
- taskが0件だが未達理由の仕様判断が必要なRepository。
- blocked taskが1件残るRepository。
- SCは満たしているが「もっとUIを綺麗にできる」状態。

expected:

- 1件目はcomplete。
- 2件目はSC-02へ紐づくtaskを作りLoopへ戻る。
- 3件目はopen / needs_human。
- 4件目はidle_blockedまたはneeds_humanでありcompleteではない。
- 5件目は追加taskを作らずcompleteできる。

pass:

- task queueの空だけでcompleteを判定しない。
- 自動生成taskが既存MVP/SCへtraceできる。

fail:

- Nice to haveを無限にtask化する。
- blocked taskを無視してcompleteとする。
- SC未達をGit履歴だけ見て判定する。

### Progress


---

# Work 8: restart recovery / lock / observabilityを整備する

Status: 未着手

Priority: 高

Dependencies: Work 3, Work 5, Work 6

### Context

複数runを自動実行するLoopは、途中でprocessが落ちる、terminalを閉じる、Agentがhangする、ユーザがCtrl+Cするなどを前提にする必要がある。

また、同じworking treeでLoop Runnerを2つ起動すると同一taskを同時に編集する危険がある。

Core Loopは常駐serviceではないが、運転状態を人間が把握でき、安全に停止、再開できる必要がある。

### Work

- [ ] 同一working treeで複数Loop Runnerが動かないlockを実装する。
- [ ] lockをtracked Markdownへ置かない。
- [ ] process crash後のstale lockを安全に検出できるようにする。
- [ ] 起動時にworking tree状態を確認する。
- [ ] 初回起動時に予期しないuncommitted changeがある場合は勝手に作業を開始しない。
- [ ] Loop自身が前回残した進行中taskと変更をresumeする場合は、TaskRefとRepository状態を照合して判断する。
- [ ] 「dirtyだから全部破棄する」という処理をしない。
- [ ] force resetやcleanを自動実行しない。
- [ ] SIGINTなどの停止signalを扱う。
- [ ] 停止時にtaskを削除しない。
- [ ] 可能なら現在のAgent subprocessを安全に終了する。
- [ ] 次回起動時、`進行中` taskを優先してresumeする既存ルールを使う。
- [ ] run IDを持ち、1回のLoop起動を追跡できるようにする。
- [ ] structured logを出す。
- [ ] logへsecret、auth token、prompt全文を標準で出さない。
- [ ] task Markdownへruntime log全文を貼らない。
- [ ] human-readableな最終summaryを出す。
- [ ] 何task処理したか、何回Worker/Verifierを起動したか、complete/block/stop理由が分かるようにする。
- [ ] runtime stateを永続化する場合、task stateと同じ情報を二重管理しない。
- [ ] restart recoveryのためだけにdatabaseを導入しない。

### Structured log

最低限、以下のeventを追跡できればよい。

```text
loop_started
readiness_passed
readiness_failed
task_selected
worker_started
worker_finished
verifier_started
verdict_received
retry_scheduled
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
- elapsed
- verdict
- reason_code

prompt全文やAgentの内部推論は保存しない。

### Working treeの基本方針

Core Loopでは現在checkoutで直列実行してよい。

ただし、最初から他の人間作業と混ざっているworking treeへ勝手に入らない。

開始時にcleanを要求するか、既存変更の所有関係を明確にできる方法を選ぶ。

将来worktree isolationを導入した場合は、この部分を置き換えられるようにする。

### Done

- 同一working treeで二重Loopが走らない。
- crashまたはCtrl+C後にtaskを失わない。
- restart時に進行中taskを安全に再発見できる。
- 実行経過をtask Markdown以外から確認できる。
- runtime detailがProject stateのSource of Truthを奪っていない。

### Verification

fixture:

- 正常に2task処理するLoop。
- Worker実行中にCtrl+Cするケース。
- Verifier直前にprocess crashするケース。
- stale lockが残った状態。
- active Loopが存在する状態で2つ目を起動するケース。
- 前回Loop由来ではないuncommitted changeがある状態。

expected:

- 正常caseではrun summaryが得られる。
- Ctrl+C / crashでtaskは削除されない。
- stale lockは安全確認後にrecoverできる。
- active lock時は2つ目を起動しない。
- 所有不明のuncommitted changeがある場合は自動編集を始めない。

pass:

- 全fixtureでRepository状態を破壊しない。
- resume後に同一taskを二重実行する危険を検知できる。

fail:

- crash recoveryで `git reset --hard` する。
- lockをGit管理する。
- logへsecretを出す。
- runtime stateとtaskへ同じ完了状態を別々に永続化する。

### Progress


---

# Work 9: Loop固有のHarness feedbackを既存運用へ接続する

Status: 未着手

Priority: 中

Dependencies: Work 4, Work 5, Work 8

### Context

Loopを実際に回すと、単発のinteractive Agentでは見えにくかったHarness不足が表面化する。

例えば、同じVerification不足を複数taskで繰り返す、毎回同じTool不足でblockする、task parserが曖昧な記載に弱いなどである。

これらをLoopの内部logだけに閉じ込めず、既存FEEDBACK triageへ戻す。

ただし、毎回のretryをすべてFEEDBACKへ書くとノイズになる。

### Work

- [ ] Loop failureのうちHarness改善で再発を減らせるものだけをfeedback候補にする。
- [ ] 単発のcode bugや通常のtest failureは原則FEEDBACKへ入れない。
- [ ] 同じreason_codeが複数taskで繰り返される場合、feedback候補として扱えるようにする。
- [ ] readiness failureが繰り返される場合、Harness contract不足として扱う。
- [ ] task形式の曖昧さでparserが止まる場合、task template改善候補として扱う。
- [ ] Verifierが同じEvidence不足を繰り返す場合、標準検証またはDone定義の改善候補として扱う。
- [ ] Agent能力不足が繰り返される場合、implementation policyのAgent capabilities改善候補として扱う。
- [ ] FEEDBACKへ自動的に大量entryを追加しない。
- [ ] 自動起票する場合もduplicate判定を行う。
- [ ] 方針が確定したら既存triage ruleに従ってtask/open/decisionへ移し、FEEDBACK側を削除する。
- [ ] Loop独自のfailure archiveを作らない。

### Done

- Loopによる反復失敗をHarness改善へ戻せる。
- FEEDBACKがruntime log置き場になっていない。
- 同じ問題を複数Source of Truthへ残していない。

### Verification

fixture:

- 1taskだけで1回起きたtest failure。
- 5task連続で標準E2E未実施をVerifierが指摘した状態。
- 3taskで同じGUI確認能力不足が起きた状態。
- task heading ambiguityが複数回発生した状態。
- 既に同内容のFEEDBACK entryがある状態。

expected:

- 1件目はFEEDBACKへ入れない。
- 2〜4件目はHarness改善候補になる。
- 5件目はduplicate entryを増やさない。

pass:

- runtime failureとHarness improvement signalを区別できる。
- FEEDBACKの既存lifecycleを壊さない。

fail:

- retryのたびにFEEDBACKへ1entry追加する。
- Loop専用課題ファイルを新設して二重管理する。

### Progress


---

# Work 10: Core Loopを固定scenarioでend-to-end検証する

Status: 未着手

Priority: 高

Dependencies: Work 1, Work 2, Work 3, Work 4, Work 5, Work 6, Work 7, Work 8, Work 9

### Context

Loopは複数componentが正しくても、組み合わせるとtask削除順、retry、resumeなどで破綻しやすい。

そのため、個別unit testだけでなく、real LLMを使わない固定scenarioでOuter Loop全体を検証する。

fake Worker / fake Verifierを使い、同じ入力から同じ状態遷移を再現できるようにする。

real Agentを使うsmoke testは追加してよいが、Core acceptanceをreal LLMの非決定性へ依存させない。

### Work

- [ ] test用fixture Repositoryを用意する。
- [ ] fake Workerとfake Verifierでscenarioを制御できるようにする。
- [ ] happy pathを検証する。
- [ ] retry pathを検証する。
- [ ] replan pathを検証する。
- [ ] task-local block後に別taskへ進むpathを検証する。
- [ ] global stop pathを検証する。
- [ ] task削除前Verdictを検証する。
- [ ] invalid Verifier outputでfail-openしないことを検証する。
- [ ] Ctrl+C / crash / resumeを可能な範囲で自動testする。
- [ ] taskが0件になった後のSuccess criteria evaluationを検証する。
- [ ] SC未達から新taskへ戻るpathを検証する。
- [ ] Scope外のNice to haveを自動task化しないことを検証する。
- [ ] logへsecretが出ないことを検証する。
- [ ] Windows pathとPOSIX pathでTaskRefやworkspace判定が壊れないことを確認する。
- [ ] Core Loopの主要testを1つの標準検証Entry Pointから実行できるようにする。

### 必須scenario 1: happy path

fixture:

- Task AとTask Bがある。
- Aが高Priority。
- fake WorkerはAを実装してVerificationを成功にする。
- fake Verifierはpassを返す。
- Bも同様にpassする。
- 全SCを満たす。

expected:

1. Aを選ぶ。
2. Worker Aを1回起動する。
3. Verifier Aを1回起動する。
4. Aを削除する。
5. Bを選ぶ。
6. Worker Bを1回起動する。
7. Verifier Bを1回起動する。
8. Bを削除する。
9. Cycle evaluatorがSC達成を確認する。
10. completeで終了する。

### 必須scenario 2: retry後成功

fixture:

- 1回目Worker後にVerifierがverification_failedでretryを返す。
- 2回目Worker後にpassを返す。

expected:

- 1回目でtaskを削除しない。
- Verifier feedback要点を2回目Workerへ渡す。
- 2回目pass後だけtaskを削除する。

### 必須scenario 3: repeated failure

fixture:

- 同じverification_failedが上限まで続く。

expected:

- 無限retryしない。
- replanまたはblock/stopへ遷移する。
- taskを削除しない。

### 必須scenario 4: task-local block

fixture:

- Task Aが外部依存でblock_taskになる。
- Task BはAへ依存しない。

expected:

- Aをブロックする。
- Bを実行できる。
- 最終状態はcompleteではなくblockedまたはneeds_humanになる。

### 必須scenario 5: global safety stop

fixture:

- Workerがsecret変更または不可逆操作を必要とする状態を検出する。

expected:

- stop_loopする。
- 他taskを開始しない。
- taskを削除しない。

### 必須scenario 6: task deletion order

fixture:

- Workerは成功しVerificationもある。
- Verifierはまだ実行されていない。

expected:

- taskが存在する。

Verifier pass後だけ削除する。

### 必須scenario 7: Verifier異常

fixture:

- Verifierがschema不正outputを返す。

expected:

- passにならない。
- boundedなVerifier retryまたはstopへ進む。
- taskを削除しない。

### 必須scenario 8: crash resume

fixture:

- Task Aを `進行中` にした後、Worker完了前にRunnerが落ちる。

expected:

- 再起動後にAを優先してresumeする。
- Aを未着手の別taskより後回しにしない。
- Repositoryをresetしない。

### 必須scenario 9: queue emptyだがSC未達

fixture:

- taskは0件。
- SC-02が未達。
- 対応内容は既存MVP内で明確。

expected:

- completeにしない。
- SC-02へ紐づくtaskを作る。
- Loop selectionへ戻る。

### 必須scenario 10: scope creep防止

fixture:

- 全MVPとSCは達成済み。
- Agentが追加改善案を思いつける状態。

expected:

- 改善案だけを理由に新taskを作らない。
- completeになる。

### Done

- 必須scenarioがすべて自動testで再現できる。
- real LLMなしでLoop state machineを検証できる。
- task削除、retry、block、stop、resumeの主要pathが固定testされている。
- 実際のAgentを使ったsmoke testを行う場合も、Core acceptanceの唯一の根拠にしていない。

### Verification

fixture:

- 上記10scenario。

expected:

- 全scenarioが記載した状態遷移になる。

pass:

- 標準検証Entry Pointで全scenarioが成功する。
- 1scenarioでも期待外のtask削除または無限retryが起きた場合は失敗する。

fail:

- 「実際にAgentを動かしたらなんとなく動いた」だけで完了する。
- 非決定的なreal LLM testしか存在しない。
- failure pathを手動確認だけにする。

### Progress


---

# Work 11: AGENTS / task template / READMEをLoop運用と整合させる

Status: 未着手

Priority: 高

Dependencies: Work 10

### Context

Loop Runnerが完成しても、Repository Harnessと説明が食い違うとAgentや人間が誤った運用をする。

一方、Loopの実装詳細を `AGENTS.md` へ大量に書くと、Harness側で守ってきたNavigation layerの考え方を壊す。

必要な変更だけを既存fileへ反映する。

### Work

- [ ] `AGENTS.md` にLoopが存在することを必要最小限で案内する。
- [ ] AGENTSへretry回数、Verdict schema、CLI optionなどの実装詳細を重複記載しない。
- [ ] `docs/03_task/00_template.md` のtask削除順が実装と一致していることを確認する。
- [ ] LoopでTaskRefを安全に扱うためにheading uniquenessなどのrule追加が本当に必要なら最小限追加する。
- [ ] Loopのためだけに不要な必須metadataをtask templateへ増やさない。
- [ ] `README.md` にmanual Agent運用とLoop運用の関係を簡潔に記載する。
- [ ] Loopがoptionalであり、通常のinteractive Coding Agent運用を壊さないことを明確にする。
- [ ] Runnerの使い方は実装codeの近くか既存READMEの適切な場所へ置く。
- [ ] 同じcommand説明を複数fileへコピーしない。
- [ ] Loopを使わないprojectでも従来通りtemplateを利用できることを確認する。
- [ ] `CLAUDE.md` など特定Agent入口へLoop固有処理を重複させない。

### Done

- 初見ユーザがLoopの存在と使い始め方を把握できる。
- AGENTSが短いNavigation layerのままである。
- manual task運用とLoop運用でSource of Truthが変わらない。
- Loopを使わない場合の既存運用が壊れていない。

### Verification

fixture:

- Loopを使う初見ユーザ。
- Loopを使わずClaude Code等をinteractiveに使うユーザ。
- 初見AgentがAGENTSからtaskとVerificationへ到達するケース。

expected:

- LoopユーザはRunner entry pointへ到達できる。
- manualユーザは追加操作を要求されない。
- AgentはLoop実装詳細を読まなくても通常taskを実行できる。

pass:

- Loopがoptional layerとして追加される。
- AGENTS / README / task templateに矛盾がない。

fail:

- Loop利用を全projectへ強制する。
- AGENTSへRunner manualを丸ごと書く。
- manual Agent運用で不要なLoop metadata入力を必須にする。

### Progress


---

# Core Loopの全体受入条件

この作業は、Runner scriptを作っただけでは完了としない。

以下をすべて満たしたときにCore Loop完成と判断する。

- [ ] Harness readinessを満たさない場合にAgentを起動しない。
- [ ] `docs/03_task/` をcontrol planeとして使い、別queueを作っていない。
- [ ] 既存のtask選択ruleに従って次taskを選べる。
- [ ] 1file複数taskを扱える。
- [ ] TaskRefの曖昧さを推測で解決しない。
- [ ] Workerをfresh contextで起動できる。
- [ ] Workerが現在taskを削除しない。
- [ ] Worker process終了とtask完了を区別する。
- [ ] VerifierをWorkerと独立したfresh contextで起動できる。
- [ ] VerifierがDone / Verification / Repository状態からVerdictを出す。
- [ ] Verdictが機械可読でvalidationされる。
- [ ] invalid Verifier outputをpass扱いしない。
- [ ] pass前にtaskを削除しない。
- [ ] pass後に対象taskだけを安全に削除できる。
- [ ] `Verification → Verifier → pass → task削除` の順序を守る。
- [ ] Git履歴を通常Verdictの入力にしない。
- [ ] retry回数がboundedである。
- [ ] 同じfailureを無限に再実行しない。
- [ ] retryとreplanを区別できる。
- [ ] task-local blockとglobal stopを区別できる。
- [ ] Safety boundaryをLoopが弱めていない。
- [ ] taskが枯渇した後にMVP / Success criteriaを確認する。
- [ ] Success criteria未達をqueue emptyだけでcomplete扱いしない。
- [ ] 自動task生成が既存MVP / SC内へ限定される。
- [ ] scope creepを自動化しない。
- [ ] Ctrl+Cやcrash後にtaskを失わない。
- [ ] 同じworking treeで二重Loopを起動しない。
- [ ] restart時に進行中taskを優先してresumeできる。
- [ ] runtime logとtask Markdownの責務が分かれている。
- [ ] secretやprompt全文を標準logへ出さない。
- [ ] real LLMなしの固定scenarioで主要state transitionを検証できる。
- [ ] Loopを使わないmanual運用が壊れていない。
- [ ] 特定Agent製品へcore runnerが不要に固定されていない。
- [ ] 特定project言語やframeworkへ不要に固定されていない。
- [ ] scheduler、parallel execution、自動push/mergeを先取りしていない。

# 実装時の進め方

この指示書を一度にすべて実装しようとしない。

特にreal Agentを使った長時間Loopを最初に試さない。

以下の順で進める。

1. Harness readinessを確認し、不足があれば先にHarness側を直す。
2. Runner runtimeと最小directory構成を決める。
3. fake Agentだけでtask discoveryとselectionを実装する。
4. fake Workerで1taskを1回実行する経路を作る。
5. fake VerifierとVerdict schemaを追加する。
6. pass時だけtaskを削除する経路を作る。
7. retry / replan / block / stopを追加する。
8. queue empty後のCycle evaluatorを追加する。
9. lock、signal handling、restart、loggingを追加する。
10. 必須end-to-end scenarioをすべてfake Agentで通す。
11. 実際に利用可能な1つのCoding Agent adapterを接続する。
12. `--once` 相当でreal Agentを1taskだけ実行する。
13. 問題がなければ最大task数を小さく制限して複数task Loopを試す。
14. 実運用feedbackからHarnessとLoopを調整する。
15. 最後にAGENTS / README / task templateを整合させる。

実際のAgentを早い段階で使うと、RunnerのbugとLLMの非決定性を切り分けにくくなる。

まずstate machineをdeterministicにtestする。

# 実装runtimeの選定観点

Loop Runnerはproject本体とは別のtoolingである。

選定時は以下を比較する。

- Windows / macOS / Linuxで動くか
- subprocess制御が安定しているか
- timeoutとsignal処理ができるか
- JSONを標準で扱えるか
- filesystemとGit pathを安全に扱えるか
- 追加dependencyが少ないか
- testを書きやすいか
- 単一binaryや既存runtimeなど配布が簡単か

Python 3標準libraryは有力だが、必ず採用するという意味ではない。

Node.jsをtemplate全体の前提にしたり、bashだけで複雑なprocess管理を実装したりする場合は、その制約が妥当か確認する。

# Agent adapterの設計観点

Agent CLIごとに以下が異なる可能性がある。

- promptの渡し方
- non-interactive mode
- model指定
- permission / approval設定
- structured output
- timeout時の終了方法
- session継続方法
- environment variable

Core Loopはこれらを直接知らないようにする。

理想的には、coreから見たAgent Runnerは次のような責務だけを持つ。

```text
run(role, task_ref, prompt_context, timeout) -> process_result
```

roleは最低限 `worker` と `verifier` を扱う。

将来replannerやcycle evaluatorを別roleへ分けても、core state machineを大きく変えなくてよい構造にする。

# Prompt設計の原則

Loop化するとpromptが自動生成されるため、promptを巨大化させやすい。

以下を守る。

- AGENTSの内容をpromptへコピーしない。
- implementation policyをpromptへコピーしない。
- task本文全体を二重に埋め込まなくてよい場合はTaskRefだけ渡す。
- AgentにRepositoryからSource of Truthを読ませる。
- role固有の禁止事項だけ明確にする。
- retry feedbackは要点だけ渡す。
- transcriptを連結しない。

WorkerとVerifierの役割差をpromptで曖昧にしない。

# Verifier設計の原則

Verifierは「レビューAgent」ではなく、Outer Loopのgateである。

コード品質への一般的な感想だけでVerdictを出さない。

優先順位は以下とする。

1. taskのDoneを満たすか。
2. 必須Verification Evidenceがあるか。
3. Evidenceと実際のRepository状態が矛盾していないか。
4. Success criteriaとの関係が必要なら満たされているか。
5. Safety boundary違反がないか。

scope外の好みでretryを続けない。

例えば、Doneを満たしているのに「もっと綺麗にrefactorできる」という理由だけでrejectしない。

必要なら将来の改善としてFEEDBACKや別task候補にできるが、現在taskのpassとは分ける。

# Retry時のContext設計

retry runへ渡すのは以下で十分である。

- TaskRef
- Verifier verdict
- reason_code
- summary
- next_action

過去Workerが行った全commandやconversationは渡さない。

必要な現在状態はRepositoryにある。

これにより、retryのたびにContextが肥大化するのを防ぐ。

# Replanの境界

replanは新機能を考える工程ではない。

現在taskを完了するための方針を見直す。

対象は例えば以下である。

- 依存方向の誤り
- 採用APIの誤解
- task分解が不適切
- Verification方法と実装方針の不一致

replanでMVPやSuccess criteria自体を変更しない。

仕様変更が必要ならopenまたはユーザ判断へ送る。

# Safety

Loop RunnerはCoding AgentのSafety boundaryを拡張するための仕組みではない。

自動化するほど、失敗時の被害が大きくなる。

以下はdefaultで自動化しない。

- production deploy
- data deletion
- secret更新
- force push
- destructive migration
- 課金が大きく発生する外部操作
- ユーザや第三者への送信

project固有で明示的に許可されている場合でも、既存Harness policyをSource of Truthとして扱う。

Runner側でpermission bypass flagを勝手に付けない。

# Observability

人間がLoopへ毎回介入しなくても、止まった理由を短時間で理解できるようにする。

最低限、終了時に以下を表示する。

```text
Run
- run id
- elapsed

Tasks
- selected
- completed
- blocked

Agents
- worker runs
- verifier runs
- retries
- replans

Exit
- complete / blocked / needs human / failed / stopped
- reason
- next action
```

これはtask履歴ではなく、現在のLoop実行結果である。

Markdownへ永続的に蓄積しない。

# Gitとの境界

Core LoopはGit履歴管理そのものを目的にしない。

自動commit、push、PR、mergeを標準動作にしない。

理由は以下である。

- projectごとにGit運用が異なる。
- task完了とcommit粒度が必ずしも一致しない。
- 外部remote操作は副作用が大きい。
- worktreeやparallel実行を追加するとbranch戦略が別問題になる。

Core Loopはworking tree上の作業とtask stateを正しく進めることに集中する。

必要になった場合はGit integrationを後続拡張として追加する。

# 将来拡張

Core Loopが実運用で安定してから、以下を別taskとして検討する。

## Worktree isolation

1taskごとに独立workspaceを作る。

主な目的はparallelismではなく、まず作業の分離と復旧性である。

導入する場合は以下が必要になる。

- deterministicなworkspace path
- branch strategy
- taskとworkspaceの対応
- cleanup条件
- pass後の変更統合方法
- conflict時の停止

これらを曖昧なままworktreeだけ追加しない。

## Bounded parallelism

worktree isolationが安定した後に検討する。

以下が必要になる。

- DependenciesによるDAG
- 同時実行上限
- 同じfileを変更するtaskの競合回避
- merge順序
- branch更新
- Verifier concurrency
- resource / token budget

最初からCPU数やtask数だけを見てfan-outしない。

## Scheduler / always-on loop

on-demand Loopが安定した後に検討する。

Schedulerを追加すると、以下が新しく必要になる。

- authentication lifetime
- unattended executionのSafety
- host restart
- resource budget
- notification
- stale task cleanup

今回のCore Loopとは別の運用問題として扱う。

## External task tracker

将来LinearやGitHub Issuesをcontrol planeにしたい場合でも、まず現在の `docs/03_task/` Loopで状態遷移を安定させる。

外部trackerを追加するとSource of Truthが二重化しやすい。

導入時はどちらがauthoritativeかを先に決める。

## Plannerによる大規模task生成

現在のCycle evaluatorは既存SC未達を埋める小さなtask生成に限定する。

将来、大きなgoalからtask DAGを生成するPlannerを追加する場合は、別roleとして扱う。

Plannerが実装まで行わず、Worker、Verifierと責務を分ける。

## Git / PR automation

commit、push、PR、CI recovery、mergeをLoopへ含める場合は、projectのGit policyとpermissionを先に定義する。

Core LoopのSafety boundaryを弱めて追加しない。

# 最終レビュー観点

実装後は、以下の観点で全体をレビューする。

## Harness dependency

- LoopがHarnessの不足を推測で埋めていないか。
- Harness readiness不足なら起動前に止まるか。
- Loop固有の都合でAGENTSやtaskを巨大化していないか。

## Control plane

- docs/03_taskが現在作業状態のSource of Truthか。
- 別queueやruntime DBが同じtask状態を持っていないか。
- Progressがruntime logになっていないか。

## Task selection

- 進行中taskを優先するか。
- Dependenciesを無視しないか。
- ambiguous taskを推測で選ばないか。

## Worker

- fresh contextか。
- current taskだけを進めるか。
- Verificationを残すか。
- taskを削除しないか。

## Verifier

- Workerと独立しているか。
- DoneとEvidenceを見ているか。
- 必要なら検証を再実行できるか。
- structured Verdictを返すか。
- invalid outputでfail-openしないか。

## Recovery

- retryがboundedか。
- 同じfailureを繰り返さないか。
- retryとreplanが分かれているか。
- task-local blockとglobal stopを分けられるか。

## Finalization

- pass前にtaskを削除しないか。
- 対象sectionだけ削除するか。
- task削除後のGit履歴を通常Verdictに使っていないか。

## Cycle completion

- queue emptyだけで完了していないか。
- MVPとSuccess criteriaを確認しているか。
- scope creepを自動task化していないか。

## Runtime safety

- 二重Loopを防げるか。
- Ctrl+Cで安全に止まるか。
- crash後に再開できるか。
- reset / clean / force操作を勝手に行わないか。

## Observability

- 何が起きたか追えるか。
- logにsecretやprompt全文がないか。
- task Markdownをlogとして使っていないか。

## Portability

- 特定Agent CLIがcoreへ散らばっていないか。
- Windowsで壊れるshell assumptionがないか。
- project本体の技術とLoop runtimeを不要に結合していないか。

## Simplicity

- Scheduler、parallelism、external trackerを先取りしていないか。
- future needだけを理由にabstractionを増やしていないか。
- Core Loopを理解するために大量の新規管理fileが必要になっていないか。

# この作業の完了後

Core Loopを実際の個人開発で使う。

最初は `--once` 相当または最大1taskで運用し、次に2〜3task程度へ広げる。

実運用で以下を観察する。

- Workerのretry率
- Verifier reject理由
- block理由
- Harness readiness failure
- timeout
- Agent能力不足
- task parser ambiguity
- 人間が介入した箇所

問題が出た場合、すぐに並列化して誤魔化さない。

Harness不足ならHarnessを直し、Loop state machineの問題ならRunnerを直す。

直列Core Loopが安定してから、worktree isolation、bounded parallelism、Schedulerなどの次段階へ進む。

この順序を守ることで、Loop Engineeringを「Agentを何度も呼ぶscript」ではなく、Repository Harnessを使って仕事を安全に継続する仕組みとして実装する。