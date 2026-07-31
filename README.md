# CalmSync — TaskChute for Agents 配布用

AI エージェントにタスクシュートサイクルを回させる Windows アプリ、
**TaskChute for Agents** のインストーラを置いている場所です。

**ここにソースコードはありません。** 配布物（インストーラ）だけを置いています。

## 入れる

[Releases](../../releases/latest) から `TaskChute-for-Agents-<バージョン>-setup.exe` を
ダウンロードして、そのまま実行してください。

- **署名していないため、初回に Windows SmartScreen が警告を出します。**
  「詳細情報」→「実行」で進めてください
- 既に入っている場合は、同じ手順で上書きするとそのまま更新になります。
  設定やデータは消えません

## 更新

アプリの 設定 → アプリ情報 に「更新を確認」があります。
新しいバージョンが出ているとお知らせします。

## 動作環境

Windows 10 / 11（x64）。

エージェントを実際に走らせるには、使う CLI（既定は
[Claude Code](https://claude.com/claude-code) の `claude`）が PATH に通っている必要があります。
