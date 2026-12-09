# HTCondor 構築・利用ガイド

研究室の PC で計算資源を共有し、別の PC で解析ジョブを実行するための日本語マニュアルです。Ubuntu 22.04・24.04 LTS（amd64）と HTCondor 25.0 系を対象としています。

**[Web 版を読む](https://nha6ki.github.io/htcondor-lab-guide/)** ・ [全10編・付録6件と実行例をダウンロード（ZIP）](https://nha6ki.github.io/htcondor-lab-guide/manual.zip)

## 内容

- **導入編（第1〜4編）**　プール管理用PCの設定、参加PCの追加、管理者による受け入れ
- **実践編（第5〜10編）**　ジョブの投入、共有ストレージと Python 環境の構築、PyTorch、MATLAB、DAGMan
- **付録**　コマンド、設定、トラブルシューティング、ネットワーク

## 原稿とサイトの更新

[guide-source.zip](guide-source.zip) に Markdown 原稿、実行例、Web 版のビルドに必要なファイルを収録しています。展開後、Node.js 24 と Python 3 のある環境で次のコマンドを実行します。

```bash
npm ci
npm run build
npm run preview
```

原稿は `guide/` 内で編集します。更新時は `package.json` が ZIP の直下にある構成を維持してください。main ブランチの更新時に GitHub Actions がサイトをビルドし、GitHub Pages に公開します。

## ライセンス

© 2026 [Haruki Niwa](https://nha6ki.github.io/)

本ガイドの本文・図表、サンプルコード、HTCondor Pool Status、Web サイトのコードには [MIT License](LICENSE) を適用します。第三者の著作物には各提供元のライセンスが適用されます。
