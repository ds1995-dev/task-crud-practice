## task-crud-practice

## 概要
COACHTECH 教材 Tutorial 11-2「タスク管理APIのCRUD実装」
REST APIのCRUDを実装してPostmanで動作確認を実施

## 使用技術
- PHP 8.5.6
- Laravel 10.50.0 / sail
- REST API
- API Resources

## 学んだこと
- REST APIのCRUDを実装してHTTPステータスコードを使い分ける方法
- apiResourceによるアクションの一括定義

## セットアップ
```bash
git clone https://github.com/ds1995-dev/task-crud-practice.git
cd task-crud-practice
composer install
cp .env.example .env
./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate:fresh --seed
```

## 動作確認
1. Postman起動
2. GET /api/tasks 全てのタスクを取得
3. GET /api/tasks/{id} 特定のタスクの取得
4. POST /api/tasks/{id} タスクの作成
5. PUT /api/tasks/{id} タスクの更新
6. DELETE /api/tasks/{id} タスクのデリート

### リクエスト例
```json
{"title" : "study", "description" : "Laravelの基礎"}
```