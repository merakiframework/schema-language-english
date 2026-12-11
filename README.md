# meraki/schema-language-english

English messages for [`meraki/schema`](https://github.com/merakiframework/schema).

**Data, not code.** This package contains two files — `en.mfr` and `en_AU.mfr` — and no PHP at all.
That is deliberate: they are [ICU MessageFormat 2](https://unicode.org/reports/tr35/tr35-messageFormat.html)
resources, so a Rust or JavaScript implementation of `meraki/schema` reads exactly the same wording.
A sentence is written once and rendered identically wherever the schema is used.

## Using it

```
composer require meraki/schema-language-english
```

This pack is written against the message vocabulary in
[`meraki/schema-spec`](https://github.com/merakiframework/schema-spec) — `language-pack-v1.json`, the
same list every implementation words its verdicts under — not against any one implementation. So it
has a version of its own, measured by that list rather than by the library: see
[Versions](#versions).

```php
use Meraki\Schema\Definition;
use Meraki\Schema\Field\Address;
use Meraki\Schema\Message\Mf2\Mf2Provider;

$provider = Mf2Provider::fromPackage('meraki/schema-language-english');

$schema = new Definition('Australia/Sydney', 'signup');
$schema->add($schema->createAddressField('billing', ['AU']));

$result = $schema->validate($data, locale: 'en-AU', messages: $provider);

$result->forField('billing')->messages->forPart(Address\Part::PostalCode)->first;
// "That is not a valid postcode for the country you chose."
```

To change a sentence without forking this package, lay your own directory over it — a later pack
overrides an earlier one entry by entry:

```php
Mf2Provider::fromPackage('meraki/schema-language-english')
    ->withPack(__DIR__ . '/../resources/lang');
```

## What is in here

| | |
| --- | --- |
| `en.mfr` | the base: a sentence for every failure the library reports |
| `en_AU.mfr` | Australian English — four words that differ, and nothing else |

`en_AU.mfr` is short on purpose. It redefines `part.postal_code` as *postcode*, and every message
that mentions one follows, because those messages say `{$part}` rather than spelling it out. A
variant that stays this short is a variant working properly.

Note what does **not** belong in `en_AU.mfr`: this is the language a reader speaks, not the country
an address is in. An Australian reader can be entering a New Zealand address.

## Checking it

```
composer install
composer test
```

which is `check-language-pack . --strict` — the checker that ships with `meraki/schema-spec`. Since
this package has no code, that is what stands in for a compiler. Its rules are data in
`language-pack-v1.json` — every key, the variables each may name, and the part of MessageFormat 2
every implementation renders — so this pack is checked against the format rather than against any
one implementation of it, and `meraki/schema`'s own tests hold the library to the same verdicts. It
catches a message using more of MessageFormat than every implementation renders, a key the format
does not list, and — the one that matters most — a message naming a variable nothing will fill,
such as `{$minimum}` where the library supplies `{$bound}`.

`--strict` adds the fourth: a key the format says a complete pack has (`completePack`) that this pack
has no wording for. Complete means something to say for every failure, and the words a sentence is
built from: `list.separator`, `list.lastSeparator`, `bound.true` and `bound.false`. Without
`--strict` an incomplete pack exits 0, which would let a constraint added upstream land here
silently — the opposite of what the weekly run is for.

The same check runs in CI on every push and pull request, every Monday, and on demand — **Run
workflow** on the Actions tab, or `gh workflow run tests -R merakiframework/schema-language-english`
— for when `meraki/schema-spec` has moved and you want to know now whether this pack still covers it.

`language-pack-v1.json` lists every key a pack may define and the variables each may name. The dev
dependency on `meraki/schema-spec` also records which edition these keys are written to, the way a
document names its edition in `$schema`. When the format gets a new edition, this is the line that
moves.

## Writing another language

Copy the structure: a repository with `.mfr` files at the root, one per locale, `@locale` at the top
of each, and a `composer.json` with no autoload section. Then wire the same check into CI. The keys
to write are the ones `language-pack-v1.json` lists; nothing about them is particular to PHP.

The four variables are `{$field}`, `{$kind}`, `{$part}` and `{$bound}`, and they arrive already in
your language — `{$kind}` and `{$part}` resolve through the `kind.*` and `part.*` entries you
define, and a list-valued `{$bound}` is joined using your own `list.separator` and
`list.lastSeparator`.

Full instructions are in [Language packs](https://github.com/merakiframework/schema-spec#language-packs)
in meraki/schema-spec, which defines the format: what a resource is, how a key is looked up, what
complete means, and how to check a pack. `vendor/bin/check-language-pack --keys` lists every key you
may write, with the variables each may name.

## Versions

A release is versioned by what it does to the keys, not the words:

- **Patch** — wording only. A sentence reads better; every key is the one it was. The words are
  not an API, and any release may change one.
- **Minor** — wording for keys a minor release of `meraki/schema-spec` added (a new check, kind or
  part), or a new variant such as `en_GB.mfr`.
- **Major** — only with a new edition of the format, when keys are renamed or taken out
  (`language-pack-v2.json`).

The dev dependency on `meraki/schema-spec` (`^1.3`) names the edition a release is written to, the
way a document names its edition in `$schema`.

## Development

`meraki/schema-spec` is the only dev dependency. It defines the format this pack is written in and
ships the checker that holds it there. `meraki/schema` is not needed to check the pack, because the
pack is written for every implementation, not for that one.

The constraint is a tagged release, so every run checks the pack against the newest release of the
edition it is written to. When `meraki/schema-spec` releases a minor that adds keys, the weekly run
fails until this pack has wording for them — and that wording is a minor release here.

## License

MIT.
