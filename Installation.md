## Step 1: Download and Setup
```
composer require technovistalimited/shongjukti --dev
```

### Providers array

Add the following string to the `config/app.php` under `providers` array:
```php
Technovistalimited\Shongjukti\ShongjuktiServiceProvider::class,
```

### Aliases array

Add the following line to the `config/app.php` under `aliases` array:

```php
'Shongjukti' => Technovistalimited\Shongjukti\Facades\Shongjukti::class,
```

### Composer dump-autoload

Open up command console on the root of your app and run:
```
composer dump-autoload
```

## Step 2: Publish the Necessary files
Make the configuration, migration, and view files ready first:
```
php artisan vendor:publish --tag=shongjukti
```

Create the necessary tables:
```
php artisan migrate
```

## Ready
Open your browser to your app URL and get to `http://{your-app.url}/attachment-types`. For example: `http://localhost:8000/attachment-types`