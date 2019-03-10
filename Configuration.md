Change configuration in `config/shongjukti.php`.

> **Maximum Upload Size:**
>
> Set the maximum upload size (per file), under `'upload_max_size'`.<br>
> Accepts: _integer_ in bytes<br>
> _default_: `5000000` - 5mb in bytes
>
> **Default Extensions:**
>
> Set the default accepted extensions, if per-attachment accepted extensions are not set, under `'default_extensions'`.<br>
> Accepts: _string_ of comma-separated extensions (with or without dots)<br>
> _default_: `'jpg, gif, png, pdf'`
>
> **Attachment Scopes:**
>
> Set the maximum upload size (per file), under `'attachment_scopes'`.<br>
> Known issue: Config file cannot take translatable strings. :(<br>
> Accepts: _array_ of Scopes in key-value pair<br>
> _default_: `['demo-application' => 'Demo Application']`