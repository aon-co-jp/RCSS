{"message":"Not Found","documentation_url":"https://docs.github.com/rest/repos/contents#get-repository-content","status":"404"}
## Versionless API の方針 / Versionless API policy (2026-11-25)
**日本語**: このリポジトリのAPIは **Versionless**(URL・パッケージ名に `v1` 等を付けず、互換性を壊さず足すだけで進化させる)。欄は足すだけ・足す欄は省略可能・知らない欄は無視・名前変更は新名を足して旧を非推奨に(期限は既定で6か月以上、使用0を確認してから削除)・enumは未知の値を許容・安全上の緊急修正は例外。既存の `.v1` は呼び出し側を壊さないよう当面残し、版なしの別名を追加して段階的に畳む。詳細・出典は [`runo/API-POLICY.md`](https://github.com/aon-co-jp/runo/blob/main/API-POLICY.md) 末尾。適用はこれから順に行う。
**English**: This repository's APIs are **Versionless**: no `v1` in URLs or package names; evolve by adding only, without breaking compatibility. Only add fields, new fields are optional, ignore unknown fields, rename by adding the new name and deprecating the old (default deadline 6 months or more, remove only after confirming zero use), tolerate unknown enum values, emergency security fixes are the exception. Existing `.v1` names stay for now so callers do not break; a versionless alias is added and `.v1` is retired in stages. Details and sources: the end of [`runo/API-POLICY.md`](https://github.com/aon-co-jp/runo/blob/main/API-POLICY.md). Rollout is step by step.

## API 方針: REST 全廃・gRPC / Connect へ
**日本語**: このリポジトリでは **REST API を新規に作らない**。ブラウザ・`curl` から呼ぶ API は **Connect の単純呼び出し**(`POST /<パッケージ>.<Service>/<Method>`、`content-type: application/json`)、サービス間は **gRPC / gRPC-web**。GraphQL は読み取り専用。既存の REST は触るときに移し、移したら旧経路は消す。JSON は RJSON(`from_str_secure` / `parse_secure`)で読む。例外は相手の規格が形を決めるもの(ACME、OAuth/OIDC のコールバック、第三者の Webhook、ヘルスチェック、静的ファイル、OTLP)のみ。迷ったら Connect。正本は [`runo/API-POLICY.md`](https://github.com/aon-co-jp/runo/blob/main/API-POLICY.md)。
**English**: This repository **does not add new REST APIs**. APIs called from browsers or `curl` use **Connect unary calls** (`POST /<package>.<Service>/<Method>`, `content-type: application/json`); service-to-service calls use **gRPC / gRPC-web**. GraphQL is read-only. Existing REST is migrated when touched and the old route is removed. Read JSON with RJSON (`from_str_secure` / `parse_secure`). Exceptions are only shapes dictated by someone else's standard (ACME, OAuth/OIDC callbacks, third-party webhooks, health checks, static files, OTLP). When in doubt, use Connect. Source of truth: the link above.

## 完成まで作り切る方針 / Finish everything policy (2026-11-27)
**日本語**: 全リポジトリで、**未確認は自動で確認し、未実施は実施し、未了は完成させる**(確認を求めず進める)。使用頻度が低いと判断される機能や、**1から作り直す大規模開発になる内容でも、やめずに最後まで開発・TEST・DEBUGする**(別の方式で済ませない、後回しにしない)。進め方: 調査(英語・日本語の検索とGitHub) → 設計 → 実装 → 実機/実データで確認 → 失敗は原因を直して再試験 → README・CLAUDE・PORTING・POLICY を日英で更新 → push。「できた」と書くのは実測した範囲だけ、確認できなかった所は「未確認」と正直に書く。例外(確認を取る): 元に戻せない削除、秘密の公開、所有者の認証・決済・実機操作が要るもの、利用者のシステム設定の変更。
**English**: In every repository, **verify what is unverified, do what is not yet done, and finish what is unfinished** automatically, without asking. Even features that look rarely used, or work that means **a large rewrite from scratch, are developed, tested and debugged to the end** (no substituting another approach, no postponing). Method: research (English and Japanese search plus GitHub) -> design -> implement -> verify on real devices or data -> fix causes and retest on failure -> update README, CLAUDE, PORTING and POLICY in Japanese and English -> push. Write "done" only for what was measured, and say "unverified" honestly for the rest. Exceptions that still need confirmation: irreversible deletions, publishing secrets, anything needing the owner's authentication, payment or real-device actions, and changes to the user's system settings.
## 2026-12-04 serialize モジュールの公開漏れを修正 / Exported the serialize module

**日本語**: `src/serialize.rs`(`Vec<Rule>` を CSS の文字列にする)が `lib.rs` に宣言されておらず使えませんでした。公開しました。`cargo test` は49件成功。pl2pl の `--css rcss` / `--ui rbootstrap` が使います。

**English**: `src/serialize.rs` (turns `Vec<Rule>` into CSS text) was not declared in `lib.rs` and could not be used; it is now exported. 49 tests pass under `cargo test`. Used by pl2pl `--css rcss` / `--ui rbootstrap`.

## Web runtime selection / Web実行方式

Dynamic, request-dependent pages run on the native server with Hyper + Tokio. Static output, client-side interactive rendering and offline work use Rust WASM. Serve static HTML first and activate WASM only for interactive components. Reaxt `RenderMode::Auto` selects SSR for pages without interaction markers, hydration for event-marked pages and islands for island-marked pages; explicit route settings take precedence. RPoRea and RFaRea use the same server/client split. RHTML, RCSS, RJavaScript, RTypeScript and RBootStrap remain runtime-neutral parsers or generators. No REST APIs.

動的でリクエストごとの情報を使うページは、ネイティブサーバー上のHyper + Tokioで実行します。静的出力、ブラウザーでの対話描画、オフライン処理にはRust WASMを使います。静的HTMLを先に返し、対話部品に限ってWASMを起動します。Reaxtの`RenderMode::Auto`は操作属性のないページではSSR、イベント属性があるページではHydration、Island属性があるページではIslandsを選びます。ルートでの明示設定を優先します。RPoReaとRFaReaも同じサーバー・クライアント分担を使います。RHTML、RCSS、RJavaScript、RTypeScript、RBootStrapは実行環境に依存しないパーサーまたは生成器として保ちます。REST APIは実装しません。

## RCSS — migration checklist / 移行時の確認

Parse a rule with duplicate declarations. Compare declaration order and errors before checking the computed style in a browser.

同じプロパティを複数回宣言した規則を解析します。宣言順とエラーを比較してからブラウザーの計算済みスタイルを確認します。

Record the revision, environment, expected and actual results. / 対象コミット、環境、期待値、実測値を記録します。

## RCSS — proposed migration trial / 移行試験案

Compare build-time utility extraction with scoped styles on two components sharing a class name. Include a class chosen at runtime.

Check style leakage, missing dynamic classes and compressed CSS size before selecting a default.

同名クラスを持つ2部品でビルド時のユーティリティ抽出とスコープ付きスタイルを比較します。実行時に選ぶクラスも含めます。

スタイルの漏れ、動的クラスの欠落、圧縮後の CSS サイズを調べてから標準方式を決めます。

[Reaxt](https://github.com/aon-co-jp/Reaxt/blob/main/HYBRID.md) · [Rnpm](https://github.com/aon-co-jp/Rnpm)

## Open choice / 未決の選択肢

Utility classes reuse styles but extraction can miss dynamic names. Scoped CSS isolates rules but can repeat declarations.

ユーティリティは再利用しやすく、動的クラスの抽出漏れが課題です。スコープ付き CSS は規則を隔離できますが宣言が重複し得ます。

**Trial proposal / 試行案**

Trial utilities for layout and scoped rules for custom motion. Compare compressed size and visual regressions.

配置はユーティリティ、固有の動きはスコープ付きで試し、圧縮サイズと表示崩れを比較します。

Record the baseline, identical input, observed difference and reversal condition. / 基準構成、共通入力、実測差、元に戻す条件を記録します。
