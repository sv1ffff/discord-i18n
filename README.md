# discord-i18n

[![BloodPkg](https://bloodpkg.org/badge/sv1ffff/discord-i18n.svg)](https://bloodpkg.org/pkg/sv1ffff/discord-i18n/)

Write one Discord slash command and let everyone read it in their own language,
including Arabic, which Discord has no locale for.

## The problem

Discord lets a command carry `name_localizations` and `description_localizations`
for 32 locales. Almost nobody fills them in, because it is tedious: every command,
every option, every description, keyed by a locale code you have to look up, and
one mistake means a field silently falls back to the wrong language.

Arabic is not one of those 32 locales. There is no `ar` in Discord's list, so an
Arabic speaker's `interaction.locale` never says Arabic, and no amount of
localization data will reveal that they want it. Their language has to be stored
per person or per server, and chosen by them.

This package does both halves: it builds the dictionaries Discord wants, and it
resolves the language to answer in when Discord cannot tell you.

## Install

Add it to your bot's `package.blood`:

```blood
Package {
    name: "mybot"
    entry: "mybot.main"
    deps: [
        Dep {
            name: "discord_i18n"
            source: .Git { url: "https://github.com/sv1ffff/discord-i18n", tag: "v0.1.0" }
        }
    ]
}
```

Then `blood pkg lock`. The package has no dependencies of its own, needs no
capabilities, and opens no sockets.

## Use it

Build a catalog:

```blood
let c = discord_i18n.Catalog.new(discord_i18n.Locale.EnUs)

c.set(discord_i18n.Locale.EnUs, "ping.desc", "check that the bot is alive")
c.set(discord_i18n.Locale.De, "ping.desc", "prufe ob der bot lebt")
c.set(discord_i18n.Locale.Ar, "ping.reply", "بونج في {ms} مللي")
c.set(discord_i18n.Locale.EnUs, "ping.reply", "pong in {ms}ms")

c.set_forms(discord_i18n.Locale.Ar, "server.count", discord_i18n.Forms {
    zero: "مفيش سرفرات",
    one: "سرفر واحد",
    two: "سرفران",
    few: "{n} سرفرات",
    many: "{n} سرفر",
    other: "{n} سرفر",
})
```

Register the command:

```blood
let cmd = discord_i18n.Command.from_catalog(c, "ping.name", "ping.desc")
let body = discord_i18n.Command.to_json(cmd)   // POST this to Discord
```

```json
{"name":"ping","description":"check that the bot is alive","name_localizations":{"de":"ping","en-US":"ping"},"description_localizations":{"de":"prufe ob der bot lebt","en-US":"check that the bot is alive"}}
```

Answer an interaction:

```blood
// what you stored for this person and this server
let prefs = discord_i18n.Prefs {
    user: stored_user_language,
    guild: stored_guild_language,
    default: discord_i18n.Locale.EnUs,
}

// what Discord sent on the interaction
let ctx = discord_i18n.Interaction.from_codes(interaction.locale, interaction.guild_locale)

let who = discord_i18n.resolve(c, prefs, ctx)

let args = Vec.new<discord_i18n.Arg>()
args.push(discord_i18n.Arg.of("ms", "12"))
reply(c.render(who, "ping.reply", args))
```

Real output from the tests:

```
بونج في 12 مللي
سرفران
```

That second line is the Arabic dual. English has two plural forms and Arabic has
six, so `render_plural` picks the right one from the number:

```blood
c.render_plural(who, "server.count", 2, args)   // سرفران
c.render_plural(who, "server.count", 3, args)   // 3 سرفرات
c.render_plural(who, "server.count", 11, args)  // 11 سرفر
```

## What you get

- `Locale`: all 32 Discord locales plus Arabic, with `code`, `from_code`,
  `from_tag("ar-EG")`, `fallback`, `is_rtl`, `english_name`, `native_name`.
- `Catalog`: messages per locale, argument substitution with `{name}`, plural
  forms, and a lookup that follows Discord's own fallback table (`en-US` to
  `en-GB`, `en-GB` to `en-US`, `es-419` to `es-ES`) before dropping to your
  default.
- `resolve`: the answer language, in the order person, server, client locale,
  server locale, default. This is the function that makes Arabic reachable at
  all.
- `Command`, `Text`, `CommandOption`, `OptionKind`: the JSON Discord expects,
  including option types and the `required` flag.
- `Command.problems`: Discord's limits (32 character names, lowercase only, 100
  character descriptions, 25 options) checked in a test instead of in a 400.
- Text helpers for the direction problem: `isolate_rtl`, `isolate_ltr`,
  `has_rtl`, `to_arabic_digits`, `to_ascii_digits`.

Arabic is never written into `name_localizations`, because Discord would reject
a locale key it does not know. `Command.to_json` drops it for you. The default
locale is always included, because Discord's docs warn that a missing default
key makes users see another language's text.

`example.blood` is the full working version of the code above, and a test runs it.

## Tests

32 tests, `blood test`. They need no token, no network and no Discord account.
They cover the locale codes, the fallback table, all six Arabic plural
categories, Russian and Polish plurals, digit conversion, right to left
detection, argument substitution, the resolver order, and the exact JSON.

```
ok listed=0 picked=32 executed=32 passed=32 failed=0
```

`blood check` and `blood lint` are clean.

## Limits

- Plural rules are implemented for Arabic, English, French, Russian, Ukrainian
  and Polish. The other locales use the one/other rule, which is right for most
  of them and wrong for a few.
- Placeholders are `{name}`. This is not ICU MessageFormat and does not parse
  nested or plural syntax inside a string.
- `resolve` trusts the language you stored. If people can set it, validate it
  with `Locale.from_code` first.

## License

MIT. See LICENSE.
