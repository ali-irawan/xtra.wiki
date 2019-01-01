## Getting Started

### Installations
Make sure you already in a Laravel project. This should works in Laravel 5.7

### Laravel 5.7+
```
composer require ali-irawan/xtra
```
Run vendor publish command
```
php artisan vendor:publish --provider="Xtra\Core\XtraFrameworkProvider"
```
Then run your application
```
php artisan serve
```
Then open this URL on your browser
```
http://localhost:8000/xtra-login
```

If you need to tryout the login whether works or not, you will need
1. Run the migrations for users (Laravel users table) [See migrations](https://laravel.com/docs/5.7/migrations)
2. Add some sample users using Seedeing [See seeding](https://laravel.com/docs/5.7/seeding)
3. Then your can try to login, if authentication passed, it will be redirected to **/xtra-home**