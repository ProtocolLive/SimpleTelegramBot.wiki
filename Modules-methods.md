All modules must be implements the interface `ProtocolLive\SimpleTelegramBot\StbInterfaces\StbModuleInterface`!

There some methods for modules:

## Command
```php
public static function Command(
  TelegramBotLibrary $Bot,
  TblCmd $Webhook,
  StbDatabase $Db,
  StbLanguageSys $Lang
):void;
```
That method are called when the user use a command.  

## Cron
```php
public static function Cron(
  TelegramBotLibrary $Bot,
  StbDatabase $Db,
  TblData $BotData
):void;
```
Method used with cron jobs

## Install
```php
public static function Install(
  TelegramBotLibrary $Bot,
  TgCallback $Webhook,
  StbDatabase $Db,
  StbLanguageSys $Lang
):void;
```
That method are called by admin menu to install the module.

## Listeners
```php
public static function Listener(
  TelegramBotLibrary $Bot,
  TgEventInterface $Webhook,
  StbDatabase $Db,
  StbLanguageSys $Lang
):void;
```
That method are called when a event registered in datababase occurs. 

## Uninstall
```php
public static function Uninstall(
  TelegramBotLibrary $Bot,
  TgCallback $Webhook,
  StbDatabase $Db,
  StbLanguageSys $Lang
):void;
```
That method are called by admin menu to uninstall the module.

## Plugin - Buttons
```php
public static function Plugin_Buttons(
  StbDatabase $Db,
  TblMarkupInline $Markup
):void{
```
Buttons to be added to admin module menu  
⚠️ Dont use the line 0
