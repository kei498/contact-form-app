# coachtech お問い合わせフォーム
## 環境構築（Laravel Sail）
1. Docker Desktopを起動する
2. composer install を実行する
3. cp .env.example .env
4. ./vendor/bin/sail up -d
5. ./vendor/bin/sail artisan key:generate
6. ./vendor/bin/sail artisan migrate
## 使用技術
- PHP 8.2.36
- Laravel 10.50.5
- MySQL 8.4.13
- Laravel Sail
- Docker
- HTML / CSS
## URL
- お問い合わせフォーム：http://localhost
## テスト方法
./vendor/bin/sail artisan test
## 停止方法
./vendor/bin/sail down
