## Overriding Routes
If you want to override the routes defined by the package, you will need to make sure that, the order of the Providers are accordingly<sup>1</sup>:
```php
App\Providers\RouteServiceProvider::class, // Route before the package service provider
Technovistalimited\Shongjukti\ShongjuktiServiceProvider::class, // Package service provider
```
Then, in your app `routes/web.php` define the route you want. You can copy-paste package routes from the package's `src/routes/routes.php` and can simply change as per your choice:

```php
/**
 * Shongjukti Routes.
 *
 * @package technovistalimited/shongjukti
 */
Route::group(['namespace' => '\Technovistalimited\Shongjukti\App\Controllers'], function () {
    Route::group(['middleware' => ['auth']], function () {
        // Note the plural 'attachment-types' with 's'.
        Route::get('attachment-types/{scope_key?}', 'AttachmentTypeController@index')->name('attachment_type.index')->middleware('auth', 'permissions:view_attachment_type');

        // Note the singular 'attachment-type' without 's' from now,
        // to remove conflict with a parameter and a {scope_key}.
        Route::get('attachment-type/create', 'AttachmentTypeController@create')->name('attachment_type.create')->middleware('auth', 'permissions:add_attachment_type');

        Route::post('attachment-type', 'AttachmentTypeController@store')->name('attachment_type.store');

        Route::get('attachment-type/{id}/edit/', 'AttachmentTypeController@edit')->name('attachment_type.edit')->middleware('auth', 'permissions:edit_attachment_type');

        Route::patch('attachment-type/{id}', 'AttachmentTypeController@update')->name('attachment_type.update');

        Route::delete('attachment-type/{id}', 'AttachmentTypeController@destroy')->name('attachment_type.delete')->middleware('auth', 'permissions:delete_attachment_type');
    });
});
```

> 🎯 **NOTICE** 💣<br>
> The name of the routes are not desired to be changed, because we used named route to link to certain views.


## Overriding Blades
All the blades defined by the package are automatically published to your app's `resources/views/vendor/shongjukti/`. You can change them however you want.

### Modifying Attachment Types Blades
If you want to load the Attachment Types pages in different template, simply change:
```php
@extends('shongjukti::layouts.layout')
```
to your layout blade.

> 🎯 **NOTICE** 💣<br>
> For a functional Attachment Types page, you must have to have the CSS and JavaScript enqueued:<br>
> `<link href="{{ asset('vendor/shongjukti/css/shongjukti.css') }}" rel="stylesheet">`<br>
> `<script src="{{ asset('vendor/shongjukti/js/attachment-type.js') }}"></script>`

### Modifying Attachments blade
Modifying `attachments.blade.php` is not intended. Because it has many CSS and JavaScript tweaks working for a functional attachment management.

But if you really want to change the look, you can proceed by changing only changing the Bootstrap classes.


> 🎯 **NOTICE** 💣<br>
> `attachments.blade.php` has many classes for CSS and JavaScripts, that needs to be intact for the package functioning properly.

## Overriding Translations
To override translation strings, you can override them at `resources/lang/vendor/shongjukti/`.

## Overriding Scripts
CSS and JavaScripts can be override from `public/vendor/shongjukti/`

## References
1. [Overriding Routes - StackOverflow](https://stackoverflow.com/a/44724330/1743124)