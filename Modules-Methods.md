Exists some special methods for modules:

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

## Commands (Optional)
```php
public static function Command_AAAAA():void;
```
That method are called when the user use a command.  
Substitute the AAAAA by the desired command.  

## Listeners (Optional)
```php
public static function Listener_AAAAA():bool;
```
That method are called when the specified event occurs.  
Substitute the AAAAA by the desired event.  
The supported events can be found in **StbDbListeners** object.  
The returned bool tells to the core if he has to continue running other defined listener methods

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