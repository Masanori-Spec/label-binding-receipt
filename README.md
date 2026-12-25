# LabelBindingReceipt / SQL結果列の名前結合監査

[配布ZIPをダウンロード](./LabelBindingReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A free local audit for the names of ordered SQL result columns. Two columns may share a label, or differ only in ASCII case. A caller using sqlite3.Row, dict(zip(...)), dict(Row), or CSV DictReader can retrieve different logical fields even from the same result. Reordering a JOIN or changing an alias can therefore silently redirect an unchanged lookup.

LabelBindingReceipt uses distinct synthetic position markers to exercise those actual native consumers without requiring database access, real data, SQL from the user, or a service. It compares stable field keys across two ordered label manifests and supplies a native-checked unique explicit-alias proposal.

## Quick start

Python 3.10+ (tested CPython 3.12 / 3.13) with stdlib sqlite3 and csv. No packages, server, accounts or APIs.

~~~text
python label_binding_receipt.py inspect examples/join-before.json
python label_binding_receipt.py compare examples/join-before.json examples/join-after.json --summary
python label_binding_receipt.py compare examples/join-before.json examples/join-after.json -o report.json
~~~

UTF-8 JSON to stdout or new output file. Existing outputs and inputs are never overwritten. Exit 0 means a report was produced, not that bindings are suitable; exit 2 means invalid/unsupported input or output error.

### Manifest format

~~~json
{
  "schema": "label-binding-receipt.manifest.v1",
  "columns": [
    {"key": "invoice_id", "label": "id"},
    {"key": "shipment_id", "label": "id"},
    {"key": "ordered_qty", "label": "Qty"},
    {"key": "shipped_qty", "label": "qty"}
  ],
  "access_names": ["id", "ID", "Qty", "qty", "missing"]
}
~~~

- The columns array is in exact result order. It allows duplicate labels, case variants, empty and Unicode strings. Keys are unique stable logical field IDs, 1–80 ASCII letters/digits/dot/underscore/colon/hyphen. Keep a field's key unchanged if it moves or its label changes. A genuinely new field must have a new key. This is a user assertion, not inferred identity.
- access_names lists additional lookup strings your downstream code actually uses, without duplicates; an empty list is valid. Every header spelling is automatically probed, too. Compare probes the union of before/after labels and requested names, retaining the request flags from each version.
- Use the actual column descriptions from the program that owns and runs the query, even for a zero-row SELECT. Do not deduplicate or turn the list into a dictionary. For example, after your normal trusted query has been executed:

~~~python
import json

keys = ["invoice_id", "shipment_id", "ordered_qty", "shipped_qty"]
labels = [d[0] for d in cursor.description]
assert len(keys) == len(labels)
manifest = {
    "schema": "label-binding-receipt.manifest.v1",
    "columns": [{"key": k, "label": n} for k, n in zip(keys, labels)],
    "access_names": ["id", "Qty", "qty"],
}
with open("result-labels.json", "x", encoding="utf-8") as f:
    json.dump(manifest, f, ensure_ascii=False, indent=2)
~~~

This snippet records names only; it does not fetch or export database rows. SQLite may generate names differently for bare expressions, compound queries, subqueries or views. Capture actual names at the point downstream consumers receive them rather than assuming generated suffixes.

### Actual consumer semantics

In the tested CPython versions:

- sqlite_row: native sqlite3.Row named lookup returns the first matching column. ASCII-only labels compare case-insensitively; non-ASCII labels require exact strings. Integer/positional access remains distinct, but this report focuses on names.
- dict_zip: exact key using dict(zip(description_names, tuple(row))) retains the last exact duplicate.
- dict_row: dict(actual sqlite3.Row) iterates its label keys and fetches each by native Row name lookup. Exact dictionary keys can therefore retain an earlier value from another column, including an ASCII case variant.
- csv_dictreader: default stdlib CSV writer/DictReader round trip with the actual header and synthetic marker row retains the last exact duplicate; the report models names and positions, not CSV data coercion.

A row of markers 1, 2, 3 with labels id, ID, id demonstrates the difference: lookup id gives 1 for Row/dict(Row), but 3 for dict(zip)/CSV DictReader. Lookup ID gives 1 for Row/dict(Row), but 2 for dict(zip)/CSV DictReader. Additional name Id resolves in Row but not in exact-key dictionaries. Non-ASCII É versus E plus combining accent remains distinct in these native models; NFC+casefold groups are explicitly a separate **hypothetical normalization hazard diagnostic**, not a measured native collision rule.

### Read the report

Each probe shows exact and native Row candidate lists, binding key and one-based position for each consumer or null for a missing name, whether it was requested or present as a header, and disagreement. Unreachable-by-header counts identify columns never selected by any actual header spelling in the given consumer. They do not imply data are unavailable by index.

Compare lists per-consumer gains, losses, stable-key retargets and same-key position changes, separately from column-label and ordinal changes. A move with preserved key is not automatically a rebind. A stable key change is significant even when duplicate labels or real values happen to be equal.

All fields get a proposed unique stable lowercase ASCII alias derived reversibly from their keys: f_ plus a readable lowercase key, otherwise x_ plus hex-encoded ASCII key. Different prefixes prevent namespace collisions. The proposal is re-probed through the four actual native consumers, verifying each distinct marker remains reachable. Apply the suggested AS clauses yourself to the appropriate expressions and revise downstream lookups; this does not rewrite user SQL, preserve old colliding names or prove compatibility with another language/driver. The fictional example includes actual before/after JOIN queries, captured manifests, one summary and detailed evidence.

### Boundaries

Only schema metadata provided as UTF-8 JSON (no BOM) up to 1 MB, 1–256 columns, 512 additional unique access names per manifest, 256 characters per label/name, no NUL or unpaired surrogates. Other input is rejected. No user-supplied query or database file is opened. Native test SQL is solely a generated parameterized in-memory SELECT with quoted aliases and distinct synthetic integer markers; no tables, permissions, extensions or network. Native CSV round trip uses default stdlib dialect, not actual user CSV rows.

The tool checks the tested CPython consumer semantics against actual native marker probes; if runtime behavior diverges it refuses instead of silently predicting. Other drivers, ORMs, pandas, manual dictionary rules, locale-specific folding, CSV dialect/data conversion, SQL author intent, query result values, schema/row-order changes beyond the manifest, and business contracts are outside scope. Reports include the supplied labels and field keys; review before sharing.

## Verify

~~~text
python tests/fixtures.py
python tests/oracle.py
python tests/native_queries.py
python tests/guards.py
~~~

See verification/README.md and SOURCES.md. MIT license.

---

## 日本語

SQLの結果列名・ヘッダーの重複によって、同じ検索名が異なる列を指す問題を監査する無料のローカルCLIです。sqlite3.Row、dict(zip(...))、dict(Row)、CSV DictReaderの4つの実標準消費経路を、列ごとに異なる合成位置識別子で比較。元のSQLや実データ、DB接続は不要です。

### 実行

Python 3.10以上の標準sqlite3/csvのみ使用。アカウント・追加パッケージ・API・ネットワーク不要。

~~~text
python label_binding_receipt.py inspect examples/join-before.json
python label_binding_receipt.py compare examples/join-before.json examples/join-after.json --summary
python label_binding_receipt.py compare examples/join-before.json examples/join-after.json -o report.json
~~~

標準出力または新規JSON。既存ファイルの上書きは拒否し、入力は変更しません。終了コード0は解析成功、2は入力範囲外・実行/出力エラーです。

### 入力

上の例のJSONで、結果列の順序を columns に保持。各列の key は一意の安定した論理ID、label は実際の列名。並べ替えや別名変更後も同じ論理列なら同じkey、新しい列は新しいkeyを割り当てます。access_names は下流処理が実際に検索する追加名（重複不可、空配列可）。列名の全表記も自動で調査します。実SQLite cursor.description の順序付き列名を利用し、辞書化・重複除去はしないでください。英語部の取得コードはメタデータのみで実データ行は取得しません。空結果でも実クエリの列名を取得できます。

### 結果

- sqlite_row：Rowの実名前検索は最初の一致。ASCII全体の大小文字を同一視し、非ASCIIは完全一致。位置アクセスは別。
- dict_zip：完全一致する同じキーは後の列が上書き。
- dict_row：Rowのヘッダーをキーにし、実Rowの名前検索結果を辞書に格納。大小文字違いでも前の列値を拾う場合があります。
- csv_dictreader：標準CSV writerとDictReaderによる実経路では完全一致の重複列は後勝ち。

例えば id、ID、id の3列に1、2、3がある場合、id検索はRow/dict(Row)では1、dict(zip)/CSVでは3。ID検索は前者1、後者2。Id検索はRowのみ存在。UnicodeのNFC＋casefoldによる衝突候補は仮の正規化診断として分離、実Rowが同じ処理をするとは言いません。

結果に列候補、1始まりの位置、安定キー、各方式の結合や検索不能を表示。列名を改めないのに別キーに再結合したもの、喪失・獲得、同一キーで位置だけ変化したものを前後比較。列の見た目や値が偶然同じでも論理列の変化を識別できます。

安定keyから可逆・一意のASCII小文字別名（読みやすいf_接頭辞またはx_＋16進表現）を提案し、4実消費経路で全列の到達を再検証します。実SQLへのAS句適用や下流更新は利用者が確認して実施。自動書換え・別ドライバ互換性保証はしません。合成JOIN例には実SQLiteのクエリ・列メタデータ・前後比較を収録しています。

### 対応範囲

UTF-8 JSON 1MB、256列、追加検索512件、ラベル/検索名256文字、NUL・不正サロゲート不可。元SQL入力・DBファイルを開かず、メモリ内の固定型パラメーターSELECTと引用済み別名で照合。CSVは標準ダイアレクトの合成マーカーのみ。実データを出力しません。

実CPythonの挙動が対応モデルと矛盾する際は推測せず拒否します。他言語ドライバ、ORM、pandas、任意の正規化、CSV値変換・方言、実クエリの論理的正しさや業務適合は未確認。レポートに元の列名・keyが含まれるため共有前に確認してください。日英README、合成例、独立検証、MITライセンス付き。
