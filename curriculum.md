# PostgreSQL コース 全課程

このコースは、PostgreSQL をゼロから学び、Senior ソフトウェアエンジニアの面接に合格できる水準まで到達することを目的としています。目指すのは「SQL が書ける」ことにとどまらず、「なぜそう動くのか」を自分の言葉で説明できる理解です。

課程は3つの段階に分かれています。Stage 1 では、検索・結合・集約・更新といった基本的な SQL を正しく書けるようになり、制約を使って正しいテーブルを設計し、Python のアプリから安全に PostgreSQL を使えるようになることを目指します。Stage 2 では、実行計画を読んで遅いクエリを改善する力や、ロックや分離レベルといった同時実行の問題に正しく対処する力を身につけ、権限・マイグレーション・接続管理など本番運用を意識した使い方を学びます。Stage 3 では、MVCC、VACUUM、WAL、プランナーといった内部構造を説明できるようになり、レプリケーション、パーティショニング、スケーリングの設計判断や、障害対応、ゼロダウンタイムでのスキーマ変更、システムデザインを主導できる水準を目指します。

## Stage 1 — ゼロから Junior 面接合格

### 01 データベースと PostgreSQL の全体像
- 1.1 データベースと DBMS とは（ファイル保存との違い）
- 1.2 リレーショナルモデル（テーブル・行・列・キー）
- 1.3 PostgreSQL の構成（クライアント／サーバ、クラスタ・データベース・スキーマ）
- 1.4 psql の使い方（メタコマンド）
- 1.5 SQL の分類（DDL / DML / DCL / TCL）と文法の基本

### 02 データ取得の基礎
- 2.1 SELECT と FROM、列の選択、別名
- 2.2 WHERE と比較演算子・論理演算子
- 2.3 NULL と三値論理
- 2.4 ORDER BY、LIMIT / OFFSET
- 2.5 DISTINCT
- 2.6 LIKE / ILIKE、IN、BETWEEN
- 2.7 式、組み込み関数、CASE

### 03 データ型
- 3.1 数値型（integer, bigint, numeric、浮動小数点の罠）
- 3.2 文字列型（text, varchar, char）
- 3.3 日付と時刻（timestamp と timestamptz、interval、タイムゾーン）
- 3.4 boolean、uuid、列挙型
- 3.5 配列型（入門）
- 3.6 型変換（CAST、::）

### 04 テーブル定義と制約
- 4.1 CREATE / ALTER / DROP TABLE
- 4.2 主キーと採番（identity、serial、uuid）
- 4.3 NOT NULL、DEFAULT
- 4.4 UNIQUE、CHECK
- 4.5 外部キーと参照動作（ON DELETE CASCADE など）
- 4.6 スキーマ（名前空間）と search_path

### 05 データの変更とトランザクションの基礎
- 5.1 INSERT（複数行、RETURNING）
- 5.2 UPDATE
- 5.3 DELETE と TRUNCATE
- 5.4 トランザクションの基礎（BEGIN / COMMIT / ROLLBACK、ACID）
- 5.5 SAVEPOINT

### 06 JOIN
- 6.1 INNER JOIN
- 6.2 LEFT / RIGHT / FULL OUTER JOIN
- 6.3 CROSS JOIN と自己結合
- 6.4 多対多と中間テーブル
- 6.5 JOIN の落とし穴（行の重複、NULL）

### 07 集約
- 7.1 集約関数（COUNT, SUM, AVG, MIN, MAX）と NULL
- 7.2 GROUP BY
- 7.3 HAVING
- 7.4 SQL の論理的な評価順序

### 08 サブクエリ、CTE、集合演算
- 8.1 スカラー・行・表のサブクエリ
- 8.2 相関サブクエリと EXISTS
- 8.3 IN と EXISTS と JOIN の使い分け、NOT IN と NULL の罠
- 8.4 CTE（WITH 句）
- 8.5 UNION / INTERSECT / EXCEPT

### 09 スキーマ設計
- 9.1 ER 図、エンティティとリレーションシップ
- 9.2 正規化（第1〜第3正規形）
- 9.3 非正規化とトレードオフ
- 9.4 命名規約と設計のアンチパターン

### 10 インデックス入門
- 10.1 インデックスとは（B-tree の直感的な理解）
- 10.2 CREATE INDEX と、効くクエリ・効かないクエリ
- 10.3 EXPLAIN の読み方（入門）
- 10.4 インデックスのコスト（書き込み、容量）

### 11 アプリケーションからの利用（Python）
- 11.1 psycopg で接続してクエリを実行する
- 11.2 パラメータ化クエリと SQL インジェクション
- 11.3 アプリ側のトランザクション管理
- 11.4 ORM 入門（SQLAlchemy）と N+1 問題
- 11.5 マイグレーション入門（Alembic）

### Stage 1 模擬面接
- 口頭の質疑応答
- SQL コーディングテスト

## Stage 2 — Junior から Mid 面接合格

### 01 ウィンドウ関数
- 1.1 ウィンドウ関数とは（GROUP BY との違い）
- 1.2 ROW_NUMBER / RANK / DENSE_RANK
- 1.3 PARTITION BY と ORDER BY
- 1.4 LAG / LEAD、FIRST_VALUE
- 1.5 フレーム指定と移動集計
- 1.6 グループごとの上位 N 件

### 02 発展的な SQL
- 2.1 UPSERT（INSERT ... ON CONFLICT）
- 2.2 MERGE
- 2.3 DISTINCT ON
- 2.4 LATERAL JOIN
- 2.5 再帰 CTE（木構造・グラフ）
- 2.6 GROUPING SETS / ROLLUP / CUBE
- 2.7 generate_series と日付の穴埋め

### 03 JSONB と半構造化データ
- 3.1 json と jsonb の違い
- 3.2 JSONB の演算子とパス式
- 3.3 JSONB の更新
- 3.4 JSONB のインデックス（GIN）
- 3.5 いつ JSONB を使い、いつ使わないか

### 04 インデックス詳解
- 4.1 B-tree の内部構造と複合インデックスの列順
- 4.2 部分インデックス
- 4.3 式インデックス
- 4.4 カバリングインデックス（INCLUDE）と Index Only Scan
- 4.5 GIN / GiST / BRIN / Hash
- 4.6 全文検索（tsvector / tsquery）
- 4.7 CREATE INDEX CONCURRENTLY

### 05 実行計画とクエリチューニング
- 5.1 EXPLAIN (ANALYZE, BUFFERS) の読み方
- 5.2 スキャン方式（Seq / Index / Bitmap）
- 5.3 結合アルゴリズム（Nested Loop / Hash / Merge）
- 5.4 統計情報と ANALYZE
- 5.5 ページネーション（OFFSET とキーセット）
- 5.6 よくある遅いクエリのパターンと改善

### 06 並行性制御
- 6.1 MVCC の仕組み
- 6.2 トランザクション分離レベル
- 6.3 異常現象（ダーティリード、反復不能読み取り、ファントム、ロストアップデート、書き込みスキュー）
- 6.4 行ロック（SELECT FOR UPDATE / SKIP LOCKED）
- 6.5 テーブルロックとロックモード
- 6.6 デッドロック
- 6.7 楽観ロックと悲観ロック
- 6.8 アドバイザリロック

### 07 ビュー、関数、トリガー
- 7.1 ビュー
- 7.2 マテリアライズドビュー
- 7.3 PL/pgSQL 関数
- 7.4 プロシージャ
- 7.5 トリガー
- 7.6 生成列

### 08 権限とセキュリティ
- 8.1 ロールとユーザー
- 8.2 GRANT / REVOKE と最小権限の設計
- 8.3 行レベルセキュリティ（RLS）
- 8.4 接続のセキュリティ（SSL、pg_hba.conf）

### 09 アプリケーションの運用
- 9.1 接続とプロセスモデル
- 9.2 コネクションプーリング（PgBouncer、RDS Proxy）
- 9.3 タイムアウト設定（statement_timeout など）
- 9.4 安全なマイグレーション運用
- 9.5 DB を使うコードのテスト戦略

### 10 バックアップとリストアの基礎
- 10.1 pg_dump / pg_restore
- 10.2 論理バックアップと物理バックアップ
- 10.3 RDS のスナップショットと自動バックアップ

### Stage 2 模擬面接
- 口頭の質疑応答
- SQL コーディングテスト
- 設計の質問

## Stage 3 — Mid から Senior 面接合格

### 01 ストレージの内部構造
- 1.1 ページとタプルの構造
- 1.2 TOAST
- 1.3 HOT 更新と fillfactor
- 1.4 VACUUM と autovacuum
- 1.5 bloat の検出と対処
- 1.6 トランザクション ID の周回（wraparound）

### 02 WAL と耐久性
- 2.1 WAL の仕組み
- 2.2 チェックポイント
- 2.3 synchronous_commit と耐久性のトレードオフ

### 03 プランナーの深掘り
- 3.1 コストモデル
- 3.2 統計情報の詳細（拡張統計、n_distinct）
- 3.3 推定ミスの診断
- 3.4 パラレルクエリと JIT
- 3.5 プリペアドステートメントと generic plan

### 04 メモリと設定のチューニング
- 4.1 shared_buffers と OS キャッシュ
- 4.2 work_mem と maintenance_work_mem
- 4.3 設定チューニングの考え方

### 05 パーティショニング
- 5.1 宣言的パーティショニング
- 5.2 パーティションプルーニング
- 5.3 運用（ATTACH / DETACH、古いデータの削除）

### 06 レプリケーションと高可用性
- 6.1 ストリーミングレプリケーション
- 6.2 同期レプリケーションと非同期レプリケーション
- 6.3 論理レプリケーション
- 6.4 フェイルオーバー（Patroni、RDS Multi-AZ）
- 6.5 レプリカラグとその影響

### 07 スケーリング戦略
- 7.1 リードレプリカへの振り分け
- 7.2 キャッシュ戦略
- 7.3 シャーディング（Citus など）
- 7.4 垂直スケールと水平スケールの判断

### 08 ゼロダウンタイムでのスキーマ変更
- 8.1 ロックを取る DDL の危険
- 8.2 expand / contract パターン
- 8.3 大量データのバックフィル
- 8.4 NOT VALID 制約と VALIDATE

### 09 監視と障害対応
- 9.1 pg_stat_* ビュー
- 9.2 pg_stat_statements
- 9.3 ログ設定と auto_explain
- 9.4 ロック待ちの調査
- 9.5 PITR（ポイントインタイムリカバリ）
- 9.6 インシデント対応の進め方

### 10 拡張機能とエコシステム
- 10.1 拡張機能の仕組み
- 10.2 pgvector
- 10.3 PostGIS の概要
- 10.4 外部データラッパー（FDW）

### 11 設計とシステムデザイン
- 11.1 マルチテナント設計
- 11.2 大規模データのモデリング
- 11.3 キュー、イベントソーシング、Outbox パターン
- 11.4 DB 選定のトレードオフ（PostgreSQL と他の DB）

### Stage 3 模擬面接
- 口頭の質疑応答
- 実行計画の読解とチューニング
- システムデザイン
