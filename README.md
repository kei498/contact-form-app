# coachtech お問い合わせフォーム

## 環境構築（Laravel Sail）

事前にDocker Desktop、PHP、Composerを準備してください。
Windowsの場合はWSL2（Ubuntu）を使用します。

GitHubからリポジトリをクローンし、
プロジェクトのディレクトリに移動してください。

1. Docker Desktopを起動する
2. composer install
3. cp .env.example .env
4. ./vendor/bin/sail up -d
5. ./vendor/bin/sail artisan key:generate
6. ./vendor/bin/sail artisan migrate
7. ./vendor/bin/sail artisan db:seed

Composerで拡張機能のエラーが発生した場合は、
PHPのXML、DOMなどの必要な拡張機能を導入してください。

ポート80、3306、5173が使用中の場合は、
競合するコンテナを停止してください。

## 使用技術

- PHP 8.2.36
- Laravel 10.50.5
- MySQL 8.4.13
- Laravel Sail
- Docker
- HTML / CSS

## 実装機能

- お問い合わせ入力画面
- お問い合わせ内容確認画面
- お問い合わせ送信完了画面
- データベースへの保存
- マイグレーション
- シーディング

## URL

- お問い合わせフォーム：http://localhost

## テスト方法

./vendor/bin/sail artisan test

## 停止方法

./vendor/bin/sail down
