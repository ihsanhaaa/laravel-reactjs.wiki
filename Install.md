# Instalasi reactjs di laravel

buat project laravel seperti biasa, `composer create-project laravel/laravel:^9.0 example-app`

`cd example-app`

`composer require laravel/breeze:* --dev`

`php artisan breeze:install react`

`php artisan breeze:install`
 
`php artisan migrate`

`npm install @inertiajs/inertia`

`npm install`

`npm run dev`


# Buat data via seeder

`php artisan make:seeder PostSeeder`

`php artisan make:factory Post`

`php artisan db:seed --class=PostSeeder`

# Set alert/flash message

go to https://inertiajs.com/shared-data, to find **Flash messages**

open vsc, press ctrl + shift + p and find file **HandleInertiaRequests**




***




sumber:

https://santrikoding.com/tutorial-laravel-inertiajs-reactjs-2-installasi-konfigurasi-inertiajs-server-side

https://inertiajs.com/server-side-setup

