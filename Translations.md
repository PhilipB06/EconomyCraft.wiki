# Translations

EconomyCraft shows each player its text in their own Minecraft client language, with vanilla clients and no resource pack. Other server-side mods can use the same system for their own text and get the same behavior:

- Each player's client language, with regional fallbacks such as `de_at` to `de_de`.
- The server's `language.default_language` and `language.force_language` settings.
- Server owner overrides in `config/economycraft/lang/<language>.json`.
- Player resource packs that contain the key.

`Translations` and `Translator` do not need `EconomyCraftApi.get(...)` and are not limited to the server thread.

---

## Register a namespace

Call once while your mod initializes:

```java
import com.reazip.economycraft.api.v1.Translations;

Translations.registerNamespace("examplemod", ExampleMod.class);
```

The namespace may only contain `a-z`, `0-9` and `_`. Registering the same namespace again does nothing. The class is used to read the bundled files from your jar.

---

## Bundle the files

Put one JSON file per language into your jar:

```text
assets/examplemod/translations/en_us.json
assets/examplemod/translations/de_de.json
```

```json
{
  "examplemod.bounty.placed": "Placed a bounty of %2$s on %1$s.",
  "examplemod.bounty.count.one": "%1$s bounty",
  "examplemod.bounty.count.other": "%1$s bounties"
}
```

- Every key must start with `<namespace>.`. Other keys are ignored and logged.
- Arguments are `%1$s`, `%2$s` (or `%s`), and a literal percent sign is `%%`. Entries with any other format code are ignored and logged.
- `en_us` is the reference. It is the last fallback, and an entry in another language that uses more arguments than its `en_us` entry is ignored.
- Use `translations/`, not `lang/`. A client that also has your mod installed loads `lang/` files itself and would then ignore the server's language and overrides.

---

## Send text

```java
Translator t = Translations.of(player);
player.sendSystemMessage(t.tr("examplemod.bounty.placed", target.getName(), api.formatMoneyChat(amount)));
```

| Method | Language |
|---|---|
| `Translations.of(ServerPlayer)` | The player's client language, or the default language when `language.force_language` is on |
| `Translations.of(CommandSourceStack)` | The player's language for players, the default language for the console and command blocks |
| `Translations.serverDefault()` | `language.default_language`, for text everyone shares or that leaves the game, such as webhooks |
| `Translations.ofLanguage(String)` | A language code, with the same regional fallbacks |

`tr(...)` returns `Component.translatableWithFallback(key, text, args)`. The server fills in the text for the chosen language, and a player's resource pack that has the key wins over it. Arguments can be `Component`s, such as player or item names, or any other value, which is turned into a string.

When a text is sent to several players, build it once per player so each one gets their own language.

### Item names

```java
Component name = Translations.itemName(stack);
```

Vanilla and modded item names stay translatable, so each client shows them in its own language. Custom names are kept as they are.

### Plain strings

```java
String text = t.string("examplemod.bounty.placed", targetName, amountText);
```

Use `string(...)` and `pluralString(...)` only where a `Component` cannot be used. They always use the server's text, so a player's resource pack does not apply.

---

## Plurals

```java
t.plural("examplemod.bounty.count", count, count);
```

`plural(key, count, args...)` picks `key.one`, `key.few`, `key.many` or `key.other` by the language's rules. The count is not passed as an argument automatically, so add it to the arguments when the text shows it.

| Languages | Forms |
|---|---|
| English, German, Spanish, Italian, Dutch, Turkish and most others | `one` for 1, `other` |
| French, Brazilian Portuguese | `one` for 0 and 1, `other` |
| Russian, Ukrainian | `one`, `few`, `many` |
| Polish | `one`, `few`, `many` |
| Chinese, Japanese, Korean | `other` only |

A missing form falls back to `other`, then `many`.

---

## Fallbacks and overrides

A key is looked up in the player's language, then `language.default_language`, then `en_us`. A key that is missing everywhere shows the key itself and logs one warning.

Server owners can change or add any key, yours included, in `config/economycraft/lang/<language>.json` without touching your jar. **Reload from disk** in the EconomyCraft admin menu applies the change.

---

## Other methods

| Method | Returns |
|---|---|
| `Translations.languageOf(ServerPlayer)` | The language code that player gets |
| `Translations.defaultLanguage()` | The effective default language |
| `Translations.forcedLanguage()` | The default language when `language.force_language` is on, otherwise `""` |
| `Translations.languages()` | Every language code with at least one file |
| `Translations.languageName(String)` | The language's own name, such as `Deutsch`, or the code |
| `Translator.language()` | The language this translator uses |
| `Translator.has(String)` | Whether the key exists in that language or a fallback |
