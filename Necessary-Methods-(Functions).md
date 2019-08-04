Some of the Necessary functions (methods to be exact) are available for your use:

## Get Attachment Types (by Scope Key)
```php
Shongjukti::getAttachmentTypesByScopeKey($scopeKey)
```
> **Parameters:**<br>
> `$scopeKey:` _(string)_ The registered Scope key

Return _`(object)`_ Attachment Types Object.

## Store Attachments
```php
Shongjukti::storeAttachments($inputs, $scopeKey = null, $scopeId = null)
```
> **Parameters:**<br>
> `$inputs:` _(array)_ All the items of the form: `$request->all()`<br>
> `$scopeKey:` _(string)_ The registered Scope key. Default: `null`<br>
> `$scopeId:` _(integer)_ The id of the Scope. Default: `null`

Return _`(array|boolean)`_ If uploads succeed, returns true, else array of errors.

## Get Attachments
```php
Shongjukti::getAttachments($scopeKey, $scopeId)
```
> **Parameters:**<br>
> `$scopeKey:` _(string)_ The registered Scope key<br>
> `$scopeId:` _(integer)_ The id of the Scope

Return _`(object)`_ Database result object.

## Get Attachments for Edit
```php
Shongjukti::getAttachmentsForEdit($scopeKey, $scopeId)
```
> **Parameters:**<br>
> `$scopeKey:` _(string)_ The registered Scope key<br>
> `$scopeId:` _(integer)_ The id of the Scope

Return _`(array)`_ Array of attachments for iteration.

## Remove Attachment
```php
Shongjukti::removeAttachment($existingPath)
```
> **Parameters:**<br>
> `$existingPath:` _(string)_ The path to the existing attachment

Remove the attachment from the directory path only (to delete attachment from database, use `Shongjukti::deleteAttachment()`)

## Delete Attachment
```php
Shongjukti::deleteAttachment($scopeKey, $scopeId, $existingPath)
```
> **Parameters:**<br>
> `$scopeKey:` _(string)_ The registered Scope key<br>
> `$scopeId:` _(integer)_ The id of the Scope<br>
> `$existingPath:` _(string)_ The path to the existing attachment

Deletes the attachment from database and remove it from the directory path

## Attachment Type Index Page URL
```php
Shongjukti::attachmentTypeIndexLink($scopeKey = null)
```
> **Parameters:**<br>
> `$scopeKey:` _(string)_ The registered Scope key. Default: `null`

Return _`(string)`_ URL of Attachment Type index page.

## Attachment Type Create Page URL
```php
Shongjukti::attachmentTypeCreateLink()
```
Return _`(string)`_ URL of Attachment Type create page.

## Attachment Type Edit Page URL
```php
Shongjukti::attachmentTypeEditLink($id)
```
> **Parameters:**<br>
> `$id:` _(integer)_ The ID of the item to be edited

Return _`(string)`_ URL of Attachment Type edit page.

## Bytes to Megabytes
```php
Shongjukti::bytesToMb($bytes)
```
> **Parameters:**<br>
> `$bytes:` _(integer)_ Bytes

Return _`(integer)`_ Megabytes.

## MIME Type for Extension
```php
Shongjukti::mimeTypesFromExtensions($fileExtensions)
```
> **Parameters:**<br>
> `$fileExtensions:` _(string)_ Comma-separated, [with/without] dot-annotated File extensions

Return _`(array)`_ Array of MIME types.