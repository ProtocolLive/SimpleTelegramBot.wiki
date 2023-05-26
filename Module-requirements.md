1) **Have to** be a namespace;
2) **Have to** implements the interface `ProtocolLive\SimpleTelegramBot\StbInterfaces\StbModuleInterface`
3) **Have to** call function DebugTrace() in first line of every method;
4) **Cant be** an abstract class;
5) The files structure **must be**:  ([c250f3f](https://github.com/ProtocolLive/StbCore/commit/c250f3fdf4a61631c90811b1f2ffa4838653dd35))
```
modules/MODULE_NAME/index.php
modules/MODULE_NAME/info.json
```
6) The `info.json` **mest have**, at least:
```json
{
  "name": "module",
  "class": "vendor\\name\\MODULE_NAME"
}
```