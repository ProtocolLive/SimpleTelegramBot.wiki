# Requirements
1) **Have to** be the namespace `ProtocolLive\StbModules` for simple bot;
2) **Have to** implements the interface `ProtocolLive\SimpleTelegramBot\StbInterfaces\StbModuleInterface`
3) **Have to** call function DebugTrace() in first line of every method;
4) The file structure **must be**:  `modules/MODULE_NAME/index.php`
5) Global module **must have** an instalation file in Composer `bin` folder; (Example with [TalkAs](https://github.com/ProtocolLive/StbModuleTalkAs) module);

# Methods
All modules must be implements the interface `ProtocolLive\SimpleTelegramBot\StbInterfaces\StbModuleInterface`!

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

## Plugin - Buttons
```php
public static function Plugin_Buttons(
  StbDatabase $Db,
  TblMarkupInline $Markup
):void{
```
Buttons to be added to admin module menu  
⚠️ Dont use the line 0