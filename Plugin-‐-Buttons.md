The "plugin - buttons" are buttons that you can add in SimpleTelegramBot menus:

### Admin menu
```php
  public static function PluginButton_Admin(
    StbDatabase $Db,
    TblMarkupInline $Markup
  ):void{}
```
### Module menu
```php
  public static function PluginButton_Module(
    StbDatabase $Db,
    TblMarkupInline $Markup
  ):void{}
```