### Using SQLite for local dev
In the projects' root folder, run `touch database/database.sqlite` to create a database.

In your `.env` file add the following config
```
DB_CONNECTION=sqlite
DB_DATABASE=/absolute/path/to/database.sqlite
```

Once a database connection is ready, use following commands under your project root folder;
```
composer install
npm install
php artisan migrate
php artisan db:seed
```

You will have a user to login; the users' credentials are `admin@admin.com` and `secret`.

Also, you will have 200 students inserted with relevant related tables in your database.