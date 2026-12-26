# Migration guide

- [Deprecated in v1](#deprecated-in-v1): members that the next major version removes.
- [From v0.x to v1](#from-v0x-to-v1)

## Deprecated in v1

These members work in v1. The next major version removes them ([#156][issue-156]).

| Deprecated                                         | Use instead                                                                       |
| -------------------------------------------------- | --------------------------------------------------------------------------------- |
| `buildVCard()`                                     | `toString()`                                                                      |
| `hasProperty(key)`                                 | `getProperties().some((p) => p.key === key)`                                      |
| `getFilename()`, `setFilename()`                   | Choose the file name in your code. The library never saves files.                 |
| `getFileExtension()`                               | The literal `'vcf'`                                                               |
| `charset`, `getCharset()`, `setCharset()`          | Nothing. The output is always a UTF-8 string. Encode the file yourself if needed. |
| `getCharsetString()`                               | Nothing. The output never has a `CHARSET` parameter unless you set one.           |
| A JavaScript number as `addPhoneNumber()` `number` | A string, such as `'+15550100'`                                                   |
| The `DateString` type                              | `string`                                                                          |
| `addJobtitle()`                                    | `addJobTitle()`                                                                   |
| The `Element` type                                 | Nothing. It is an internal key list, and no method takes or returns it.           |

A card without a name, a full name or a company gets an empty `FN:` in v1. In the next major version, `toString()` throws for such a card.

## From v0.x to v1

The [v0.11.0 README][readme-v0.11] documents the old API.

- **ESM only**: `require('vcard-creator')` no longer works. Use `import`.
- **Options objects**: methods with more than 1 argument take 1 options object. `type` is an array, such as `['work']`.
  - `addGeo(lat, lon)` → `addGeo({ latitude, longitude })`
  - `addPhotoUrl()` and `addLogoUrl()` → `addPhoto({ url })` and `addLogo({ url })`
- **Renamed methods**:
  - `addURL()` → `addUrl()`
  - `addUID()` → `addUid()`
  - `addPhotoURL()` and `addLogoURL()` → `addPhoto({ url })` and `addLogo({ url })`
  - `getOutput()` → `toString()`
  - `setProperty()` → the matching `add*()` method, or `addCustomProperty()`
- **New methods**:
  - `addFullName()` sets `FN`. Call it before `addName()`.
  - `addKey()` adds a public key (PGP or X.509).
  - `addRevision()` sets `REV`.
  - `concat()` joins cards into 1 multi-contact file (static and instance).
- **Repeatable properties**: `addPhoto()`, `addLogo()`, `addNote()`, `addNickname()` and `addKey()` can be called more than once.
- **Content type**: `getContentType()` returns `text/vcard` (was `text/x-vcard`).
- **`EmailType`**: adds `'internet'`, as RFC 2426 defines it.
- **vCalendar removed**: `new VCard()` takes no format argument. `setFormat()` and `buildVCalendar()` are gone.
- **No default `CHARSET`**: properties no longer get `CHARSET=utf-8`.
- **Text escaping**: special characters are escaped as RFC 2426 requires.
- **`addBirthday()`**: accepts a `Date`, or a date or date-time string in the RFC 2425 format, such as `1990-05-15`, `19900515` or `1953-10-15T23:10:00Z`.
- **`getProperties()`**: returns values already escaped, as written to the file.

<!-- References -->

[issue-156]: https://github.com/joaocarmo/vcard-creator/issues/156
[readme-v0.11]: https://github.com/joaocarmo/vcard-creator/blob/v0.11.0/README.md
