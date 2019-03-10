Some of the Necessary functions (methods to be exact) are available for your use:

## Get Attachment Types (by Scope Key)
```php
Shongjukti::getAttachmentTypesByScopeKey($scopeKey)
```
> **Attributes:**<br>
> `$scopeKey:` The registered Scope key

_return_ `object` Attachment Types Object.

## Store Attachments
```php
Shongjukti::storeAttachments($inputs, $scopeKey = null, $scopeId = null)
```
> **Attributes:**<br>
> `$inputs:` All the items of the form: `$request->all()`<br>
> `$scopeKey:` The registered Scope key. Default: `null`<br>
> `$scopeId:` The id of the Scope. Default: `null`

_return_ `array|boolean` If uploads succeed, returns true, else array of errors.

## Get Attachments
```php
Shongjukti::getAttachments($scopeKey, $scopeId)
```
> **Attributes:**<br>
> `$scopeKey:` The registered Scope key<br>
> `$scopeId:` The id of the Scope

_return_ `object` Database result object.

## Get Attachments for Edit
```php
Shongjukti::getAttachmentsForEdit($scopeKey, $scopeId)
```
> **Attributes:**<br>
> `$scopeKey:` The registered Scope key<br>
> `$scopeId:` The id of the Scope

_return_ `array` Array of attachments for iteration.

## Attachment Type (Index) Page URL
```php
Shongjukti::attachmentTypeIndexLink($scopeKey = null)
```
> **Attributes:**<br>
> `$scopeKey:` The registered Scope key. Default: `null`

_return_ `string` URL of Attachment Type index page.