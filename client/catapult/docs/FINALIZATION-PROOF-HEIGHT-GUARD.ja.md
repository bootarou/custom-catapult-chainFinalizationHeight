# proof同期の高さ逆転ガード

> 2026-11: 本ブランチの修正は、上流でレビューを経た版（symbol/symbol#2233、`784a84eeb`、1.0.3.10）に置き換えた。`main` には `acd081517` として取り込み済み。本ブランチはイメージ `1.0.3.9-cf1-ebp-fpg` のソース記録としてタグ `archive/finalization-proof-height-guard` で保存する。

## 対象と状態

- 対象: 非PQC `custom-catapult-chainFinalizationHeight`
- 基準コミット: `313145613557b470ddc7fb9781e0f72dd2c0a202`
- 2026-10-07時点でリモートの `main` と `feat-empty-block-policy` は同じコミット。
- 作業ブランチ: `fix/finalization-proof-height-guard`
- コードと回帰テストを追加。C++ビルド・単体テスト・イメージ作成は実施済み（下記「確認結果」）。実スケジューラーを通す統合試験は未実施。

## 修正

`FinalizationProofSynchronizer::calculateRequestEpoch()`で、ローカルブロック高が保存済みproofの高さより低い間は今回の要求を見送る。

非ゼロの `unfinalizedBlocksDuration` では、ローカルブロック高より先のproofを保存できる。次回の要求判定で符号なしの高さを減算するとアンダーフローし、未取得ブロックを必要とするproofの検証へ進む可能性がある。ガードはその減算より前に置く。

先行proofの保存自体は維持する。戻り値は既存の要求見送りを使い、同期処理は `Neutral` で完了する。スケジューラーの例外処理を一律に握り潰す変更はしない。

## 追加した回帰テスト

`FinalizationProofSynchronizerTests.cpp`:

- 高さ99／確定高100で、閾値0と5の両方が要求・検証・保存を見送る。
- 同一同期インスタンスで99→100→104→105へストレージを進める。
- 閾値5に達した105でepoch 7／高さ120のmock proofを取得・検証・保存する。
- その後は確定高120が先行するため、再び安全に見送る。

検証コールバックはmockであり、暗号学的に有効なproofを生成するテストではない。実スケジューラーの停止・再開を通す統合試験は未実施。

## リリース前の確認

1. [済] 基準コミット上で新規テストを実行し、ガードなしでは失敗することを確認する。
2. [済] ガードを適用して `FinalizationProofSynchronizerTests.*` と既存finalizationテストを実行する。
3. [未] 実保存層・スケジューラー経路と、初期同期中の再起動なしの復帰を検証する。
4. [済] イメージは新しいタグでビルドし、ソースコミットとdigestを記録する。既存の `1.0.3.9-cf1-ebp` に修正が入ったものとして扱わない。

## 確認結果（2026-10-08）

ビルド環境: `symbolplatform/symbol-server-build-base:ubuntu-gcc-15-skylake`

- ガードなし（`FinalizationProofSynchronizer.cpp` のみ基準コミットに戻す）: 新規2テストが失敗。高さ99／確定高100でproofを要求・検証・保存し `Success` を返す。
- ガードあり: `FinalizationProofSynchronizerTests` 24件すべて成功。`tests.catapult.finalization` 全体は533件成功、1件失敗。失敗した `FinalizationConfigurationTests.CanLoadConfigFromResourcesDirectory` は、ビルドディレクトリの `resources` に `config-finalization.properties` が無いことによる環境要因で、本修正とは無関係。

## イメージ

- `nftdrive/bnl-catapult-server:1.0.3.9-cf1-ebp-fpg`
- digest: `sha256:c91c88ae90ac71d5fdffd5b3b51013776ac387c26ba037a9c98ccec0f0dcab72`
- ソースコミット: `324e3ffb34452c1090135c7741916023f8f396ab`（ラベル `org.opencontainers.image.revision`）
- 構成: `1.0.3.9-cf1-ebp` をベースに `lib/libextension.finalization.so` だけを差し替え。`release-public` で全体をビルドした結果と `cf1-ebp` を比較し、`/usr/catapult` の `bin`・`lib`・`deps` 115ファイル中、差分はこの1ファイルのみであることを確認済み。

この変更は高さ逆転による要求判定に限定される。ロールバックとの競合や、別原因の同期停止まで解決済みとはしない。
