# untitled-sound-virtual-live

プロジェクトセカイのサウンド（sound）のうち、virtual_liveのアセットを配置するリポジトリ。

## 中身

公式アセット（アセットバージョン7.1.0.95時点、全21バンドル）から抽出した音声を、バンドル単位のフォルダに配置しています。

- バンドル名のフォルダへ、そのバンドルに含まれる音声ファイルをそのままの名前で置いています
- `bundles/`フォルダに、バンドル本体（復号済みのファイル）もそのまま置いています
- `index.json`に、全ファイルのパス・SHA-256・サイズ・寸法の一覧があります
- `repo.json`に、このリポジトリの種別とURLの組み立て方が書いてあります

配信はGitHub Pages経由です（https://untitled-world.github.io/untitled-sound-virtual-live/）。
