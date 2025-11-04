 --------------------------
# 構築手順
--------------------------


## root 権限で実行
```
mkdir -p docker/db/data/
rm -rf src/* docker/db/data/  docker/db/sql/ docker/db/my.cnf/
```

## Docker起動
```
docker compose up -d
```

## Laravel11インストールコマンド
```
docker compose run --rm app composer create-project --prefer-dist laravel/laravel . "11.*"
```

## root 権限で実行
```
chown -R <user>:<group> src
```

## .envの編集（DB該当箇所のみ）
```
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=password
```

## マイグレーション実行
```
docker compose run --rm app php artisan migrate
```

## 初回でパーミッションエラーが出る場合は下記を実行
```
docker compose exec app ls -ld /var/www/storage /var/www/bootstrap/cache
docker compose exec app chmod -R 775 /var/www/storage /var/www/bootstrap/cache
docker compose exec app chown -R www-data:www-data /var/www/storage /var/www/bootstrap/cache<br>
docker compose exec app ls -ld /var/www/storage /var/www/bootstrap/cache
```

## 初回でパーミッションエラーが出る場合は下記を実行
```
docker compose exec app chmod -R 775 /var/www/storage /var/www/bootstrap/cache
docker compose exec app chown -R www-data:www-data /var/www/storage /var/www/bootstrap/cache
```



## DBのマイグレーションファイルの作成
```
docker compose exec app php artisan make:migration create_items_table --create=items
```

## マイグレーションの内容を定義
```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('items', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('iamge')->nullable();
            $table->integer('quantity');
            $talbe->decimal('price', 10, 2);
            $table->timestamps();
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('items');
    }
};
```

## マイグレーションの実行
```
docker compose exec app php artisan migrate
```


## モデルの作成
```
docker compose exec app php artisan make:model Item
```

## モデルの設定
```
namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Item extends Model
{
    use HasFactory;

    protected $fillable = ['name', 'quantity']; // 変更可能な属性
}
```

## 確認
```
docker compose exec app php artisan tinker
```
