# Arguments
```text
/elkfc export <target> <mode> [lang]
```
- `<target>`:
  - `biome` — exports biome language keys.
  - `structure` — exports structure and structure-group language keys.
  - `all` — exports both biome and structure language keys.
- `<mode>`:
  - `missing` — exports only keys missing from the selected language in client side.
  - `all` — exports all collected language key.
- `[lang]`:
  - An optional language code such as `en_us`, `zh_cn`, or `ja_jp`.
  - If omitted, the client configuration option `defaultLanguage` is used. Its default value, `current`, follows the language currently selected in Minecraft.

# Permission
The command has no permission-level requirement, but it can only be run by a player.

# Examples:
```text
/elkfc export biome missing
/elkfc export structure all fr_fr
/elkfc export all missing zh_cn
```