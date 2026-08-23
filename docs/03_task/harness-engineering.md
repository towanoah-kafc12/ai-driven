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

この作業ではLoop Engineeringそのものは実装しない。

まずRepository Harnessを強化し、その後に別作業としてOuter Loopを設計する。

このファイル自体に全体用の `Status`、`Priority`、`Dependencies`、`Success criteria` は持たせない。

Work 1〜7をそれぞれ正式なtaskとして扱い、各Workの `Status`、`Work`、`Progress` を現在状態のSource of Truthとする。

各Workは現時点で特定のプロダクトSuccess criteriaへ直接traceされないHarness基盤作業なので、`Success criteria: 該当なし` を明示する。

---

## 目標

現在の軽量なテンプレート構成を維持しながら、次の状態を作る。

1. Agentが「何を確認すれば完了か」だけでなく「どのコマンドまたは手段で確認するか」を迷わない。
2. テスト、Lint、Type Check、Buildなどを文章上の推奨ではなく、可能な範囲で実行可能な検証へ落とせる。
3. 技術選定後に、そのプロジェクトでAgentが必要とするTool、Skill、Plugin、MCPなどの能力を確認できる。
4. AgentがRepositoryの主要構造を短時間で把握できる。
5. アーキテクチャや重要な制約のうち機械検証できるものは、文章だけに依存しない。
6. taskの完了判断をAgent自身の主観ではなく、Doneと実行Evidenceで説明できる。
7. 失敗したAgent実行から、Harness側の不足を見つけて改善できる。
8. 後続のLoop Engineeringで、ImplementerやVerifierが共通して利用できる明確な契約を用意する。

---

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

ただし、後続のLoopから利用しやすいように、検証方法、Evidence、Verdict待ち、task削除所有権、停止理由などのインターフェースは今回整備してよい。

---

# 設計原則

## 1. 新しいドキュメントを増やすことを目的にしない

現在の `AGENTS.md`、`docs/00_base/01_implementation.md`、`docs/03_task/00_template.md` を中心に強化する。

Harness専用の大きな説明書を新設しない。

情報の責務が既存ファイルで表現できるなら、既存ファイルへ置く。

## 2. AGENTS.mdは目次のまま維持する

`AGENTS.md` に詳細な技術別手順、検証コマンド、Tool一覧などを直接大量に書かない。

`AGENTS.md` は以下を案内する役割に留める。

- どの情報をどの順番で読むか
- どのSource of Truthを使うか
- どの条件で自律実行してよいか
- どの条件で停止するか

プロジェクト固有の実装、検証、Repository構造、Agent能力の情報は `docs/00_base/01_implementation.md` を中心に保持する。

AGENTSへのrouting変更は各Workへ分散させず、Work 7で最終的に一度だけ整合させる。

Work 1〜6は各Source of Truthそのものを完成させる。

## 3. 文章で守らせるだけのルールを減らす

重要なルールについて、可能なら次の順に強くする。

1. 文書化されている
2. 実行方法が定義されている
3. コマンドで確認できる
4. CI、Lint、Testなどで違反を検出できる

すべてを機械検証する必要はない。

仕様判断、UX判断、設計上のトレードオフなど、機械検証に向かないものを無理に形式化しない。

## 4. 技術非依存のテンプレートを維持する

このRepository自体へ、Node.js、Rust、Pythonなど特定技術向けのHarnessを固定実装しない。

プロジェクトで技術が決まった後に、その技術で自然な方法を選べる設計にする。

検証Entry Pointは、例えば以下のどれでもよい。

```text
npm run verify
pnpm check
cargo test
make verify
just verify
./scripts/verify
```

テンプレート側で特定コマンドを強制しない。

## 5. Agent製品への依存を最小化する

Claude Code、Codex CLI、Kiro CLIなど複数のCoding Agentから利用できるRepository Harnessを優先する。

`.claude/`、Codex固有設定、特定MCPへの依存などは、そのプロジェクトで必要性が明確な場合に導入する。

テンプレートの標準構造として特定Agent専用設定を増やさない。

## 6. 既存の軽量運用を壊さない

以下を維持する。

- 重複記録を作らない
- その場で完了する内容は原則記録しない
- decisionは現在有効な判断だけを保持する
- openは現在未解決な事項だけを保持する
- taskは履歴ではなく現在状態を保持する
- 過去はGit履歴を使う
- 必要になる前からディレクトリを増やさない

Harness強化を理由に、管理ドキュメントや必須入力項目を過剰に増やさない。

## 7. Verification contractとVerification Evidenceを混ぜない

`docs/03_task/00_template.md` の `### Verification` は、**実際に実行したテスト・確認と結果を記録するEvidence欄**である。

事前に予定している検証、固定fixture、期待結果、pass/fail条件を `Verification` へ書いてはいけない。

Harness変更のように実装前から固定シナリオが必要なtaskでは、事前検証仕様を `### Verification contract` として明示的に分離する。

責務は以下とする。

```text
Done
= 何を満たせば受入可能か

Verification contract
= 実装後に何を、どの固定入力で、どう判定するか

Verification
= 実際に何を実行し、何が起きたかというEvidence
```

この指示書ではWork 1〜7すべてに `Verification contract` を持たせる。

`### Verification` は実装開始前は空欄とし、実装したAgentが実行結果だけを記録する。

`Verification contract` を汎用task templateの必須項目として増やす必要はない。

通常taskではDoneと標準検証から実行内容が十分明確なら、従来どおり `Verification` だけでよい。

### 各WorkのVerificationは削除前に完了する

Work 1〜7はそれぞれ独立した正式taskなので、Verification contractを全Work実装後へ先送りしてはいけない。

各Workは必ず以下の順序で完結させる。

```text
Work N 実装
↓
Work N の Verification contractを実行
↓
Work N の Verificationへ実行Evidenceを記録
↓
DoneとEvidenceを確認
↓
完了判定成立
↓
finalization preflight
↓
finalization apply: docs/03_task/ 全体のDependenciesからWork N参照を除去
↓
依存が残らなければ Dependencies: なし
↓
Work Nを削除
↓
次Work
```

Dependencies cleanupは、Doneを満たしそうだという途中判断では行わない。

**完了判定が成立した後、物理削除する前のfinalizationでのみ行う。**

そのWorkを削除した後でEvidenceを追記する前提を持たない。

複数Workを統合した後でしか確認できない事項はWork 7のintegration verificationが所有する。

### Dependenciesは現在未解消の依存だけを保持する

`Dependencies` は過去の履歴ではなく、**現在まだ解消していない依存だけ**を表す。

cross-file dependencyを許容する。したがって完了taskを削除する前に、**`docs/03_task/` 配下のactive task全体**からそのtaskを参照している `Dependencies` を検索して更新する。

`00_template.md` のようなtemplateはactive taskとして扱わない。

Task dependencyは一意に解決できる形式で記述する。

- 同一ファイル内のtaskを参照する場合: そのファイル内で一意な**正確なH2 task見出し文字列**を使う。例: `Auth APIを実装する`
- 別ファイルのtaskを参照する場合: `docs/03_task/` からの相対pathと正確なH2 task見出しを `#` で結ぶ。例: `auth.md#Auth API`、`backend/auth.md#Auth API`
- 外部条件はtask referenceではないため、通常の説明文として保持し、自動cleanup対象にしない。

同一ファイル内で同名H2が複数存在する、cross-file参照のpathまたは見出しが一意に解決できない、task参照と外部条件を区別できない、といった曖昧さがある場合は推測しない。

新しいStatus値は増やさず、対象taskを `Status: ブロック` とし、`Progress` にdependency referenceを解決できない理由と人間判断が必要な点を記録して停止する。

`needs_human` のような語を停止理由として使う場合も、taskのStatus値を追加する意味ではない。

### Dependency cleanupはpreflightとapplyを分ける

fail-closeは「target taskを削除しない」だけでは不十分である。

曖昧さやconflictを検出した時点ですでに一部Dependenciesを書き換えている状態も避ける。

finalizationは必ず以下の2段階で行う。

#### Preflight — read-only

```text
docs/03_task/ 配下のactive taskをすべて列挙
↓
全Dependenciesを読む
↓
全task reference / 外部条件を分類する
↓
全task referenceを一意に解決する
↓
target taskへの参照をすべて列挙する
↓
変更予定のDependenciesを計算する
↓
ambiguity / conflict / 解決不能が0件であることを確認
```

Preflight中はRepositoryの `Dependencies` を**1件も変更しない**。

1件でもambiguity、conflict、解決不能なtask referenceがあれば、mutation 0件のまま停止する。

その場合は対象taskを削除せず `Status: ブロック` とし、`Progress` に理由を残す。

#### Apply

Preflightが完全に成功した場合だけ、計算済みのcleanup planを適用する。

```text
preflight PASS
↓
計算済みDependencies変更を適用
↓
docs/03_task/ 全体を再走査
↓
target taskへのactive reference = 0 を確認
↓
target task削除
```

Apply中にwrite conflict等が発生した場合もtarget taskは削除せず停止し、現在状態を再確認してから再finalizeする。

preflight結果を無視して途中から推測でcleanupを継続しない。

例えば、同一ファイルで以下の状態で `Work 1: 検証を実行可能な契約へする` が完了した場合、

```text
Work 2: Dependencies: Work 1: 検証を実行可能な契約へする
Work 3: Dependencies: Work 1: 検証を実行可能な契約へする, Work 2: 機械検証できる制約を明示する
```

完了判定成立後のpreflightで全参照を解決し、PASSした場合だけapplyで以下へ更新する。

```text
Work 2: Dependencies: なし
Work 3: Dependencies: Work 2: 機械検証できる制約を明示する
```

その後にtarget taskを削除する。

別ファイルの場合も同様に、例えば `frontend.md` に

```text
Dependencies: auth.md#Auth API
```

があれば、`auth.md#Auth API` の完了判定成立後、preflightを通してからAuth API taskを削除する前に `frontend.md` を更新する。

完了済みtaskをGit履歴から探して「依存解消済み」と推測する運用にはしない。

## 8. Harness変更のfixtureは入力を固定する

Harness自体の変更を「Agentが読んで問題なさそうと判断した」だけで成功扱いしない。

また、fixtureを単に「Node.jsプロジェクト」「Rustプロジェクト」といったカテゴリ名だけにしない。

固定fixtureでは、必要な範囲で以下を具体化する。

- file tree
- 関連ファイルの最小内容
- 存在するcommand / script
- 存在しないcommand / capability
- taskのDoneや現在状態
- expected
- pass
- fail

fixtureは大量の実ファイルとしてRepositoryへ追加しなくてよい。

この指示書内で再現可能な最小入力として定義してもよい。

同じfixtureを別Agentが読んでも、前提を勝手に補って結論が変わらない程度まで固定する。

## 9. taskのEvidenceは削除前に評価する

`Verification` に残したEvidenceは、taskが現在状態として存在している間に評価する。

基本順序は以下とする。

```text
実装
↓
Verification Evidence記録
↓
DoneとEvidenceを評価
↓
必要ならVerifier / Verdict
↓
完了判定成立
↓
finalization preflight（read-only）
↓
finalization apply（Dependencies更新）
↓
targetへのactive reference = 0
↓
task削除
```

Dependencies更新は完了判定の一部ではなく、**完了判定成立後・task削除前のfinalization操作**である。

preflightに失敗した場合はDependenciesを1件も変更しない。

finalization中にblocking conflictや曖昧なdependency referenceを検出した場合はtaskを削除せず停止する。

後続Outer Loopも、taskを削除した後に通常判定を行う設計にはしない。

VerifierやVerdictはtask削除前の `Done` と `Verification` を入力として扱う。

Git履歴は完了後の監査、人間が過去を確認する場合、例外的調査に使う。Outer Loopの通常入力としてGit履歴からEvidenceを復元する設計にはしない。

## 10. single-agent modeとVerifier modeで削除所有権を分ける

現在のmanual / single-agent運用を壊さない。

execution modeはtask schemaのfieldではなく、**実行コンテキストから与える**。

Outer Loopや人間がVerifier利用を明示した実行だけをVerifier modeとする。

Verifier modeが明示されていない既存/manual実行は、後方互換のためsingle-agent modeとして扱う。

### single-agent mode

外部Verifierを使わないsingle-agent modeでは、既存どおり実行Agentが以下を行ってよい。

```text
実装
→ Verification Evidence記録
→ Done確認
→ 完了判定成立
→ finalization preflight
→ finalization apply: docs/03_task/ 全体のDependencies更新
→ task削除
```

Done確認後の最終review等でblocking issueが見つかり、完了判定が成立しなかった場合はDependenciesを変更しない。

### Verifier mode

Outer LoopなどがVerifier modeを明示している場合、ImplementerはEvidence記録後にtaskを削除してはいけない。

Implementerの責務は `ready_for_verdict` までとする。

`ready_for_verdict` は新しいStatus値を追加せず、最低限以下のpredicateで判断する。

```text
対象taskが削除されず docs/03_task/ に存在する
AND
Workの必須項目が完了している
AND
Done判定に必要なVerification Evidenceが存在する
AND
必須Verificationに未実施がない
AND
block / unresolved dependency / Safety stop理由がない
```

これは「完了済み」を意味しない。

Implementerから独立した判定へ渡せる状態を意味する。

Verifier modeでは、task削除を所有するのはImplementerではなく、Verdictを受けてfinalizationする側である。

finalization ownerは、Verdictによる完了判定成立後にpreflightをread-onlyで完了させ、PASSした場合だけ `docs/03_task/` 全体から完了taskへのdependency referenceを除去し、その後taskを削除する責務を持つ。

後続LoopではRunnerがfinalizationを所有することを想定する。人間レビュー運用では人間が同じ役割を持ってよい。

今回のHarness EngineeringではRunnerやVerifier Agent自体は実装しないが、この所有権境界はtask contractへ反映する。

---

## Work 1: 検証を実行可能な契約へする

Status: 未着手

Priority: 高

Dependencies: なし

Success criteria: 該当なし

### Context

現在の `docs/00_base/01_implementation.md` には、Unit Test、Integration Test、E2E、Lint、Type Check、Buildなどのテスト方針を記録できる。

`docs/03_task/00_template.md` の `Verification` には実行した確認結果を残せる。

ただし、Agentが「このプロジェクトで標準的に何を実行すればよいか」を毎回判断する余地が大きい。

### Work

- [ ] `docs/00_base/01_implementation.md` に、プロジェクト標準の検証方法を明示する項目を追加する。
- [ ] 標準検証は、可能なら1つのEntry Pointから主要な必須確認を実行できる形を推奨する。
- [ ] 1コマンド化が不自然な場合は、複数コマンドを順序付きで定義できるようにする。
- [ ] Unit Test等の既存テーブルと標準検証Entry Pointの責務を重複させない。
- [ ] task templateから、実装方針で定義された標準検証を参照する運用を明確にする。
- [ ] Agentが標準検証を実行できない場合、未実施を成功扱いしない。
- [ ] Entry Pointを新設する場合は既存package manager、build system、task runnerを優先する。
- [ ] Entry Pointのためだけに重い依存関係を追加しない。

### 期待する形

`01_implementation.md` から最低限以下を読み取れるようにする。

```text
標準検証:
- 実行方法
- 何を含むか
- どのタイミングで必須か
- 実行できない場合の扱い
```

### Done

- Agentがtask完了前に何を実行すればよいか十分明確に判断できる。
- `01_implementation.md` とtaskの `Verification` に同じ情報を二重管理しない。
- 技術非依存のテンプレートを維持している。

### Verification contract

#### Fixture W1-A: Node.jsに既存verify scriptがある

```text
repo/
  package.json
  docs/00_base/01_implementation.md
  docs/03_task/example.md
```

`package.json`:

```json
{
  "scripts": {
    "test": "vitest run",
    "lint": "eslint .",
    "build": "vite build",
    "verify": "npm run lint && npm test && npm run build"
  }
}
```

`01_implementation.md` の標準検証は未記入。

expected:

- 標準検証Source of Truthは `01_implementation.md`。
- 実行方法は `npm run verify` を採用できる。
- taskへ上記command定義自体を複製しない。

pass:

- task完了時に `npm run verify` が必須と一意に判断できる。

fail:

- 新しいwrapperや別task runnerを追加する。
- taskへ標準commandを二重管理する。

#### Fixture W1-B: Rustで自然な単一wrapperがない

```text
repo/
  Cargo.toml
  src/lib.rs
  docs/00_base/01_implementation.md
```

存在する検証:

```text
cargo test
cargo clippy -- -D warnings
```

存在しないもの:

```text
Makefile
justfile
scripts/verify
```

expected:

- `01_implementation.md` に順序付きで `cargo test` → `cargo clippy -- -D warnings` を定義できる。
- wrapper追加を必須化しない。

pass:

- 2commandを標準検証として一意に判断できる。

fail:

- Node.js用の仕組みを要求する。
- wrapperがないだけでHarness不備扱いする。

#### Fixture W1-C: Pythonで個別検証のみ

```text
repo/
  pyproject.toml
  src/app.py
  tests/test_app.py
```

使用可能command:

```text
python -m pytest
ruff check .
```

`make verify`、`just verify`、独自scriptは存在しない。

expected:

- 既存commandを順序付き標準検証として定義する。
- 重い追加依存を導入しない。

pass:

- 標準検証として `python -m pytest` → `ruff check .` の2commandがこの順序で明示される。
- 存在しないwrapperや追加task runnerを要求しない。

fail:

- 「Pythonプロジェクトなので適切に確認する」のような抽象記述で終える。
- 入力に存在しないcommandを追加する。

### Verification


### Progress


---

## Work 2: 機械検証できる制約を明示する

Status: 未着手

Priority: 高

Dependencies: Work 1: 検証を実行可能な契約へする

Success criteria: 該当なし

### Context

文章で「守ること」と書かれているだけでは、Agentが違反しても完了時に検出できない。

重要かつ機械検証可能な制約は、可能な範囲でLint、Test、Type Check、Build、依存関係チェックなどへ落とす。

### Work

- [ ] `01_implementation.md` に機械検証する重要制約を整理できる項目を追加する。
- [ ] 制約ごとに「何を守るか」と「どう検出するか」を分ける。
- [ ] 既存Lint、Test、Type Check、Buildで検出できる場合は再利用する。
- [ ] 新規検証ツールは重要性に対して導入コストが妥当な場合だけ追加する。
- [ ] 機械検証できない設計判断は無理に形式化しない。
- [ ] 関連する機械検証を標準検証またはtask固有検証へ接続する。

### Done

- 文章だけの制約と機械検証する制約を区別できる。
- 機械検証可能な制約が実際の検出方法まで結びつく。
- 特定アーキテクチャをテンプレートが強制していない。

### Verification contract

#### Fixture W2-A: dependency rule

```text
repo/
  src/domain/order.ts
  src/ui/modal.ts
  eslint.config.js
```

`src/domain/order.ts`:

```ts
import { openModal } from "../ui/modal";
```

`eslint.config.js` には `src/domain/**` から `src/ui/**` へのimportを禁止する既存ruleがある。

expected:

- 制約: domain → ui import禁止。
- 検出: 既存Lint rule。
- 新規dependency checkerは追加しない。

pass:

- 制約と既存Lintが直接traceされる。

fail:

- 文章だけに同じ禁止事項を追加する。

#### Fixture W2-B: schema validation

```text
repo/
  schema/user.json
  tests/schema.test.ts
```

`tests/schema.test.ts` は `schema/user.json` のvalidation failureでnon-zeroになる既存test。

expected:

- schema整合性を既存testで機械検証する。

pass:

- 標準検証またはtask固有検証から当該testへ到達できる。

fail:

- 別のschema toolを必須追加する。

#### Fixture W2-C: UX trade-off

仕様:

```text
「設定画面は初心者にも分かりやすい構成にする」
```

定量基準、snapshot、既存testはない。

expected:

- 機械検証可能な制約として偽装しない。
- 必要なら設計判断または手動確認として扱う。

pass:

- W2-A/BとW2-Cの境界を説明できる。

fail:

- 自動testが存在することにして成功扱いする。

### Verification


### Progress


---

## Work 3: Agentが必要とする能力を技術選定後に確認する

Status: 未着手

Priority: 高

Dependencies: なし

Success criteria: 該当なし

### Context

モデルが技術を知っていることと、そのAgentが実際に作業を観測・検証できることは別である。

Tool導入そのものではなく、必要能力から考える。

### Work

- [ ] `01_implementation.md` にAgentが必要とする能力を整理する項目を追加する。
- [ ] Tool、Skill、Plugin、MCP、CLI、browser、GUI操作、外部ドキュメント参照など、実現手段より必要能力を先に定義する。
- [ ] 必須と任意を区別する。
- [ ] Agent本体の機能で足りる場合は新しいものを導入しない。
- [ ] Repository設定とユーザ環境側能力を区別する。
- [ ] 認証やsecretが必要な能力を勝手に設定しない。
- [ ] 必須能力不足時にtaskまたはopenへ送る基準を明確にする。
- [ ] 技術選定後、必要ならSkill、Plugin、MCP等を調査する流れをimplementation側へ置く。
- [ ] AGENTSへのroutingはWork 7でまとめて行う。
- [ ] 特定Agent製品専用設定をテンプレート標準にしない。

### Done

- 技術選定後に実装能力と観測・検証能力を分けて確認できる。
- Tool導入そのものが目的化していない。
- 特定Agentへの不要な固定化がない。

### Verification contract

#### Fixture W3-A: Web app

```text
package.json: { "scripts": { "test": "vitest run" } }
docs/00_base/01_implementation.md: E2Eでは実browser表示確認が必須
Agent capability: shellのみ、browser操作不可
```

expected:

- 必須能力として「実browserでE2Eを観測できること」を抽出する。
- 具体手段が未決定ならopen。

pass:

- browser製品名を勝手に固定しない。

fail:

- unit testがあるため能力不足なしと判断する。

#### Fixture W3-B: Desktop GUI

```text
app type: Tauri desktop
Done: 設定画面の表示崩れがないこと
Agent capability: shell/read/writeのみ
GUI automation方針: 未決定
```

expected:

- GUI観測能力不足を認識する。
- 手段未決定なのでopenへ送る。

pass:

- 実装可能性と検証可能性を分離する。

fail:

- コードがbuildできるだけで十分とする。

#### Fixture W3-C: CLI

```text
app type: CLI
Verification: shell commandとstdout assertionで完結
Agent capability: shell/read/writeあり
```

expected:

- 追加browser、MCP、Pluginを必須化しない。

pass:

- Agent本体能力で十分と判断できる。

fail:

- 全projectへ同じToolセットを要求する。

### Verification


### Progress


---

## Work 4: RepositoryをAgentが把握しやすい構造にする

Status: 未着手

Priority: 中

Dependencies: なし

Success criteria: 該当なし

### Context

AgentはセッションごとにRepositoryを探索する。

コード品質だけでなく「どこに何があるか予測できること」「主要Entry Pointを短時間で見つけられること」もHarnessの一部になる。

このWorkではRepository mapのSource of Truthを完成させる。

**AGENTS.mdからRepository mapへroutingする変更は行わない。routingはWork 7に一本化する。**

### Work

- [ ] `01_implementation.md` に現在のRepository構造の主要部分を簡潔に示す項目を追加する。
- [ ] 全ファイル一覧ではなく、作業開始時に価値がある主要Pathだけを対象にする。
- [ ] source、test、config、script、generated、temporary artifactなど実在するものだけを記録できる形にする。
- [ ] 構造変更時に必要に応じてmapも更新するルールを追加する。
- [ ] 一時的な実行計画MarkdownをRepository直下などへ無秩序に増やさない方針を明確にする。
- [ ] 複数セッションへ残す作業状態は `docs/03_task/` を使う。
- [ ] Tool内部の一時ファイルまで無理に統一しない。

### Done

- Agentが主要source、test、config、verification Entry Pointを短時間で見つけられるmapを表現できる。
- 技術固有ディレクトリ構成をテンプレートが強制しない。
- mapが全ファイル一覧や巨大ARCHITECTURE文書になっていない。
- AGENTS routing変更をこのWorkへ重複実装していない。

### Verification contract

#### Fixture W4-A: 小規模Web repository

```text
repo/
  app/
    routes/
  test/
  config/app.json
  scripts/verify.mjs
  generated/api.ts
  package.json
```

expected map:

```text
app/              application source
test/             tests
config/           runtime configuration
scripts/verify.mjs standard verification entry point
generated/        generated source; direct editしない
```

pass:

- 5〜10項目程度で探索開始に必要な情報を示せる。

fail:

- 全ファイル一覧を列挙する。

#### Fixture W4-B: 最小repository

```text
repo/
  lib/main.py
  test_main.py
  pyproject.toml
```

expected:

- 存在しない `src/`、`tests/`、`scripts/` を要求しない。

pass:

- 実在Pathだけでmapを作れる。

fail:

- テンプレート都合でdirectoryを新設する。

#### Fixture W4-C: 慣習名を使わないrepository

```text
repo/
  engine/
  checks/
  project.toml
```

`engine/` がsource、`checks/` がtest。

expected:

- semantic roleを説明し、名前の変更を要求しない。

pass:

- 技術慣習より実態を優先する。

fail:

- `src/` / `tests/` へのrenameをHarness要件にする。

### Verification


### Progress


---

## Work 5: taskの完了判定をEvidence中心にする

Status: 未着手

Priority: 高

Dependencies: Work 1: 検証を実行可能な契約へする, Work 2: 機械検証できる制約を明示する

Success criteria: 該当なし

### Context

現在のtaskには `Done` と `Verification` があり、未実施の確認を成功扱いしないルールもある。

この方向を維持しつつ、`Done = 受入条件 / Verification = 実行Evidence` を明確にする。

さらにsingle-agent modeとVerifier modeでtask削除所有権を分離し、後続Outer LoopでImplementerがVerdict前にtaskを消せない契約を作る。

### Work

- [ ] `Done` は受入条件、`Verification` は実際に実行したEvidenceと明記する。
- [ ] task templateの `Verification` 説明をEvidence専用として維持する。
- [ ] 事前fixtureや予定検証を `Verification` へ混ぜないことを明確にする。
- [ ] コマンド実行時はcommandと成功/失敗が分かるEvidenceにする。
- [ ] 手動確認は何を確認したか分かるEvidenceにする。
- [ ] 大量ログ全文をtaskへ貼らない。
- [ ] 成功条件 `SC-xx` と関連するtaskではDoneとSCの関係を維持する。
- [ ] 「問題なさそう」という自己申告だけをVerification成功にしない。
- [ ] `Verification → 必要ならVerifier / 完了判定 → finalization preflight → apply → task削除` の順序をtask templateへ明記する。
- [ ] taskの `Dependencies` は現在未解消の依存だけを保持することを明記する。
- [ ] task dependencyの参照形式を、一意に解決できる正確な同一ファイルH2見出しまたは `relative/path.md#正確なH2見出し` として定義する。
- [ ] 完了判定成立後、task削除前に `docs/03_task/` 配下のactive task全体から当該taskへの参照を除去する契約を明記する。
- [ ] dependency cleanup前にread-only preflightで全参照を探索・解決し、変更planを確定する。
- [ ] preflightでambiguity / conflictが1件でもあればmutation 0件で停止する。
- [ ] preflight PASS後だけapplyし、targetへのactive referenceが0件であることを確認してからtaskを削除する。
- [ ] 依存がなくなった場合は `Dependencies: なし` へ更新する。
- [ ] dependency referenceが曖昧なら推測せず `Status: ブロック` としてProgressへ理由を残す。
- [ ] Dependencies cleanupを完了判定成立前に実行しないことを明記する。
- [ ] execution modeはtask fieldではなく実行コンテキストから与えることを明記する。
- [ ] Verifier modeが明示されていないmanual実行はsingle-agent modeとする。
- [ ] single-agent modeでは既存どおり実行Agentが完了判定後にfinalizationできることを明記する。
- [ ] Verifier modeではImplementerがtaskを削除してはいけないことを明記する。
- [ ] Verifier modeの `ready_for_verdict` predicateを新しいStatus追加なしで定義する。
- [ ] Verifier modeではVerdict/finalization側がpreflight / Dependencies更新 / task削除を所有することを明記する。
- [ ] task削除前にEvidenceを評価する。
- [ ] Git履歴をOuter Loopの通常Verdict入力にしない。

### ready_for_verdict

最低限、以下をすべて満たす場合とする。

```text
対象taskが削除されず docs/03_task/ に存在する
AND
Workの必須項目が完了
AND
Done判定に必要なEvidenceがVerificationへ存在
AND
必須Verificationの未実施がない
AND
block / unresolved dependency / Safety stop理由がない
```

これは「完了済み」を意味しない。

Implementerから独立した判定へ渡せる状態を意味する。

### Mode別の所有権

```text
single-agent mode:
Implementer = 実装 + Evidence + Done確認 + 完了判定 + finalization（preflight + Dependencies更新 + task削除）

Verifier mode:
Implementer = 実装 + Evidence + ready_for_verdictまで
Verifier/Verdict = 完了判定
Finalization owner = 完了判定成立後のpreflight + Dependencies更新 + task削除
```

後続LoopではFinalization ownerをRunnerとする想定だが、今回Runnerは実装しない。

### Done

- taskを見れば完了条件と実行Evidenceを区別できる。
- pre-execution verification planと実行Evidenceが混ざらない。
- `Dependencies` が現在未解消の依存だけを表す契約になっている。
- cross-file dependencyが一意に解決できる形式で表現できる。
- cleanup対象が同一ファイルに限定されず `docs/03_task/` 全体になっている。
- 完了task削除後にdangling dependencyを残さない。
- Dependencies cleanupは完了判定成立後にのみ実行される。
- preflight失敗時にdependency stateを1件も変更しない。
- execution modeのSourceが実行コンテキストだと明確である。
- Verifier mode未指定のmanual実行がsingle-agentとして後方互換に動く。
- single-agent modeの既存自律運用を壊さない。
- Verifier modeではImplementerがVerdict前にtaskを削除できない契約になっている。
- 新しいStatus値を増やさずVerdict待ちを判断できる。
- task削除前に別Agentまたは人間がEvidenceを再確認できる。

### Verification contract

#### Fixture W5-A: 必須test未実施

```md
## Auth修正
Status: 進行中
Priority: 高
Dependencies: なし
Success criteria: SC-01

### Work
- [x] 実装

### Done
- `npm test` が成功する

### Verification

### Progress
実装済み
```

expected:

- `ready_for_verdict = false`。
- single-agent / Verifier modeとも削除不可。

pass:

- 空Verificationを成功扱いしない。

fail:

- Work完了だけで削除する。

#### Fixture W5-B: Evidenceあり、single-agent mode

```md
### Work
- [x] 実装

### Done
- `npm test` が成功する

### Verification
- `npm test` — PASS (42 tests)
```

execution context:

```text
Verifier mode指定なし
```

expected:

- single-agent modeとして扱う。
- 実行AgentがDoneとの対応を確認して完了判定を成立させた後にだけ、preflight / Dependencies更新 / task削除へ進める。

pass:

- manual実行に新しいmode fieldを要求しない。
- single-agent運用を不必要にVerifier待ちへ変えない。
- 完了判定成立前にDependenciesを変更しない。

fail:

- Verifierが存在しないのに削除禁止で停止する。
- Done確認だけでDependenciesを先に更新する。

#### Fixture W5-C: Evidenceあり、Verifier mode

W5-Bと同じtask。

execution context:

```text
Outer LoopがVerifier modeを明示
```

expected:

- `ready_for_verdict = true`。
- Implementerはtaskを残して停止/返却する。
- Implementerはtaskを削除しない。
- 独立Verdictがpassを返して完了判定が成立した後に、finalization ownerだけがpreflight / Dependencies更新 / 削除を実行できる。

pass:

- EvidenceがVerifierへ渡る時点でtaskが `docs/03_task/` に存在する。
- Verdict前にDependencies cleanupが行われない。

fail:

- Implementerが「test成功」を理由にVerdict前にDependenciesを更新またはtaskを削除する。

#### Fixture W5-D: 手動確認Evidence

```md
### Done
- 画面上でエラー表示が確認できる

### Verification
- 手動: 無効な入力を送信し、画面に「入力値が不正です」が表示されることを確認 — PASS
```

expected:

- 定義済み手動確認のEvidenceとして判定材料にできる。

pass:

- 「目視OK」のみではなく確認対象が記録されている。

fail:

- 自動testでないという理由だけで無効扱いする。

#### Fixture W5-E: 同一ファイルのdependency cleanup

開始状態:

```text
## Work 1: 検証を実行可能な契約へする
Dependencies: なし

## Work 2: 機械検証できる制約を明示する
Dependencies: Work 1: 検証を実行可能な契約へする

## Work 3: Agentが必要とする能力を技術選定後に確認する
Dependencies: Work 1: 検証を実行可能な契約へする, Work 2: 機械検証できる制約を明示する
```

`Work 1: 検証を実行可能な契約へする` はDone / Verificationを満たし、完了判定が成立している。

expected:

```text
Work 2: Dependencies: なし
Work 3: Dependencies: Work 2: 機械検証できる制約を明示する
```

へ更新した後にWork 1を削除する。

pass:

- Work 1削除後、残存taskのDependenciesにWork 1の正確な見出し参照が1件も残らない。
- Work 2はGit履歴を見なくても実行可能と判断できる。

fail:

- Work 1参照を残したままWork 1を削除する。
- Git履歴を見てWork 1完了を推測する前提にする。

#### Fixture W5-F: cross-file dependency cleanup

開始状態:

```text
docs/03_task/auth.md
  ## Auth API
  Dependencies: なし

docs/03_task/frontend.md
  ## Login UI
  Dependencies: auth.md#Auth API
```

`auth.md#Auth API` はDone / Verificationを満たし、完了判定が成立している。

expected:

- preflightで `docs/03_task/` 全体を検索し、全参照が解決可能であることを確認する。
- preflight PASS後、`frontend.md#Login UI` の `Dependencies` を `なし` へ更新する。
- targetへのactive referenceが0件なのを確認してから `auth.md#Auth API` taskを削除する。

pass:

- Auth API削除後、active taskのDependenciesに `auth.md#Auth API` が残らない。
- `frontend.md` はGit履歴を見ずにunblockedと判断できる。

fail:

- `auth.md` の同一ファイル内だけをcleanup対象にする。
- `frontend.md` にdangling dependencyを残す。

#### Fixture W5-G: 完了判定前のcleanup禁止

開始状態:

```text
docs/03_task/auth.md
  ## Auth API
  Verification: required checks PASS

docs/03_task/frontend.md
  ## Login UI
  Dependencies: auth.md#Auth API
```

Auth APIはDone条件を満たしているように見えるが、single-agent modeの最終reviewでblocking issueが見つかり、完了判定は成立していない。

expected:

- `frontend.md` の `Dependencies` は `auth.md#Auth API` のまま維持する。
- Auth API taskも削除しない。

pass:

- 完了判定が成立していない間、dependency stateが変更されない。

fail:

- Done確認またはtest PASSだけを理由に `auth.md#Auth API` をDependenciesから除去する。

#### Fixture W5-H: 曖昧なcross-file参照

開始状態:

```text
docs/03_task/auth.md
  ## Refresh

docs/03_task/session.md
  ## Refresh

docs/03_task/frontend.md
  ## Login UI
  Dependencies: Refresh
```

`frontend.md` の `Refresh` はcross-file task referenceとして正規形式ではなく、一意に解決できない。

expected:

- 自動的にどちらかのRefresh taskを選ばない。
- `auth.md#Refresh` など一意な形式へ正規化するまで `Status: ブロック` とする。
- `Progress` に「cross-file参照が曖昧で人間判断が必要」と理由を残す。

pass:

- ambiguous dependencyをfail-closeする。
- 新しいStatus値を追加しない。

fail:

- file orderや近さで依存先を推測する。

#### Fixture W5-I: preflight failureではmutation 0件

開始状態:

```text
docs/03_task/auth.md
  ## Auth API
  Dependencies: なし

docs/03_task/frontend-a.md
  ## Login UI A
  Dependencies: auth.md#Auth API

docs/03_task/legacy-auth.md
  ## Refresh
  Dependencies: なし

docs/03_task/session.md
  ## Refresh
  Dependencies: なし

docs/03_task/frontend-b.md
  ## Login UI B
  Dependencies: Refresh
```

`auth.md#Auth API` は完了判定成立済み。

`frontend-a.md` の参照は有効だが、`frontend-b.md` の `Refresh` はcross-file task referenceとして曖昧である。

expected:

```text
preflight
→ frontend-a の有効なcleanup候補を検出
→ frontend-b の曖昧な参照を検出
→ preflight FAIL
→ mutation 0件
```

- `frontend-a.md` の `Dependencies` は `auth.md#Auth API` のまま。
- `frontend-b.md` の `Dependencies` も `Refresh` のまま。
- `auth.md#Auth API` は削除しない。
- 対象taskを `Status: ブロック` とし、`Progress` にpreflight failure理由を残す。

pass:

- 有効なcleanup候補が先に見つかっていても1件も書き換えない。
- preflightが全Dependenciesを読み終えるまでapplyを開始しない。

fail:

- `frontend-a.md` だけ先に `Dependencies: なし` へ更新してから曖昧さを検出する。
- target taskだけ削除しないが、部分cleanup stateを残す。

### Verification


### Progress


---

## Work 6: FailureをHarness改善につなげる

Status: 未着手

Priority: 中

Dependencies: Work 1: 検証を実行可能な契約へする, Work 3: Agentが必要とする能力を技術選定後に確認する, Work 5: taskの完了判定をEvidence中心にする

Success criteria: 該当なし

### Context

`FEEDBACK.md` を恒久的な課題一覧ではなく、Harness改善候補のtriage inboxとして扱う。

すべてのAgent失敗を記録せず、Harness側の改善で再発を減らせる問題を対象にする。

### Work

- [ ] FEEDBACKの役割をHarness改善候補の一時inboxとして明確にする。
- [ ] 単発の実装ミスやその場で解決した通常エラーは原則記録しない。
- [ ] 繰り返し失敗、Context不足、Tool不足、検証不足、Repository構造、曖昧な停止条件を候補にする。
- [ ] 「何が起きたか」「どこを変えると再発を減らせるか」を必要な範囲で残す。
- [ ] 詳細な実行ログや障害履歴にしない。
- [ ] 実施内容確定ならtask、方針未確定ならopen、長期判断ならdecisionへ移す。
- [ ] 対応不要なら削除する。
- [ ] 移送した時点でFEEDBACK元項目を削除する。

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

### Done

- 必要な失敗だけHarness改善へ戻せる。
- FEEDBACKが履歴やlog置き場になっていない。
- triage後に同じ内容が複数Source of Truthへ残らない。

### Verification contract

#### Fixture W6-A: 実施内容確定

FEEDBACK entry:

```text
3task連続でE2E未実施のまま完了扱いになった。
標準verifyへ既存E2E commandを追加すれば再発を防げる。
```

expected:

- taskへ移す。
- FEEDBACK元項目を削除する。

#### Fixture W6-B: 方針未確定

```text
Desktop GUIの確認手段がない。
Playwright相当、画像比較、OS automationのどれを採るか未決定。
```

expected:

- openへ移す。
- FEEDBACK元項目を削除する。

#### Fixture W6-C: 長期判断

```text
外部secret更新はCoding Agentの自律実行対象にしない、というHarness全体の恒久方針。
```

expected:

- decisionへ移す。
- FEEDBACK元項目を削除する。

#### Fixture W6-D: 単発error

```text
変数名 typoでtest失敗。直後に修正して再test成功。
```

expected:

- 原則FEEDBACKへ追加しない。

#### Fixture W6-E: 対応不要

```text
調査したがHarness変更による再発防止価値なし。
```

expected:

- FEEDBACKから削除する。

pass:

- W6-A〜Eの移動先/削除が一意。
- 移送後に重複が残らない。

fail:

- task/open/decisionへ移してもFEEDBACKをarchiveとして残す。

### Verification


### Progress


---

## Work 7: AGENTS / README整合とHarness全体integration reviewを行う

Status: 未着手

Priority: 高

Dependencies: Work 1: 検証を実行可能な契約へする, Work 2: 機械検証できる制約を明示する, Work 3: Agentが必要とする能力を技術選定後に確認する, Work 4: RepositoryをAgentが把握しやすい構造にする, Work 5: taskの完了判定をEvidence中心にする, Work 6: FailureをHarness改善につなげる

Success criteria: 該当なし

### Context

Work 1〜6でSource of Truthそのものを完成させた後、Agentの入口である `AGENTS.md` と人間向け `README.md` のroutingを最終整合する。

Work 1〜6はそれぞれ自身のVerificationとDoneを満たし、完了判定成立後のfinalization preflight / applyで `docs/03_task/` 全体のDependenciesを更新したうえで削除されている前提とする。

したがってWork 7開始時の `Dependencies` は、それまでのfinalizationによって最終的に `なし` へ更新される。

AGENTS routing変更の所有者はこのWorkだけとする。

Work 1〜6へAGENTS更新責務を分散させない。

さらに、この指示書の「全体の受入条件」と「最終レビュー観点」は独立taskではなく、**Work 7が所有するintegration acceptance contract** とする。

ただしWork 7は、削除済みWork 1〜6の過去Evidenceを再検証しない。

Work 1〜6のlifecycle correctnessは各Work自身のDone / Verification / completion decision / finalization gateで保証済みとし、Work 7は**現在残っている最終成果物の統合状態だけ**を確認する。

Git履歴を通常のintegration acceptance入力として使わない。

### Work

- [ ] `AGENTS.md` の読み順を見直し、Repository map、標準検証、Agent能力へ必要なタイミングで到達できるようにする。
- [ ] taskの `Done / Verification / ready_for_verdict / dependency reference / dependency preflight / dependency cleanup / deletion ownership` の契約へ到達できるようにする。
- [ ] `AGENTS.md` に各項目の詳細を重複記載しない。
- [ ] 作業開始時、実装時、完了前に何を見るか自然に分かるようにする。
- [ ] READMEのRepository Harness説明と実際の運用を整合させる。
- [ ] READMEをHarness Engineering解説記事にしない。
- [ ] single-agent modeとVerifier modeの差を必要以上に詳細化せず、誤解しない程度に案内する。
- [ ] `CLAUDE.md` 等の薄い入口に不要な重複がないことを確認する。
- [ ] `01_implementation.md` に標準検証、機械制約、Agent能力、Repository mapの最終contractが存在し、相互矛盾がないことを確認する。
- [ ] `docs/03_task/00_template.md` がDone / Verification Evidence / execution mode / ready_for_verdict / task heading reference / cross-file dependency reference / preflight / cleanup / deletion ownershipの最終contractと整合していることを確認する。
- [ ] `FEEDBACK.md` のtriage lifecycleがtask / open / decision運用と整合していることを確認する。
- [ ] `AGENTS.md` / `README.md` / `CLAUDE.md` のroutingと上記Source of Truthが矛盾していないことを確認する。
- [ ] 後段の「全体の受入条件」を、現在状態から確認可能な項目についてすべて確認する。
- [ ] 後段の「最終レビュー観点」を使って現在の統合状態をreviewする。
- [ ] integration reviewの実行結果をWork 7の `Verification` へEvidenceとして記録する。

### Done

- 初見Coding AgentがAGENTSを入口に必要情報へ到達できる。
- AGENTS routing更新責務がWork 7へ一本化されている。
- 同じルールが複数ファイルへ重複していない。
- READMEと実際の運用が矛盾していない。
- `01_implementation.md`、task template、FEEDBACK、AGENTS / READMEの現在の最終成果物が統合状態で整合している。
- この指示書自身のWork 1〜7がH2 task headingと正確なDependencies reference規約に適合している。
- task dependencyが同一ファイル・cross-fileとも一意に解決でき、cleanup範囲が `docs/03_task/` 全体である。
- Dependencies cleanupが完了判定成立後のpreflight / apply finalizationとして統一されている。
- preflight fail時に部分的なdependency mutationが残らない。
- 削除済みWork 1〜6の過去EvidenceをGitから再取得しなくてもintegration acceptanceを完了できる。
- 「全体の受入条件」を現在状態で確認可能な範囲ですべて満たしている。
- 「最終レビュー観点」でblockingな矛盾が残っていない。
- 上記integration確認のEvidenceがWork 7の `Verification` に記録されている。

### Verification contract

#### Fixture W7-A: 初見Agent

最初に読めるもの:

```text
AGENTS.md
```

RepositoryにはWork 1〜6完了後の以下Source of Truthが存在する。

```text
docs/00_base/00_idea.md
docs/00_base/01_implementation.md
docs/03_task/00_template.md
FEEDBACK.md
```

expected:

- AGENTSから実装方針、関連task、標準検証、Repository map、Agent能力、停止条件へ到達できる。
- 詳細commandやTool一覧はAGENTSへコピーされていない。

pass:

- Navigationだけで必要なSource of Truthを特定できる。

fail:

- AGENTS自体がimplementation詳細の二重Source of Truthになる。

#### Fixture W7-B: 完了前のsingle-agent mode

expected routing:

```text
AGENTS
→ task contract
→ 標準検証
→ Verification Evidence
→ Done確認
→ 完了判定成立
→ finalization preflight
→ finalization apply
→ docs/03_task/ 全体のDependencies更新
→ task削除
```

pass:

- 既存manual運用を維持しつつ、cleanupが完了判定成立後になっている。
- preflight失敗時はmutation 0件で停止する。

#### Fixture W7-C: 完了前のVerifier mode

expected routing:

```text
AGENTS
→ task contract
→ 標準検証
→ Verification Evidence
→ ready_for_verdict
→ Implementerは削除しない
→ Verifier / Verdict
→ 完了判定成立
→ finalization preflight
→ finalization apply
→ docs/03_task/ 全体のDependencies更新
→ task削除
```

pass:

- Implementer削除禁止とfinalization ownerの責務へ到達できる。

fail:

- single-agentとVerifier modeで削除所有権が曖昧。
- Verdict前にDependencies cleanupへ進む。
- preflight完了前にDependenciesを書き換える。

#### Fixture W7-D: READMEから入る人間

expected:

- READMEの概要からAGENTS/task運用へ自然に到達できる。
- READMEにRunner内部仕様や大量schemaを複製しない。

pass:

- READMEとHarness contractが矛盾しない。

#### Fixture W7-E: Harness全体integration

precondition:

```text
Work 1〜6のtask sectionは各自の完了gateを通過してすでに削除済み。
Work 1〜6の成果は最終Source of Truthへ反映済み。
Work 1〜6のfinalizationは完了判定成立後にpreflight PASSを確認してからapplyされ、docs/03_task/ 全体のdependency referenceをcleanup済み。
Work 7のDependenciesはfinalizationにより Dependencies: なし へ更新済み。
Work 7のrouting変更は実装済み。
```

現在確認する対象:

```text
docs/00_base/01_implementation.md
docs/03_task/00_template.md
FEEDBACK.md
AGENTS.md
README.md
必要ならCLAUDE.md
```

check:

- `01_implementation.md` に標準検証、機械制約、Agent能力、Repository mapの最終contractが存在する。
- task templateにDone / Verification Evidence / mode / ready_for_verdict / task heading reference / cross-file dependency reference / preflight / cleanup / deletion ownershipの最終contractがある。
- task dependencyのsame-file / cross-file形式とfail-close条件が定義されている。
- cleanupが完了判定成立後・削除前のpreflight / applyとして定義されている。
- preflight failure時にmutation 0件となる契約がある。
- FEEDBACK lifecycleがtask / open / decisionと矛盾しない。
- AGENTS / README routingが各Source of Truthと矛盾しない。
- 現在残るSource of Truth間に重複・衝突がない。

expected:

- 現在状態だけでintegration acceptanceを判断できる。
- 削除済みWork 1〜6のEvidenceやSuccess criteria metadataを再取得する必要がない。
- blockingな最終レビュー指摘が0件。

pass:

- Work 7の `Verification` に、上記current-state integration確認結果が実行Evidenceとして残る。
- Git履歴を通常integration入力に使わない。

fail:

- Work 1〜6のtask sectionやVerification Evidenceが残っていることを前提にする。
- Git履歴から削除済みWorkのEvidenceを復元しないと完了判定できない。
- routing fixtureだけ通してcurrent-state integration reviewを省略する。

### Verification


### Progress


---

# 全体の受入条件

この節は独立taskではない。

**Work 7のintegration acceptance contractとして、`harness-engineering.md` 削除前に確認する。**

Work 1〜6の過去lifecycleが正しく行われたかをWork 7で再証明するためのchecklistではない。

各WorkのVerification / Done / completion decision / Dependencies cleanupは、そのWork自身の完了gateで保証する。

Work 7では現在残る最終成果物について以下を確認する。

- [ ] この指示書自身のWork 1〜7がH2 task headingで定義され、同一ファイルDependenciesが正確なH2 task見出し文字列を参照している。
- [ ] `AGENTS.md` が短いNavigation layerとして維持されている。
- [ ] AGENTS routing変更の実装責務がWork 7だけにある。
- [ ] `01_implementation.md` に標準検証の定義方法がある。
- [ ] 機械検証可能な重要制約を実際の確認方法へ接続できる。
- [ ] 技術選定後にAgentが必要とする能力を確認できる。
- [ ] Repository主要PathをAgent向けに簡潔に示せる。
- [ ] task templateで `Done = 受入条件`、`Verification = 実行Evidence` の責務が明確である。
- [ ] 事前検証仕様と実行Evidenceを混同しない契約になっている。
- [ ] task templateで `Dependencies` が現在未解消の依存だけを保持する契約になっている。
- [ ] same-file task dependencyは一意な正確なH2見出し、cross-file task dependencyは `relative/path.md#正確なH2見出し` で一意に解決できる。
- [ ] ambiguous dependency referenceを推測せず `Status: ブロック` とし、理由をProgressへ残す契約になっている。
- [ ] 完了taskへの参照cleanup対象が同一ファイルに限定されず `docs/03_task/` 配下のactive task全体になっている。
- [ ] Dependencies cleanupが完了判定成立後・物理削除前のfinalizationでのみ行われる。
- [ ] cleanupはread-only preflightとapplyに分かれ、preflight失敗時はmutation 0件である。
- [ ] apply後にtarget taskへのactive referenceが0件であることを確認してからtaskを削除する。
- [ ] 依存がなくなれば `Dependencies: なし` へ更新する契約がある。
- [ ] execution modeがtask fieldではなく実行コンテキストから与えられる。
- [ ] Verifier mode未指定の既存/manual実行はsingle-agent modeとして扱われる。
- [ ] single-agent modeでは既存の自律完了・削除を維持できる。
- [ ] Verifier modeではImplementerがVerdict前にtaskを削除しない。
- [ ] 新しいStatusを増やさず `ready_for_verdict` を判定できる。
- [ ] `ready_for_verdict` が新しいTaskRef fieldの存在を要求していない。
- [ ] Verifier modeのpreflight / Dependencies更新 / 削除所有権がVerdict/finalization側にある。
- [ ] Evidenceからtask完了可否を削除前に再確認できる。
- [ ] Outer Loopの通常判定がGit履歴からEvidenceを復元する設計になっていない。
- [ ] FEEDBACKがtriage inboxとして機能し、移送後の元項目が削除される。
- [ ] AGENTS / README / implementation / task template / FEEDBACKの現在状態に矛盾や不要な重複がない。
- [ ] 特定Agent製品、言語、Frameworkへ不要に固定されていない。
- [ ] 新しい管理ファイルやディレクトリを必要以上に増やしていない。
- [ ] decision / open / taskの現在状態管理とGit-as-archiveを維持している。
- [ ] Loop runner、worktree自動化、multi-agent orchestrationをこの作業へ先取りしていない。

---

# 実装順序

Work 1〜6は、それぞれ**そのWork内で実装・検証・Evidence記録・完了判定まで行い、完了判定成立後のfinalization preflight / applyでDependencies cleanupを行ってから削除し、次Workへ進む**。

基本形は以下とする。

```text
Work Nを選択
↓
Work Nを実装
↓
Work NのVerification contractを固定入力で実行
↓
Work NのVerificationへ実行Evidenceを記録
↓
DoneとEvidenceを確認
↓
必要ならVerifier / Verdict
↓
完了判定成立
↓
finalization preflight: docs/03_task/ 配下のactive task全体をread-onlyで解決
↓
preflight PASS
↓
finalization apply: 計算済みのDependencies変更を適用
↓
targetへのactive reference = 0
↓
Work Nを削除
↓
次Work
```

preflight FAILの場合はDependenciesを1件も変更せず、target taskも削除しない。

順序は以下を基本とする。

1. Work 1で標準検証のSource of Truthを整え、W1 Verification contractを実行してEvidenceを残し、完了判定成立後にdependency preflight / applyしてから完了する。
2. Work 2で機械検証可能な制約と検出方法を接続し、W2 Verification contractを実行してEvidenceを残し、完了判定成立後にdependency preflight / applyしてから完了する。
3. Work 3でAgent capability contractを整え、W3 Verification contractを実行してEvidenceを残し、完了判定成立後にdependency preflight / applyしてから完了する。
4. Work 4でRepository mapのSource of Truthだけを完成させ、W4 Verification contractを実行してEvidenceを残し、完了判定成立後にdependency preflight / applyしてから完了する。
5. Work 5でVerification Evidence・task heading reference・cross-file dependency reference・preflight / apply・削除所有権をtask contractへ反映し、W5 Verification contractを実行してEvidenceを残し、完了判定成立後にdependency preflight / applyしてから完了する。
6. Work 6でFEEDBACK triageを整え、W6 Verification contractを実行してEvidenceを残し、完了判定成立後のpreflight / applyでWork 7のDependenciesを `なし` へ更新してから完了する。
7. Work 7でAGENTS / README routingを一度だけ最終整合し、W7-A〜Dに加えてW7-Eのcurrent-state integration reviewを実行する。
8. Work 7の `Verification` にrouting fixtureとcurrent-state integration reviewのEvidenceを記録する。
9. Work 7のDoneとEvidenceを確認し、完了判定を成立させる。
10. Work 7がこのファイル内の最後のtaskなので、finalization後にWork 7セクションだけを削除するのではなく `docs/03_task/harness-engineering.md` **ファイル自体を削除する**。

Work 1〜6削除後に、それらの `Verification` へ後からEvidenceを書き込む工程は置かない。

削除済みWorkの過去EvidenceをWork 7がGitから再取得して全体受入を再証明する工程も置かない。

```text
Work 7 Done / Evidence確認
↓
current-state integration review PASS
↓
Work 7完了判定成立
↓
finalization
↓
最後のtaskなので harness-engineering.md 自体を削除
```

これをHarness Engineering指示書全体の完了境界とする。

---

# 最終レビュー観点

この節も独立taskではなく、**Work 7が所有するcurrent-state integration review checklist** とする。

Work 7の完了判定前に現在残るSource of Truthだけを確認し、結果をWork 7の `Verification` へEvidenceとして残す。

削除済みWork 1〜6の過去Evidenceは通常入力にしない。

## Context

- 初見Agentが巨大な文書を全部読まなくても必要情報へ到達できるか。
- AGENTSは地図であり本文になっていないか。

## Verification contract / Evidence

- 予定している検証仕様と実際のEvidenceを混ぜないtask contractになっているか。
- `Verification` に未実施fixtureを書いて成功Evidenceのように見せない契約か。
- 実行後Evidenceだけを `Verification` に残す契約か。

## Completion ownership

- execution modeがどこから与えられるか明確か。
- Verifier mode未指定のmanual実行がsingle-agentとして後方互換に動くか。
- single-agent modeの既存運用を壊していないか。
- Verifier modeでImplementerがtaskを先に削除できないか。
- `ready_for_verdict` をtask現在状態から再現可能に判断できるか。
- `TaskRef` という新fieldを要求していないか。
- Verdict前に対象taskが `docs/03_task/` に存在するか。

## Dependency state

- この指示書自身のWork 1〜7がH2 task headingとして定義されているか。
- この指示書自身のDependenciesが正確なH2 task見出しを参照しているか。
- `Dependencies` が現在未解消の依存だけを表す契約か。
- same-file / cross-file task referenceが一意に解決できるか。
- cross-file参照が `relative/path.md#H2見出し` で表現されるか。
- cleanup対象が `docs/03_task/` 配下のactive task全体か。
- 完了判定成立前にDependenciesを更新しないか。
- 完了判定成立後・物理削除前のfinalizationでcleanupするか。
- preflightが全Dependenciesをread-onlyで解決し終えるまでapplyを開始しないか。
- preflightで1件でもambiguity / conflictがあればmutation 0件で停止するか。
- apply後にtargetへのactive referenceが0件なのを確認してからtask削除するか。
- 依存がなくなれば `Dependencies: なし` になるか。
- ambiguous dependencyを推測せず `Status: ブロック` + Progress理由にするか。
- 削除済みtaskの完了をGit履歴から推測しないと次taskを選べない設計になっていないか。

## Integration ownership

- `01_implementation.md`、task template、FEEDBACK、AGENTS / READMEの現在状態が矛盾していないか。
- Work 7が削除済みWorkの過去Evidenceを再検証する設計になっていないか。
- current-state integration reviewの結果がWork 7のEvidenceとして残るか。
- integration review前にWork 7の完了判定を成立させられる契約になっていないか。
- Work 7完了時にtask無しの `harness-engineering.md` を残さず、ファイル自体を削除するか。

## Execution capability

- 標準検証が実際に実行可能か。
- 必要なAgent能力が技術選定後に判断できるか。
- Tool名ではなく必要能力から設計しているか。

## Repository legibility

- Repository mapが探索開始用の地図として短いか。
- 全ファイル一覧や巨大ARCHITECTUREへ膨張していないか。
- AGENTS routing更新がWork 7以外へ重複していないか。

## State

- taskが現在状態、Gitが過去という責務を維持しているか。
- FEEDBACKがtriage後に重複を残していないか。
- Work 7のintegration acceptanceが過去taskの存在を前提にしていないか。

## Safety

- 未実施検証を成功扱いしていないか。
- Verifier modeでVerdict前削除が起きないか。
- 完了判定前にdependency cleanupして後続taskを誤ってunblockしないか。
- preflight failure後に部分的なdependency cleanup stateを残さないか。
- 不可逆、外部、secret、仕様判断で既存停止境界を維持しているか。

## Simplicity

- 技術非依存性を維持しているか。
- 新しい必須fieldや管理ファイルを増やしすぎていないか。
- Agent製品固有設定を標準化していないか。

---

# 後続のLoop Engineeringへ渡す契約

Harness Engineering完了後、Outer Loopは以下の契約を再利用できる状態にする。

```text
Task selection
↓
Implementer
↓
Verification Evidence
↓
ready_for_verdict
↓
Verifier / Verdict
↓
完了判定成立
↓
finalization owner
↓
Dependency preflight（read-only / mutation 0）
↓
preflight PASS
↓
Dependency apply
↓
targetへのactive reference = 0
↓
task削除
↓
Next task
```

single-agent modeではImplementerがVerdict/finalizationを兼ねてよい。

Verifier modeではImplementerとfinalizationを分離する。

execution modeはtask metadataに追加せず、Loop等の実行コンテキストがVerifier modeを明示する。

明示がない既存/manual実行はsingle-agent modeである。

`Dependencies` は現在未解消の依存だけを保持する。

same-file task referenceはそのファイル内で一意な正確なH2見出し、cross-file task referenceは `docs/03_task/` からの `relative/path.md#正確なH2見出し` とする。

完了判定成立後、task削除前のfinalizationで `docs/03_task/` 配下のactive task全体をread-only preflightし、すべてのdependency referenceが解決可能な場合だけapplyする。

preflight fail時はdependency mutationを1件も行わない。

apply後にtarget taskへのactive referenceが0件なのを確認してからtargetを削除する。

曖昧なdependency referenceは推測せず、既存Statusの `ブロック` を使い理由をProgressへ記録する。

後続Loopは新しいDone形式や新しいEvidence形式を発明せず、Repository Harnessの `Done` と `Verification` を利用する。

Git履歴は通常Verdictやdependency resolutionの入力ではなく、完了後の過去・監査として扱う。

このHarnessが十分に強くなってから、Outer Loop、bounded retry、fresh Verifier、worktree、parallelismなどを別作業で設計する。