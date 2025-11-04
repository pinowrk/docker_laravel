# docker_laravel

## Laravel ＋ MySQL 環境をDockerで構築


## ディレクトリ構成（コンテナ起動時）

├── docker<br>
│   ├── db  # MySQL(DB)コンテナの設定ファイル等を入れるディレクトリ<br>
│   │   └── my.cnf<br>
│   ├── nginx  # nginxコンテナの設定ファイル等を入れるディレクトリ<br>
│   │   └── default.conf<br>
│   └── php  # アプリ(PHP)コンテナの設定ファイル等を入れるディレクトリ<br>
│       └── Dockerfile<br>
├── src # プロジェクトファイル（プログラム）ファイル等を入れるディレクトリ<br>
└── docker-compose.yml<br>