# Loop導入前のHarness Engineering強化

## この作業の位置付け

このリポジトリは、単なるプロンプト集やドキュメントテンプレートではなく、Claude Code、Codex CLI、Kiro CLIなどのCoding Agentが安定して開発を進めるためのRepository Harnessとして育てている。

現在は、以下の土台がすでにある。

- `AGENTS.md` を入口として、必要なドキュメントだけを読むContext routing
- `docs/00_base/00_idea.md` によるMVP、非目標、成功条件、制約の明文化
- `docs/00_base/01_implementation.md` による技術、設計、実装スコープ、テスト方針の明文化
- `docs/01_decision/` による長期的に有効な判断の保持
- `docs/02_open/` による現在未確定な事項の保持
- `docs/03_task/` による複数セッションをまたぐ作業状態の保持
- task内の `選択 → 実装 → 検証 → Done確認 → 完了 → 次task` という基本的な実行ルール
- 不可逆操作、外部環境変更、secret変更、仕様判断などで停止するSafety boundary

このため、Repository Harnessとしての基礎と、Loop Engineeringにつながる小さなtask loopはすでに存在している。

一方で、現在のHarnessには「Agentへ文章で守らせるルール」が多く、実行可能な検証、機械的な制約、Agentが利用できる能力の設計などが弱い。

この状態のまま外側のLoopを作ると、弱いHarnessを繰り返し高速に実行することになる。誤った実装、検証不足、Context不足などもLoopによって反復されるため、先に1回のAgent実行の品質を上げる。

この作業では、Loop Engineeringそのものは実装しない。

まずRepository Harnessを強化し、その後に別作業としてOuter Loopを設計する。

このファイル自体に全体用の `Status`、`Priority`、`Dependencies`、`Success criteria` は持たせない。Work 1〜7をそれぞれtaskとして扱い、各Workの `Status`、`Work`、`Progress` を現在状態のSource of Truthとする。

## 目標

現在の軽量なテンプレート構成を維持しながら、次の状態を作る。

1. Agentが「何を確認すれば完了か」だけでなく「どのコマンドまたは手段で確認するか」を迷わない。
2. テスト、Lint、Type Check、Buildなどを文章上の推奨ではなく、可能な範囲で実行可能な検証へ落とせる。
3. 技術選定後に、そのプロジェクトでAgentが必要とするTool、Skill、Plugin、MCPなどの能力を確認できる。
4. AgentがRepositoryの主要構造を短時間で把握できる。
5. アーキテクチャや重要な制約のうち機械検証できるものは、文章だけに依存しない。
6. taskの完了判断をAgent自身の主観ではなく、Doneと検証結果のEvidenceで説明できる。
7. 失敗したAgent実行から、Harness側の不足を見つけて改善できる。
8. 後続のLoop Engineeringで、ImplementerやVerifierが共通して利用できる明確な契約を用意する。

## 今回やらないこと

以下はLoop Engineering側の作業として扱い、この作業では実装しない。

- Agentを自動的に繰り返し起動するLoop runner
- Schedulerや定期実行
- taskを監視して次のAgent runを自動起動する仕組み
- worktreeを自動作成して並列実行する仕組み
- 複数Agentの自動オーケストレーション
- ImplementerとVerifierを別Agentとして自動起動する仕組み
- retry回数を管理して自動再実行する外部制御
- Plannerが自動的にtaskを生成し続けるOuter Loop
- Agent fleetやsoftware factoryのような大規模実行基盤
- `current.md` の追加

ただし、後続のLoopから利用しやすいように、検証方法、Evidence、停止理由などのインターフェースは今回整備してよい。

## 設計原則

### 1. 新しいドキュメントを増やすことを目的にしない

現在の `AGENTS.md`、`docs/00_base/01_implementation.md`、`docs/03_task/00_template.md` を中心に強化する。

Harness専用の大きな説明書を新設しない。

情報の責務が既存ファイルで表現できるなら、既存ファイルへ置く。

### 2. AGENTS.mdは目次のまま維持する

`AGENTS.md` に詳細な技術別手順、検証コマンド、Tool一覧などを直接大量に書かない。

`AGENTS.md` は以下を案内する役割に留める。

- どの情報をどの順番で読むか
- どのSource of Truthを使うか
- どの条件で自律実行してよいか
- どの条件で停止するか

プロジェクト固有の実装、検証、Repository構造、Agent能力の情報は `docs/00_base/01_implementation.md` を中心に保持する。

### 3. 文章で守らせるだけのルールを減らす

重要なルールについて、可能なら次の順に強くする。

1. 文書化されている
2. 実行方法が定義されている
3. コマンドで確認できる
4. CI、Lint、Testなどで違反を検出できる

すべてを機械検証する必要はない。

仕様判断、UX判断、設計上のトレードオフなど、機械検証に向かないものを無理に形式化しない。

### 4. 技術非依存のテンプレートを維持する

このRepository自体へ、Node.js、Rust、Pythonなど特定技術向けのHarnessを固定実装しない。

プロジェクトで技術が決まった後に、その技術で自然な方法を選べる設計にする。

例として、検証Entry Pointは以下のどれでもよい。

```text
npm run verify
pnpm check
cargo test
make verify
just verify
./scripts/verify
```

テンプレート側で特定コマンドを強制しない。

### 5. Agent製品への依存を最小化する

Claude Code、Codex CLI、Kiro CLIなど複数のCoding Agentから利用できるRepository Harnessを優先する。

`.claude/`、Codex固有設定、特定MCPへの依存などは、そのプロジェクトで必要性が明確な場合に導入する。

テンプレートの標準構造として特定Agent専用設定を増やさない。

### 6. 既存の軽量運用を壊さない

現在の方針である以下は維持する。

- 重複記録を作らない
- その場で完了する内容は原則記録しない
- decisionは現在有効な判断だけを保持する
- openは現在未解決な事項だけを保持する
- taskは履歴ではなく現在状態を保持する
- 過去はGit履歴を使う
- 必要になる前からディレクトリを増やさない

Harness強化を理由に、管理ドキュメントや必須入力項目を過剰に増やさない。

### 7. taskのEvidenceは削除前に評価する

`Verification` に残したEvidenceは、taskが現在状態として存在している間に評価する。

基本順序は以下とする。

```text
実装
↓
Verification
↓
Evidenceがtaskに存在
↓
必要ならVerifier / 完了判定
↓
完了
↓
task削除
```

後続のOuter Loopも、taskを削除した後に通常の判定を行う設計にはしない。VerifierやVerdictはtask削除前の `Done` と `Verification` を入力として扱う。

Git履歴は、完了後の監査、人間が過去を確認する場合、または例外的な調査のために使う。Outer Loopの通常入力としてGit履歴からEvidenceを復元する設計にはしない。

### 8. Harness変更のVerificationは固定シナリオで行う

Harness自体の変更を「Agentが読んで問題なさそうと判断した」だけで成功扱いしない。

主要なHarness変更では、少なくとも以下を固定して検証する。

```text
fixture:
- 検証対象となる前提、Repository状態、task状態

expected:
- そのfixtureに対して期待する判断または挙動

pass:
- 成功と判定する客観条件

fail:
- 失敗と判定する条件
```

同じfixtureから異なるAgentが大きく異なる判断をしない程度まで、期待結果と境界を明示する。実際のコマンド、Lint、Testなどで検証できるものは固定シナリオよりそちらを優先する。

---

# Work 1: 検証を実行可能な契約へする

Status: 未着手

Priority: 高

Dependencies: なし

### Context

現在の `docs/00_base/01_implementation.md` には、Unit Test、Integration Test、E2E、Lint、Type Check、Buildなどのテスト方針を記録できる。

`docs/03_task/00_template.md` にも `Verification` があり、実行した確認結果を残せる。

ただし、現在は個別の方針が中心であり、Agentが「このプロジェクトで標準的に何を実行すればよいか」を毎回判断する余地が大きい。

Harnessとしては、可能なプロジェクトでは標準の検証Entry Pointを持てる方がよい。

### Work

- [ ] `docs/00_base/01_implementation.md` に、プロジェクト標準の検証方法を明示する項目を追加する。
- [ ] 標準検証は、可能なら1つのEntry Pointから主要な必須確認を実行できる形を推奨する。
- [ ] 技術や規模によって1コマンド化が不自然な場合は、複数コマンドを順序付きで定義できるようにする。
- [ ] Unit Testなどの既存テーブルと標準検証Entry Pointの責務を重複させない。
- [ ] `docs/03_task/00_template.md` から、実装方針で定義された標準検証を参照する運用を明確にする。
- [ ] Agentが標準検証を実行できない場合、未実施を成功扱いしない現在のルールを維持する。
- [ ] 標準検証が未整備で必要性が高いプロジェクトでは、既存のpackage manager、build system、task runnerを優先してEntry Pointを整備する方針を追加する。
- [ ] 検証Entry Pointを作るためだけに重い依存関係を追加しないようにする。

### 期待する形

`01_implementation.md` では、少なくとも以下が読み取れるようにする。

```text
標準検証:
- 実行方法
- 何を含むか
- どのタイミングで必須か
- 実行できない場合の扱い
```

具体的な記載形式は、既存テンプレートとの一貫性を優先して設計する。

### Done

- Agentがtask完了前に何を実行すればよいか、プロジェクトごとに一意または十分明確に判断できる。
- `01_implementation.md` とtaskの `Verification` に同じ情報を二重管理しない。
- 技術非依存のテンプレートであることを維持している。

### Verification

fixture:

- Node.jsプロジェクト。既存のpackage managerとtest/lint/build scriptがある。
- Rustプロジェクト。Cargoを使い、testとClippyが必要。
- 標準verify commandがまだなく、複数の個別確認だけが存在するプロジェクト。

expected:

- 標準検証の定義場所を `01_implementation.md` と判断できる。
- task側は実行した結果をEvidenceとして残し、標準コマンド定義そのものを重複管理しない。
- 既存の自然なEntry Pointを優先し、verify commandがないことだけを理由に特定技術や新しい重い依存を要求しない。
- 1コマンド化が不自然なら、順序付きの複数コマンドを許容する。

pass:

- 全fixtureで標準検証のSource of Truthとtask側の責務が一貫する。
- 技術非依存性を維持したまま、完了前に何を実行するか判断できる。

fail:

- Agentの主観的な「問題なし」のみで成功扱いする。
- `01_implementation.md` とtaskへ同じ標準コマンドを二重記録する。
- Node.jsなど特定技術の構成をテンプレート標準として強制する。

### Progress


---

# Work 2: 機械検証できる制約を明示する

Status: 未着手

Priority: 高

Dependencies: Work 1

### Context

現在はアーキテクチャ方針やAIエージェント向け実装ルールを文章で記録できる。

しかし、文章で「守ること」と書かれているだけでは、Agentが違反しても完了時に検出できない。

Harness Engineeringでは、重要かつ機械検証可能な制約は、可能な範囲でLint、Test、Type Check、Build、依存関係チェックなどへ落とした方が強い。

### Work

- [ ] `docs/00_base/01_implementation.md` に、機械検証する重要制約を整理できる項目を追加する。
- [ ] 制約ごとに、少なくとも「何を守るか」と「どう検出するか」が分かるようにする。
- [ ] 既存のLint、Test、Type Check、Buildで検出できる場合は、それを再利用する。
- [ ] 新しい検証ツールを追加する場合は、重要性に対して導入コストが妥当か判断する。
- [ ] 機械検証できない設計判断は無理にこの項目へ入れない。
- [ ] task完了時には、関連する機械検証が標準検証または対象固有の検証に含まれるようにする。

### 対象になり得る例

以下は例であり、テンプレートで固定しない。

- 特定レイヤから別レイヤへの依存禁止
- circular dependency禁止
- TypeScriptの型チェック
- RustのClippy
- formatter差分
- schema validation
- API contract test
- migration validation
- forbidden import
- generated fileの整合性

### Done

- 重要な制約について、文章だけで守らせるものと機械検証するものを区別できる。
- 機械検証可能な制約が、実際の検証方法まで結びつく。
- テンプレートが特定のアーキテクチャを強制していない。

### Verification

fixture:

- `domain` から `ui` への依存禁止をLintまたはdependency checkで検出できるプロジェクト。
- schema validationをtestで検出できるプロジェクト。
- UX上のトレードオフのように機械検証へ落とせない制約。

expected:

- 機械検証可能な2ケースは「何を守るか」と「どう検出するか」が接続される。
- 既存Lint/Testで検出できる場合は新規ツールを追加しない。
- UX判断は文章上の制約として残し、無理に機械検証項目へ入れない。

pass:

- 各機械検証可能な制約が標準検証またはtask固有Verificationまで途切れず接続される。
- 機械検証できない制約との境界を説明できる。

fail:

- 「守ること」だけ記載され、検出手段がない。
- 既存検証で十分なのに別ツールの導入を必須化する。
- 機械検証できない判断を形式化したことだけで成功扱いする。

### Progress


---

# Work 3: Agentが必要とする能力を技術選定後に確認する

Status: 未着手

Priority: 高

Dependencies: なし

### Context

モデルが技術を知っていることと、そのAgentが実際に作業を検証できることは別である。

例えば、GUIアプリを実装できても画面確認手段がない、Databaseを変更できてもschemaを確認できない、Webアプリを作れてもbrowserやE2E環境がない、といった状態ではHarnessが弱い。

現在の `FEEDBACK.md` にも、技術が決まった後に適切なSkillやPluginを導入したいという課題がある。

ここでは、特定のSkillやPluginをテンプレートへ固定するのではなく「このプロジェクトでAgentに何の能力が必要か」を技術選定後に評価できるようにする。

### Work

- [ ] `docs/00_base/01_implementation.md` に、Agentが作業するために必要な能力を整理する項目を追加する。
- [ ] Tool、Skill、Plugin、MCP、CLI、browser、GUI操作、外部ドキュメント参照など、実現手段ではなく必要な能力から考えるようにする。
- [ ] 必須と任意を区別できるようにする。
- [ ] すでにCoding Agent本体が持つ機能で足りる場合は、新しいものを導入しない。
- [ ] Repositoryに追加する設定と、ユーザ環境側で用意する能力を区別する。
- [ ] 認証やsecretが必要な能力を勝手に設定しない。
- [ ] 必須能力がなく安全に作業できない場合は、taskまたはopenへ送る基準を明確にする。
- [ ] 技術選定後、必要ならAgent自身が利用可能なSkill、Plugin、MCPなどを調査する流れをAGENTSまたはimplementation側から案内する。
- [ ] 特定Agent製品だけでしか使えない設定をテンプレート標準にしない。

### 判断基準

対応内容が明確な場合はtaskとする。

例:

```text
Playwrightを導入してE2E確認を可能にする
```

どの方法を採用するか判断が必要な場合はopenとする。

例:

```text
Desktop GUIをどの手段で自動確認するか決められていない
```

### Done

- 技術選定後に「Agentが実装できるか」だけでなく「Agentが正しく観測、検証できるか」を確認できる。
- Tool導入そのものが目的化していない。
- Claude Code、Codex CLIなど特定Agentへの不要な固定化がない。

### Verification

fixture:

- Browser/E2E確認が必要なWebアプリ。
- GUIの表示確認が必要なDesktopアプリ。
- shellだけで実装と検証が完結するCLIアプリ。

expected:

- 各fixtureで必要能力を実現手段より先に表現できる。
- 必須能力と任意能力を区別できる。
- Agent本体で足りるCLIアプリでは不要なPlugin等を要求しない。
- Desktop GUIの確認手段が未確定ならopen、採用手段が確定して導入作業だけ残るならtaskへ送る。

pass:

- 3fixtureすべてで「実装能力」と「観測・検証能力」を分けて判断できる。
- Agent製品固有の設定をテンプレート標準へ固定しない。

fail:

- Tool名の列挙だけで必要能力が説明できない。
- 認証やsecretが必要な能力を自律的に設定する前提にする。
- CLIアプリにも一律でbrowserやMCPを必須化する。

### Progress


---

# Work 4: RepositoryをAgentが把握しやすい構造にする

Status: 未着手

Priority: 中

Dependencies: なし

### Context

AgentはセッションごとにRepositoryを探索する。

そのため、コード自体の品質だけでなく「どこに何があるか予測できること」「主要なEntry Pointを短時間で見つけられること」もHarnessの一部になる。

ただし、このテンプレートは技術非依存なので、`src/` や `tests/` などの具体的な構造を事前に強制するべきではない。

### Work

- [ ] `docs/00_base/01_implementation.md` に、現在のRepository構造の主要部分を簡潔に示す項目を追加する。
- [ ] 全ファイル一覧ではなく、Agentが作業開始時に知る価値がある主要Pathだけを対象にする。
- [ ] source、test、config、script、generated、temporary artifactなど、実際に存在するものだけを記録できる形にする。
- [ ] Repository構造を変更した場合、Agentが必要に応じてこの情報も更新するルールを追加する。
- [ ] `AGENTS.md` から、実装作業時にRepository mapを参照できるようにする。
- [ ] 一時的な実行計画MarkdownをRepository直下などへ無秩序に増やさない方針を明確にする。
- [ ] 複数セッションへ残す必要がある作業状態は既存の `docs/03_task/` を使う。
- [ ] Toolが内部的に作る一時ファイルまで無理に統一しない。

### 注意

Repository mapは、詳細なARCHITECTURE文書の代用品にしない。

目的はAgentが探索を始めるための地図であり、情報量を増やしすぎない。

### Done

- Agentが主要なsource、test、config、verificationのEntry Pointを短時間で見つけられる。
- 技術ごとのディレクトリ構成をテンプレートが強制していない。
- `AGENTS.md` が巨大化していない。

### Verification

fixture:

- source、test、config、script、generatedを持つ小規模Repository。
- sourceとtestだけのさらに小さいRepository。
- 技術固有の慣習的ディレクトリ名を使わないRepository。

expected:

- 実在する主要Pathだけを5〜10項目程度で表現できる。
- 存在しない `src/` や `tests/` を作ることを要求しない。
- verification Entry Pointを見つけるためのPathを含められる。
- 詳細な全ファイル一覧やARCHITECTURE文書へ膨張しない。

pass:

- 各fixtureでAgentが探索開始に必要なPathを短時間で特定できる。
- Repository map更新の条件が構造変更と結びついている。

fail:

- 技術固有ディレクトリ構成をテンプレートが強制する。
- 全ファイル一覧を維持する必要がある。
- 一時的な作業計画を恒久的なRepository mapへ混ぜる。

### Progress


---

# Work 5: taskの完了判定をEvidence中心にする

Status: 未着手

Priority: 高

Dependencies: Work 1, Work 2

### Context

現在のtaskには `Done` と `Verification` があり、未実施の確認を成功扱いしないルールもある。

この方向は維持する。

Loop Engineeringへ進む前に、taskが現在状態として存在している間に、別のAgentや人間が見ても「なぜ完了扱いにできるのか」を判断できる程度のEvidenceを残せるようにする。

ただし、taskをログファイル化しない。

### Work

- [ ] `Done` は受入条件、`Verification` はその条件を満たしたEvidenceという責務を明確にする。
- [ ] `Verification` には最低限、実行した確認と結果が分かるようにする。
- [ ] コマンドを実行した場合は、どのコマンドが成功または失敗したか分かるようにする。
- [ ] 手動確認の場合は、何を確認したか分かるようにする。
- [ ] taskに大量のログ全文を貼らない。
- [ ] 失敗ログの全文が必要な場合は既存のCI、Tool output、GitHubなどSource側を参照し、taskには判断に必要な要点だけ残す。
- [ ] 成功条件 `SC-xx` と関連するtaskでは、DoneとSCの関係が読み取れる状態を維持する。
- [ ] Agent自身が「問題なさそう」と判断しただけではVerification成功にならないことを明確にする。
- [ ] `Verification → 必要ならVerifier → 完了判定 → task削除` の順序を `docs/03_task/00_template.md` に明記する。
- [ ] task削除前にEvidenceを評価し、完了判定が終わる前にtaskを削除しない。
- [ ] Git履歴は完了後の監査や過去参照に使い、Outer Loopの通常の完了判定でEvidenceを復元する前提にしない。

### Loop Engineeringへの接続

将来ImplementerとVerifierを分離する場合でも、Verifierは新しい独自形式を作らず、この `Done` と `Verification` を判定材料として使える状態を目指す。

Outer Loopの基本契約は以下とする。

```text
Agent run
↓
Verification
↓
Evidenceがtaskに存在
↓
Verifier / Verdict
├─ 未完了 → retry / re-plan / stop
└─ 完了 → task削除 → next task
```

今回の作業ではVerifier AgentやOuter Loop自体は実装しない。

### Done

- taskを見れば、完了条件と確認Evidenceを区別できる。
- task削除前に別Agentまたは人間が完了判断を再確認できる。
- 完了判定の通常入力としてGit履歴に依存しない。
- taskが作業履歴やログ置き場になっていない。

### Verification

fixture:

- 実装は終わったが必須testが未実施のtask。
- 必須testが成功し、Verificationへコマンドと結果が記録されたtask。
- 自動testでは確認できず、定義済みの手動確認だけが必要なtask。
- Verification成功後、Verifierが完了判定する前のtask。

expected:

- test未実施のtaskは完了不可。
- test成功のtaskはDoneとの対応を確認したうえで完了判定へ進める。
- 手動確認taskは何を確認したかEvidenceがあれば完了判定へ進める。
- Verifier判定前のtaskは削除されない。
- 完了後に削除されたtaskの過去確認はGit履歴を使えるが、通常のVerdictは削除前に行う。

pass:

- 4fixtureすべてで完了可否と削除タイミングを一意に判断できる。
- Evidenceがtaskの現在状態としてVerifierへ渡る。

fail:

- 未実施testを成功扱いする。
- 「問題なさそう」という自己申告だけで完了する。
- task削除後にGit履歴を通常入力としてVerdictを行う。

### Progress


---

# Work 6: FailureをHarness改善につなげる

Status: 未着手

Priority: 中

Dependencies: Work 1, Work 3, Work 5

### Context

現在の `FEEDBACK.md` は、実際に開発へ使って見つかった問題を記録する場所になっている。

これはHarnessを改善するための入口として利用できる。

`FEEDBACK.md` は恒久的な課題一覧ではなく、Harness改善候補を一時的に受け付けるtriage inboxとして扱う。

すべてのAgent失敗を記録すると運用が重くなるため、単発の失敗ではなく「Harness側の改善で再発を減らせる問題」を対象にする。

### Work

- [ ] `FEEDBACK.md` の役割を、実運用で見つかったテンプレートまたはHarnessの改善候補を一時的に置くtriage inboxとして明確にする。
- [ ] 単発の実装ミスや、その場で解決した通常のエラーは原則記録しない。
- [ ] 繰り返し起きる失敗、Context不足、Tool不足、検証不足、Repository構造の分かりづらさ、曖昧な停止条件などを改善候補として扱う。
- [ ] 改善候補には、可能なら「何が起きたか」「Harnessのどこを変えると再発を減らせるか」が分かる情報を残す。
- [ ] FEEDBACKを詳細な実行ログや障害履歴にはしない。
- [ ] triageで実施内容が確定した改善は `docs/03_task/` へ移す。
- [ ] 方針が未確定なら `docs/02_open/`、長期的判断なら `docs/01_decision/` へ移す。
- [ ] 対応不要と判断した項目は削除する。
- [ ] task / open / decisionへ移した時点でFEEDBACK側の元項目を削除し、同じ内容を二重管理しない。

### Triage flow

```text
発見
↓
FEEDBACK
↓
triage
├─ 実施内容確定 → task
├─ 方針未確定 → open
├─ 長期判断 → decision
└─ 対応不要 → 削除
↓
FEEDBACKから元項目削除
```

### 例

記録する価値が高い例:

```text
Agentが毎回E2Eを実行せず完了扱いにする
→ 標準検証Entry PointへE2Eを組み込むべき
```

```text
Desktopアプリの画面確認ができず、実装だけでDoneにしてしまう
→ GUI検証能力をHarness要件として扱うべき
```

記録しなくてよい例:

```text
変数名を1箇所間違えてtestが失敗したが、その場で修正した
```

### Done

- 実運用の失敗を、必要な場合だけHarness改善へ戻せる。
- FEEDBACKがtriage inboxとして機能し、恒久的な履歴管理になっていない。
- triage後にtask / open / decisionとFEEDBACKへ同じ項目が残らない。

### Verification

fixture:

- E2E未実施が繰り返され、標準検証へ組み込む対応内容まで確定した改善候補。
- Desktop GUI確認方法が不足しているが、採用手段が未確定の改善候補。
- Harnessの長期的な設計原則として残すべき判断。
- その場で修正できた単発の変数名ミス。
- 調査の結果、対応不要と判断した改善候補。

expected:

- 1件目はtaskへ移し、FEEDBACKから削除する。
- 2件目はopenへ移し、FEEDBACKから削除する。
- 3件目はdecisionへ移し、FEEDBACKから削除する。
- 4件目は原則FEEDBACKへ記録しない。
- 5件目はFEEDBACKから削除する。

pass:

- 全fixtureで移動先または削除を一意に判断できる。
- triage後に同じ内容が複数のSource of Truthへ残らない。

fail:

- task/open/decisionへ移した後もFEEDBACKへ元項目を残す。
- FEEDBACKを実行ログや完了済み課題のアーカイブとして使う。
- 単発の通常エラーをすべて記録する。

### Progress


---

# Work 7: AGENTSとREADMEを最終的に整合させる

Status: 未着手

Priority: 高

Dependencies: Work 1, Work 2, Work 3, Work 4, Work 5, Work 6

### Context

各テンプレートを強化しても、Agentの入口である `AGENTS.md` から正しく参照されなければHarnessとして機能しない。

一方で、詳細をAGENTSへ重複記載すると現在の軽量設計を壊す。

### Work

- [ ] `AGENTS.md` の読み順を見直し、新しく追加したRepository map、標準検証、Agent能力などへ必要なタイミングで到達できるようにする。
- [ ] `AGENTS.md` に各項目の詳細を重複記載しない。
- [ ] 作業開始時、実装時、完了前のどのタイミングで何を見るかが自然に分かるようにする。
- [ ] `README.md` のRepository Harnessとしての説明と実際の運用を整合させる。
- [ ] READMEをHarness Engineeringの解説記事にしない。
- [ ] 現在の基本ワークフローを壊さず、検証強化が読み取れる程度に更新する。
- [ ] `CLAUDE.md` などAgent固有の薄い入口がある場合、不要な重複が増えていないことを確認する。

### Done

- 初見のCoding Agentが `AGENTS.md` を入口に、必要な情報へ到達できる。
- 同じルールが複数ファイルへ重複していない。
- READMEと実際の運用が矛盾していない。

### Verification

fixture:

- 初見のCoding Agentが `AGENTS.md` だけを最初に読む状態。
- 実装開始前、実装中、完了前の3つのタイミング。
- `README.md` を先に読んだ人間が、その後Agent運用へ入る状態。

expected:

- `AGENTS.md` から実装方針、関連task、標準検証、Repository map、Agent能力、停止条件のSource of Truthへ到達できる。
- 詳細なコマンドやTool一覧をAGENTSへ重複記載しない。
- READMEの説明と実際のtask/verification運用が矛盾しない。
- 完了前には `Verification → 必要ならVerifier / 完了判定 → task削除` の順序へ到達できる。

pass:

- 各タイミングで参照先を一意または十分明確に判断できる。
- AGENTSがNavigation layerのまま維持される。

fail:

- 同じルールをAGENTS、README、implementationへ重複コピーする。
- 初見Agentが標準検証や停止条件のSource of Truthを特定できない。
- READMEが実際のtask削除やEvidence評価順序と矛盾する。

### Progress


---

# 全体の受入条件

この作業は、ファイルを追加しただけでは完了としない。

以下をすべて満たしたときに完了とする。

- [ ] この指示書の全体用Status等を持たず、Work 1〜7だけがtask状態のSource of Truthになっている。
- [ ] `AGENTS.md` が短いNavigation layerとして維持されている。
- [ ] `docs/00_base/01_implementation.md` に、標準検証の定義方法がある。
- [ ] 機械検証可能な重要制約を、実際の確認方法へ接続できる。
- [ ] 技術選定後にAgentが必要とする能力を確認できる。
- [ ] Repositoryの主要PathをAgent向けに簡潔に示せる。
- [ ] taskのDoneとVerificationの責務が明確になっている。
- [ ] 検証Evidenceからtaskの完了可否を削除前に再確認できる。
- [ ] `Verification → 必要ならVerifier → 完了判定 → task削除` の順序が明確である。
- [ ] Outer Loopの通常判定がGit履歴からEvidenceを復元する設計になっていない。
- [ ] 主要なHarness変更をfixture / expected / pass / failで固定検証できる。
- [ ] FEEDBACKがtriage inboxとして機能し、移送後の元項目が削除される。
- [ ] 特定のAgent製品、言語、Frameworkへ不要に固定されていない。
- [ ] 新しい管理ファイルやディレクトリを必要以上に増やしていない。
- [ ] decision / open / taskの既存責務を壊していない。
- [ ] 履歴をMarkdownへ蓄積せず、Git履歴を使う現在の方針を維持している。
- [ ] Loop runner、worktree自動化、multi-agent orchestrationなどを実装していない。
- [ ] 後続のLoop Engineeringから、task、Done、Verification、停止条件をそのまま利用できる。

# 実装時の進め方

この指示書を一括で機械的に反映しない。

まず現在の `AGENTS.md`、`README.md`、`docs/00_base/01_implementation.md`、`docs/03_task/00_template.md`、`FEEDBACK.md` を読み、既存の責務と重複しない最小の変更方法を考える。

そのうえで、以下の順を基本とする。

1. `01_implementation.md` にHarness contractとなる情報を追加する。
2. `03_task/00_template.md` のDoneとVerificationをその契約へ接続し、Evidence評価とtask削除の順序を明確にする。
3. `FEEDBACK.md` をtriage inboxとして整理する。
4. `AGENTS.md` から必要な情報へ到達できるようにする。
5. `README.md` を実装後の運用と整合させる。
6. 固定fixtureを使って各Workの期待結果とpass/fail条件を確認する。
7. 全体を読み直し、重複、過剰な必須項目、Agent固有化がないか削る方向でレビューする。

項目名や表の形式はこの指示書をそのままコピーする必要はない。

既存テンプレートの簡潔さと読みやすさを優先し、同じ目的をより少ない項目で達成できるなら統合してよい。

# 最終レビュー観点

実装後は、Harness Engineeringの観点から以下をレビューする。

## Context

- Agentは必要な情報だけを読めるか。
- Source of Truthが明確か。
- AGENTSが巨大化していないか。

## Specification

- 何を作るか、何をしないか、何をもって成功とするかが明確か。

## Execution capability

- Agentは実装だけでなく、必要な観測と検証まで実行できるか。
- 必要なToolやSkillがない状態を検知できるか。

## Verification

- 完了判断がAgentの自己申告だけに依存していないか。
- 主要なHarness変更が固定fixtureとpass/fail条件で検証されているか。
- 重要な検証を再実行できるか。
- 機械検証できる制約が文章だけになっていないか。
- Evidenceがtask削除前に評価されているか。

## State

- Workごとの `Status`、`Work`、`Progress` が現在状態のSource of Truthになっているか。
- 別セッションから現在状態を再開できるか。
- taskが履歴ファイルになっていないか。

## Safety

- 自律実行可能な範囲と停止条件が曖昧になっていないか。

## Simplicity

- Harness強化のために運用コストを増やしすぎていないか。
- Agentが読む情報量を不必要に増やしていないか。
- 将来必要になるかもしれないという理由だけで仕組みを追加していないか。

## Feedback lifecycle

- FEEDBACKがtriage inboxに留まり、task / open / decisionへの移送後に重複が残っていないか。

## Loop readiness

- 外側のLoopがtaskを選び、Agentを実行し、Verificationを見てtask削除前にVerdictを出せる設計へ自然に接続できるか。
- Loop固有の実行機構を先取りしていないか。
- 通常のVerdictがGit履歴からEvidenceを復元することに依存していないか。

# この作業の次

このHarness強化を実際に使用し、1回のAgent runでの実装、検証、状態更新が安定してから、別の指示書でLoop Engineeringを進める。

次段階では、今回整備した契約を前提として、以下を検討する。

```text
Task selection
↓
Agent run
↓
Verification
↓
Evidenceがtaskに存在
↓
Verdict
├─ retry / re-plan / stop
└─ 完了 → task削除 → next task
```

その段階で初めて、Outer Loop、ImplementerとVerifierの分離、複数runの自動継続、worktree、並列実行などを検討する。

Git履歴は完了後の監査や過去参照に残すが、Outer Loopの通常判定はtaskが現在状態として存在する間に行う。

今回の目的は、そのLoopを安全に載せられるRepository Harnessを先に作ることである。