## Step 1: Download and Set in place

> **NOTICE**<br>
> The package is NOT AVAILABLE in Packagist yet, hence you have to download it from this repository.

### Option 1: Git clone (Faster)
Open the command console in your application root, and type:
```
git clone https://github.com/technovistalimited/shongjukti.git packages/technovistalimited/shongjukti
```

This will download the package in: `packages\technovistalimited\shongjukti\...`

### Option 2: Download zip (Manual)

For a cleaner version of the package proceed this way:

1. Create a directory in your app root with the name `packages`.
2. Create another directory named `technovistalimited` (vendor name) under `packages`.
3. [Download the latest release](https://github.com/technovistalimited/shongjukti/releases), extract the archive and put it under the `packages\technovistalimited` directory.

## Step 2: Add the repository to your app
**composer.json**

Open up the `composer.json` of your app root and add the following line under `psr-4` `autoload` array:
```
"Technovistalimited\\Shongjukti\\": "packages/technovistalimited/shongjukti/src/"
```

So it would look similar to _this_:
```
"autoload": {
	"psr-4": {
		"Technovistalimited\\Shongjukti\\": "packages/technovistalimited/shongjukti"
	}
}
```

**Providers array**

Add the following string to the `config/app.php` under `providers` array:
```php
Technovistalimited\Shongjukti\ShongjuktiServiceProvider::class,
```

**Aliases array**

Add the following line to the `config/app.php` under `aliases` array:

```php
'Shongjukti' => Technovistalimited\Shongjukti\Facades\Shongjukti::class,
```

## Step 3: Let composer do the rest

Open up command console on the root of your app and run:
```
composer dump-autoload
```

## Step 4: Publish the Necessary files
Make the configuration, migration, and view files ready first:
```
php artisan vendor:publish --tag=shongjukti
```

Create the necessary tables:
```
php artisan migrate
```

## Ready
Open your browser to your app URL and get to `/attachment-types`. For example: `http://localhost:8000/attachment-types`