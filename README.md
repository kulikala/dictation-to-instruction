# dictation-to-instruction

dictation-to-instruction は、音声入力で入った日本語の指示を、タイプした指示文の形に整えるエージェント向けのスキルです。Claude Code と Claude のアプリにはプラグインとして、スキルを読むほかのエージェントにはスキルとしてインストールできます。

音声入力の文字起こしは、句読点が話の間（ま）に打たれ、文末も話し言葉のまま残ります。依頼・質問・背景・許可の切れ目が分からないので、エージェントは指示を読み違えます。このスキルを使うと、エージェントは発話の中身を変えずに、次のように整えます。

- 句読点を意味の区切りに打ち直し、言いよどみと言い直しを消します。
- 文末を常体にします。依頼は「〜せよ。」「〜を作れ。」のような命令形、質問は「〜か？」、許可は「〜して良い。」、背景は「〜である。」にします。ためらいのある提案は命令にせず、ためらいの度合いを残します。
- 読み上げでカタカナになった英語の製品名や機能の名前（「ギットハブ」「プルリクエスト」）を、英語の綴り（GitHub、pull request）に戻します。
- 文脈から確実には分からない聞き取りの間違いは、直さずに残します。整えた指示文の後に、その語と訂正の候補を添えて、あなたに尋ねます。

整えた指示文を返すだけで、指示の作業は実行しません。

## 使用例

スラッシュコマンドに音声入力の発話を渡します。

```text
/dictation-to-instruction えーとさっきのレポートなんだけど、数字が古いままになってるので最新のデータで作り直してほしいです。あとグラフは、いらないです。表だけで良いです、それで終わったら、どこに置いたか教えてくれる？
```

エージェントは次の指示文を返します。

```text
さっきのレポートは、数字が古いままになっているので、最新のデータで作り直せ。グラフは不要。表だけで良い。終わったら、どこに置いたかを示せ。
```

聞き取りの間違いがありそうなときは、整えた指示文の後で尋ねます。たとえば「きのうの会議の木地起こしを要約して」と渡すと、「木地起こし」を残したまま、「文字起こし」のことかを確かめます。

## 主な用途

- 音声入力で話した指示を読み違えにくい指示文にし、あなたが確かめてから、エージェントに渡し直すか、続けて作業を頼みます。
- 音声入力の結果を `/dictation-to-instruction` で整え、返ってきた指示文を画面に出したり別のエージェントに渡したりするアプリやスクリプトから使います。返答には指示文の後に、聞き取りの間違いの確認が付くことがあります。

対象は日本語の指示文だけです。一般の文章の推敲、人に送るメッセージ、議事録には向きません。整えるよう頼んでいない音声入力の指示には、エージェントはこのスキルを使わず、指示のとおりに作業します。

## 対応環境

| 環境 | 対応 |
|---|---|
| Claude Code | 対応 |
| Claude のアプリ（Web・デスクトップ・スマホの claude.ai） | 未検証 |
| Cowork | 未検証 |
| Codex、Cursor、GitHub Copilot など、スキルを読むほかのエージェント | 未検証 |

スキルは指示のファイル1つで、スクリプトやほかのソフトウェアは必要ありません。

## インストール方法

スキルが2重に入らないように、方法は1つだけ選んでください。Claude Code やスキルを読むほかのエージェントでは、`npx skills add`・`gh skill install`・`npx openskills install` のどれでも同じスキルが入るので、手元にあるツールで選びます。`npx skills add` と `gh skill install` はホームフォルダに、`npx openskills install` は作業中のリポジトリにインストールします。Claude Code では、代わりにプラグインとしてもインストールできます。claude.ai と Cowork では、下の「5. Claude のアプリと Cowork」の方法を使ってください。

<details>
<summary>1. <code>npx skills add</code></summary>

[`skills` のコマンド](https://github.com/vercel-labs/skills)でインストールします。

```sh
# 新規インストール
npx skills add kulikala/dictation-to-instruction --skill '*' -g

# アップデート
npx skills update -g
```

`--skill '*'` でリポジトリのすべてのスキル（このリポジトリでは dictation-to-instruction だけ）を選び、`-g` でホームフォルダにインストールします。

</details>

<details>
<summary>2. <code>gh skill install</code></summary>

GitHub CLI の `gh skill` コマンド（プレビュー版の機能）でインストールします。

```sh
# 新規インストール
gh skill install kulikala/dictation-to-instruction --all --scope user

# アップデート
gh skill update --all
```

`--all` でリポジトリのすべてのスキルを選び、`--scope user` でホームフォルダにインストールします。

</details>

<details>
<summary>3. <code>npx openskills install</code></summary>

[OpenSkills](https://github.com/numman-ali/openskills) で作業中のリポジトリにインストールし、リポジトリの `AGENTS.md` にスキルの一覧を書き込みます。

```sh
# 新規インストールと AGENTS.md への書き込み
npx openskills install kulikala/dictation-to-instruction -y
npx openskills sync -y

# アップデートと AGENTS.md への書き込み
npx openskills update
npx openskills sync -y
```

`-y` は確認を省きます。

</details>

<details>
<summary>4. Claude Code のプラグイン</summary>

Claude Code の中で、次の2つのコマンドを実行します。1つ目でこのリポジトリをプラグインのマーケットプレイスとして登録し、2つ目でプラグインをインストールします。

```text
/plugin marketplace add kulikala/dictation-to-instruction
/plugin install dictation-to-instruction@dictation-to-instruction
```

最新のバージョンにアップデートするには、ターミナルで次のコマンドを実行し、Claude Code を起動し直します。

```sh
claude plugin marketplace update dictation-to-instruction
claude plugin update dictation-to-instruction@dictation-to-instruction
```

インストールの2つのコマンドの代わりに、[kulikala/skills](https://github.com/kulikala/skills) のマーケットプレイスからもインストールできます。同じ作者のほかのプラグインもこのマーケットプレイスから入れられます。

</details>

<details>
<summary>5. Claude のアプリと Cowork</summary>

claude.ai（Web）かデスクトップアプリで **Customize > Plugins** を開き、**Add > Add marketplace** に `kulikala/dictation-to-instruction` を入力して、dictation-to-instruction をインストールします。プラグインは claude.ai のアカウントに入るので、同じアカウントでサインインしたスマホのアプリと Cowork にもインストールされます。

</details>

## 使い方

スラッシュコマンドの後に、音声入力の発話を続けて渡します。

```text
/dictation-to-instruction <発話>
```

Claude Code のプラグインとしてインストールしたときは、スラッシュコマンドの名前に、プラグインの名前が前に付きます。

```text
/dictation-to-instruction:dictation-to-instruction <発話>
```

スラッシュコマンドを使わずに、「音声入力の指示を整えて」のように頼んでも使えます。

整えた指示文のとおりに作業も進めてほしいときは、発話とは別に、そう頼んでください。

## スキルを読み込めない環境で使う

アプリから手元のモデルを直接使う場合など、スキルを読み込めない環境でも、音声入力の文字起こしを整えられます。[`prompts/system-prompt.md`](prompts/system-prompt.md) の内容をシステムプロンプトとして渡し、文字起こしをユーザーのメッセージとして渡してください。モデルは整えた指示文だけを返します。

## 開発者ガイド

依頼を「〜せよ。」の形にすることのように、メンテナーが意図して決めたスキルの制約は、[`docs/agreed-constraints.md`](docs/agreed-constraints.md) にあります。スキルを変えるときは、ここにある制約を保ってください。新しく制約を決めたら、このファイルに追加してください。

## ライセンス

[MIT](LICENSE)
