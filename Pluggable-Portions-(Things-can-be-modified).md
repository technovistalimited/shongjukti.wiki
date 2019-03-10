There are certain things developed like a variable, that can be modified according to the necessity:

### Attachment Block Head CSS Class
```php
attachment_block_head_class
```
> From your parent `create`, `edit` and `show` blade you can pass
> `@section('attachment_block_head_class', 'your-custom-class')` to the attachments blade.<br>
> _Default:_ 'section-head'.

### Attachment Block Heading Text
```php
attachment_block_head
```
> From your parent `create`, `edit` and `show` blade you can pass
> `@section('attachment_block_head', 'My Attachments')` to the attachments blade.<br>
> _Default:_ 'Attachments'.

### Attachment Type Form Submit Button Text
```php
attachment_type_form_submit_btn
```
> From the attachment type `create` and `edit` blade `@section('attachment_type_form_submit_btn', 'Update')` can be passed.<br>
> _Default:_ 'Save'.