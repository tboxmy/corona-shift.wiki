## Pre-requisites

* PHP version 7.4
* Nodejs version 12.22

## Installation steps

Create a database on MySQL OR Postgresql. E.g. database name coronashift.

Clone project to local PC folder

    git clone https://github.com/tboxmy/corona-shift.git corona-shift

    php artisan migrate
    php artisan db:seed

Optional install of example shifts
    php artisan db:seed --class=ExampleShiftsSeeder

Configure database settings in the file .env
e.g.

    DB_CONNECTION=pgsql
    DB_HOST=127.0.0.1
    DB_PORT=5432
    DB_DATABASE=scheduling
    DB_USERNAME=postgres
    DB_PASSWORD=postgres

    composer install
    npm install && npm run dev
    npm run serve

Follow the output instructions to open the link in a web browser.