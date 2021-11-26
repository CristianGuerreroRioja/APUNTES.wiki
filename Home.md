Welcome to the APUNTES wiki!

composer create-project --prefer-dist laravel/laravel book-store

php artisan make:model Book -mcr


// Running Migrations
php artisan migrate

// Roll Back & Migrate
php artisan migrate:refresh

//Drop All Tables & Migrate
php artisan migrate:fresh
