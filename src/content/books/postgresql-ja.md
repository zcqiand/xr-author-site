---
{
  "slug": "postgresql",
  "lang": "ja",
  "title": "PostgreSQL DBA 実践：開発者からデータベース専門家への転身ガイド",
  "subtitle": "MySQL比較式学習 + 2大本番プロジェクトで、本番レベルのDBA能力を習得する",
  "series": "backend",
  "asin": "B0HVXCFCN4",
  "market": "co.jp",
  "format": "kindle",
  "paperbackAsin": "B0HV8N25SY",
  "buyLinks": [],
  "onSale": true,
  "cover": "/covers/postgresql-ja.jpg",
  "description": "2019年、私はECプラットフォームのデータベース移行プロジェクト——MySQL から PostgreSQL への移行——を担当しました。チームには経験豊富な MySQL DBA がおり、また入社2年目で SQL がしっかり書ける開発エンジニアもいました。移行はすぐに終わると思っていましたが、結果的に3か月かかりました。 問題は移行ツールではなく、認識のギャップにありました。MySQL DBA は SHOW PROCESSLIST で接続状態を確認することに慣れており、PostgreSQL では pg_stat_activity を使う必要があると分かります。",
  "faq": [],
  "toc": [
    {
      "part": "第一巻　入門と基礎",
      "items": [
        "第1章　DBA の役割を理解する：なぜ開発者からデータベース専門家へ転身する必要があるのか",
        "第2章　最初のPostgreSQL環境を構築する：3つのインストール方式の選び方",
        "第3章　PostgreSQL の内部構造を読み解く：プロセスアーキテクチャとメモリ構造",
        "第4章　データを準備する：データベースとスキーマの設計と管理",
        "第5章　SQL操作実戦：テーブル作成から複雑なクエリまでのDBAの基本スキル",
        "第6章　上級データ型を使いこなす：JSONB・配列・範囲型がもたらす設計の自由度",
        "第7章　最初の門を守る：ユーザー、ロール、権限管理",
        "第8章　DBAのスイスアーミーナイフ：psqlとpgAdminを効率的に使いこなす",
        "第9章　データベース移行：MySQL から PostgreSQL への実践"
      ]
    },
    {
      "part": "第二巻　コア運用",
      "items": [
        "第10章 データベースを高速に動かす：サーバー設定とパラメータチューニング実践",
        "第11章 接続管理の技術：PgBouncer 接続プール実践",
        "第12章 WAL を理解する：トランザクションログはデータベースの生命線",
        "第13章 データに保険をかける：バックアップ戦略の設計と実践",
        "第14章　PITR ポイントインタイムリカバリ",
        "第15章 データベースに鍵をかける：SSL/TLS 暗号化とネットワークセキュリティ",
        "第16章 データを動かしたのは誰か：監査とコンプライアンス（pgAudit）",
        "第17章 MVCC の代償：テーブルの肥大化と VACUUM クリーンアップ",
        "第18章 自動化運用：Shell スクリプトに夜間当番を任せる"
      ]
    },
    {
      "part": "第三巻　パフォーマンスと高可用性",
      "items": [
        "第19章 クエリの心を読む：EXPLAIN実行計画分析の実践",
        "第20章 索引設計：クエリを10倍速くする正しい作法",
        "第21章 表結合戦略とクエリリライト：複雑なクエリを高速化する",
        "第22章 オプティマイザを賢くする：統計情報とプランナの最適化",
        "第23章 ロックと並行制御：PG のロック機構の理解とトラブルシューティング実践",
        "第24章 データ同期の礎：ストリーミングレプリケーションの原理と構築",
        "第25章　Patroni 高可用クラスタ：データベースを「永遠に停止させない」",
        "第26章 読み書き分離と負荷分散：PgBouncer と HAProxy 実践",
        "第27章 障害が襲ってきたら：フェイルオーバーと自動復旧の仕組み"
      ]
    },
    {
      "part": "第四巻　発展的運用と実戦一：検査業務システム",
      "items": [
        "第28章　データベース間同期の新しいアプローチ：論理レプリケーションとデータ分散",
        "第29章　表分割戦略：注文テーブルが億規模のデータを支えるとき",
        "第30章 武器庫を拡張する：プラグインエコシステムと拡張開発",
        "第31章 監視とアラート：本番DBAの第一防衛線",
        "第32章 探偵のように障害を切り分ける：本番環境障害診断の方法論",
        "第33章　実戦編スタート：検査業務システムのデータベースアーキテクチャ設計",
        "第34章　実践ケース1：検査データの JSONB 拡張フィールドとパーティション設計",
        "第35章　状態遷移とトランザクション一貫性：レポートフロー状態マシンの設計",
        "第36章　実戦その1の完結：検査業務システムのデプロイ納品と検収"
      ]
    },
    {
      "part": "第五巻　実戦二：アイデンティティプラットフォームの高可用性",
      "items": [
        "第37章　実戦二開巻：SaaS アイデンティティプラットフォームのコンプライアンス分析とディザスタリカバリ（DR）アーキテクチャ設計",
        "第38章　実戦二第二章：アイデンティティプラットフォームのデータセキュリティ三本柱",
        "第39章　実戦二第三章：トークンデータの一貫性と DC 間レプリケーション",
        "第40章　実戦二第四章：フルリンク負荷テストと障害演習",
        "第41章　実戦二第五章：運用自動化と SOP マニュアル",
        "第42章　終章：DBA 能力モデルとキャリアパス"
      ]
    }
  ],
  "sample": [
    {
      "heading": "1.2　DBA は実際に何をするのか：3 つのロールと能力マップ",
      "lang": "mermaid",
      "code": "graph TB\n    subgraph DBA能力モデル\n        DevDBA[\"開発DBA<br/>テーブル構造設計 / SQL最適化 / データモデリング\"]\n        AppDBA[\"アプリケーションDBA<br/>スロークエリ分析 / バックアップとリカバリ / 権限管理 / 監視とアラート\"]\n        InfraDBA[\"インフラDBA<br/>高可用性アーキテクチャ / ストレージ計画 / 災害復旧 / 運用自動化\"]\n    end\n\n    DevDBA --- AppDBA\n    AppDBA --- InfraDBA\n    DevDBA --- InfraDBA\n\n    DevDBA -->|コアスキル| SQL[\"SQL応用<br/>インデックス設計<br/>ORMチューニング\"]\n    AppDBA -->|コアスキル| OPS[\"Linux運用<br/>バックアップ戦略<br/>監視ソリューション\"]\n    InfraDBA -->|コアスキル| HA[\"ストリーミングレプリケーション/Patroni<br/>PITRリカバリ<br/>ストレージ計画\"]\n\n    style DevDBA fill:#E3F2FD,stroke:#1565C0\n    style AppDBA fill:#FFF3E0,stroke:#E65100\n    style InfraDBA fill:#E8F5E9,stroke:#2E7D32"
    },
    {
      "heading": "1.2　DBA は実際に何をするのか：3 つのロールと能力マップ",
      "lang": "text",
      "code": "\n図1-1　DBA 能力マップ：3 つのロールのスキル境界と重なり\n\n図の中で 3 つのロールが重なる領域こそ、本書があなたにカバーしてほしい中核地帯です——開発 DBA から段階的にアプリケーション DBA へ成長し、さらにインフラ DBA のコア能力を備える。本書を学び終えれば、中規模の本番環境における PostgreSQL データベースを独力で担当できるようになります。\n\n重要な認識をひとつ：3 つのロールは「初級・中級・上級」の昇進ルートではありません。多くのベテラン DBA は、アプリケーション層かインフラ層のどちらかを一生かけて深く掘り続けます。どちらの方向を選ぶかは興味と会社の必要性で決まりますが、3 つのロールの境界がどこにあるかを知っていなければ——問題に遭遇したときに誰に頼るべきか、何を学ぶべきかが分かりません。\n\n## 1.3　PostgreSQL vs MySQL：知っておくべき 5 つの差異\n\n<!-- src:kp-001-04 -->\n\nMySQL の経験があれば、朗報です——すでにリレーショナルデータベースの基礎的な理解があり、多くの概念をそのまま移行できます。しかし PostgreSQL と MySQL には低レイヤーのアーキテクチャにおいて根本的な差異がいくつかあり、これらの差異は運用方式、障害切り分けの考え方、ツールの選定に直接影響します。ゼロから PostgreSQL を学ぶ読者にとって、この節は同じく重要です——PostgreSQL の設計哲学とは何か、なぜ MySQL と違う道を歩んだのかが分かるからです。\n\n5 つのコアな差異は次のとおりです（表 1-1）。\n\n表1-1　PostgreSQL と MySQL の 5 つのコア差異\n\n| 次元 | PostgreSQL | MySQL |\n| --- | --- | --- |\n| **同時実行制御 / MVCC** | MVCC ベースのスナップショット分離。UPDATE は新しいバージョンの行（tuple）を生成し、旧バージョンは VACUUM が回収する | InnoDB も MVCC を使うが、undo log のロールバックセグメントで旧バージョンを管理し、バックグラウンドの purge スレッドがクリーンアップする |\n| **データ型** | JSONB、配列（ARRAY）、範囲（RANGE）、UUID、ネットワークアドレス（INET/CIDR）などの豊富な型をネイティブでサポート | JSON のサポートは 5.7 から利用可能。配列／範囲型はネイティブサポートがなく、アプリケーション層での処理に依存する |\n| **拡張エコシステム** | 拡張（Extension）機構がファーストクラス：pg_stat_statements、pgAudit、PostGIS、Citus などをカーネルに深く統合できる | プラグイン体系はストレージエンジン中心（InnoDB/MyISAM/NDB）。機能拡張は外部ツールや Proxy に依存することが多い |\n| **レプリケーション機構** | 物理ストリーミングレプリケーション（Streaming Replication）＋論理レプリケーション、どちらも内蔵。WAL が唯一のログソース`<!-- src:kp-001-01 -->` | プライマリ／スタンバイレプリケーションは binlog（論理ログ）＋redo log（物理ログ）の二重ログ体系に依存。グループレプリケーション（Group Replication）は 5.7 から利用可能 |\n| **ライセンス** | PostgreSQL License（BSD 類似）。自由に使用・改変・配布でき、商用制限なし`<!-- src:kp-001-01 -->` | GPL ライセンス。派生物はオープンソース化が必須。MySQL Enterprise Edition は商用ライセンスが必要 |\n\nこの 5 つの差異のうち、日常の運用への影響が最も大きいのは 1 番目——**MVCC の実装方式が違うために、PostgreSQL 特有の「テーブルの肥大化」問題が生じる**ことです。PostgreSQL の UPDATE はデータ行をその場で書き換えるのではなく、新しい tuple を挿入し、旧データ行は VACUUM がクリーンアップするまでディスク領域を占有し続けます。大量の UPDATE が発生するテーブルで autovacuum の設定が不適切だと、テーブルはどんどん大きくなり、クエリはどんどん遅くなります。この問題は MySQL には存在しません——InnoDB の purge 機構は undo log 内で旧バージョンを直接クリーンアップし、データページは再利用されます。`<!-- src:kp-001-01 -->`\n\n**では、どの道を進むべきでしょうか？** 図 1-2 を見てください。次の決定木が、自分のバックグラウンドに応じた素早い位置づけを助けてくれます。\n\n```mermaid\nflowchart TD\n    START[あなたのバックグラウンドは？] --> Q1{すでにDBA経験はあるか？}\n\n    Q1 -->|否、開発者である| Q2{主にどのデータベースを使っているか？}\n    Q1 -->|はい、MySQL DBAである| PATH_B[パスB：MySQL DBA → PG DBA]\n    Q1 -->|否、ただ最初から学びたい| PATH_C[パスC：ゼロから → PG DBA]\n\n    Q2 -->|MySQL| PATH_A1[パスA1：開発+MySQL<br/>→ PG固有の差異を重点的に学習<br/>MVCC/VACUUM/JSONB/ストリーミングレプリケーション]\n    Q2 -->|その他または未使用| PATH_A2[パスA2：開発+DB経験なし<br/>→ SQL基礎から開始<br/>PG運用を並行して学習]\n\n    PATH_B --> TIP_B[コア変換タスク：<br/>1. undo log → MVCC/VACUUM<br/>2. binlog → WAL<br/>3. GRANT → ロール継承<br/>4. ストレージエンジンの差異 → 単一ストレージエンジン]\n\n    PATH_C --> TIP_C[強み：過去のしがらみがない<br/>課題：DBA思考とPG技術スタックを<br/>同時に確立する必要がある<br/>提案：先にSQLを学び、次に運用を学ぶ]\n\n    style START fill:#E3F2FD,stroke:#1565C0\n    style PATH_B fill:#FFF3E0,stroke:#E65100\n    style PATH_C fill:#E8F5E9,stroke:#2E7D32\n    style PATH_A1 fill:#FCE4EC,stroke:#C62828\n    style PATH_A2 fill:#F3E5F5,stroke:#6A1B9A"
    }
  ],
  "caseRepo": "https://github.com/zcqiand/postgresql-dba-book",
  "caseRepos": [
    {
      "url": "https://github.com/zcqiand/lab-management-system-springboot",
      "label": {
        "en": "Lab management system — the PostgreSQL database behind it",
        "zh": "实验室管理系统——其背后的 PostgreSQL 数据库"
      }
    },
    {
      "url": "https://github.com/zcqiand/saas-identity-platform-springboot",
      "label": {
        "en": "SaaS identity platform — the PostgreSQL database behind it",
        "zh": "SaaS 身份认证平台——其背后的 PostgreSQL 数据库"
      }
    }
  ],
  "videos": []
}
---
> PostgreSQL DBA 実践：開発者からデータベース専門家への転身ガイド — MySQL比較式学習 + 2大本番プロジェクトで、本番レベルのDBA能力を習得する

(Detailed page content is filled in the content batch.)

Buy: https://www.amazon.co.jp/dp/B0HVXCFCN4