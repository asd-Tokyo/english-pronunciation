# English Pronunciation Lab

高校英語教育における個別の音読練習・発音改善を支援する、オープンソースの教育用Webアプリケーションです。

## アプリケーション

https://asd-tokyo.github.io/english-pronunciation/

## 開発目的

学習者が任意の英文を用いて音読練習を行い、音素レベルの発音評価を参考にしながら、自律的に発音を改善できる学習環境の構築を目的としています。

## 主な機能

- 任意の英文入力
- 模範音声の再生
- 模範音声の選択
- 再生速度の調整
- 20秒・60秒・120秒・180秒の録音
- 録音音声の再生
- AIによる発音評価
- 単語別・音素別の評価表示
- 日本語による発音改善のヒント
- 評価データの詳細表示
- XGA相当の画面を考慮したコンパクトな画面構成

## 技術構成

- HTML / CSS / JavaScript
- OpenPronounce
- Wav2Vec2
- ONNX Runtime Web 1.22.0
- CMU Pronouncing Dictionary
- Web Speech API
- MediaRecorder API
- GitHub Pages

## 動作環境

マイクへのアクセスおよび必要なWeb APIに対応したブラウザが必要です。

すべての端末での動作を保証するものではありません。

初回のモデル取得にはインターネット接続が必要です。完全なオフライン動作は現在のところ保証していません。

## ライセンス

本アプリケーションの自作部分は、GNU Affero General Public License Version 3（AGPL-3.0）の下で公開します。

詳細は以下を参照してください。

- [LICENSE](LICENSE)
- [Third-Party Notices](THIRD_PARTY_NOTICES.md)
- [Privacy Policy](PRIVACY.md)

第三者のソフトウェア、音声モデル、発音辞書については、それぞれのライセンスが適用されます。

## 注意事項

本アプリケーションは試験公開版です。

発音評価の結果は形成的評価および自己学習の参考値として使用することを想定しています。

評価値を単独で成績判定等に使用することは推奨しません。

長時間の録音・採点については、端末の処理能力やメモリ容量によって正常に動作しない場合があります。

## 謝辞

本アプリケーションはOpenPronounceをはじめとするオープンソースプロジェクトを利用して開発しています。

OpenPronounceおよび関連プロジェクトの開発者に感謝します。

本アプリケーションはOpenPronounceの公式製品ではありません。
