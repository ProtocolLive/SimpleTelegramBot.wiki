# Requirements
1) The namespace **must be** `ProtocolLive\StbModules` for single bot;
2) **Must** implements the interface `ProtocolLive\SimpleTelegramBot\StbInterfaces\StbModuleInterface`
3) **Must** call function DebugTrace() in first line of every method;
4) The file structure **must be**:  `modules/MODULE_NAME/index.php`
5) Global module **must have** an install and uninstall script in Composer `bin` folder; (Example with [TalkAs](https://github.com/ProtocolLive/StbModuleTalkAs) module);

# Notes
- There is a parent class called ```ProtocolLive\SimpleTelegramBot\StbObjects\StbModuleHelper``` with helpers;

# Methods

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

### Tips

- Run `parent::InstallCmd` before `parent::InstallHelper`;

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

## Plugin
See session [Plugin - Buttons](https://github.com/ProtocolLive/SimpleTelegramBot/wiki/Plugin-%E2%80%90-Buttons)