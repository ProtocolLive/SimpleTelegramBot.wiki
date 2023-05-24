All modules must be implements the interface `ProtocolLive\SimpleTelegramBot\StbInterfaces\StbModuleInterface`!

There some methods for modules:

## Install (Required)
```php
public static function Install():void;
```
That method are called by admin menu to install the module.

## Uninstall (Required)
```php
public static function Uninstall():void;
```
That method are called by admin menu to uninstall the module.

## Listeners (Required)
```php
public static function Listener():void;
```
That method are called when a event registered in datababase occurs.  

## Commands (Optional)
```php
public static function Command_AAAAA():void;
```
That method are called when the user use a command.  
Substitute the AAAAA by the desired command.  


## Plugins (Optional)
That methods are called to integrate core menu  
### Buttons
```php
public static function Plugin_Buttons(
  TblMarkupInline $Markup
):void{
```
Buttons to be added to module menu  
⚠️ Dont use the line 0

## Callbacks
```php
public static function Callback_AAAAA():void;
```
That method sintax its just a recommendation for callbacks