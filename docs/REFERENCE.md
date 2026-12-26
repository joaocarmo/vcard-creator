# Reference

The rules that apply across methods. Your editor shows the rules of each method.

- [Output format](#output-format)
- [Text values](#text-values)
- [Other values](#other-values)
- [Parameters](#parameters)
- [Images and keys](#images-and-keys)
- [Departures from RFC 2426](#departures-from-rfc-2426)
- [Custom properties and groups](#custom-properties-and-groups)
- [Errors](#errors)

## Output format

- Lines end with CRLF (`\r\n`), as [RFC 2425][rfc2425] requires.
- Lines longer than 75 octets are folded. Folding never splits a UTF-8 character.
- `VERSION`, `PRODID` and `REV` are added for you. `REV` is the time `toString()` runs, in UTC, unless you set it with `addRevision()`.
- `N` and `FN` are added when missing, because RFC 2426 requires them. `N` is empty. `FN` is the company name, or empty when there is no company.

## Text values

Free-text values, such as names, addresses, notes and email addresses, are escaped as [RFC 2426][rfc2426] requires:

| Input                                                                              | Written as |
| ---------------------------------------------------------------------------------- | ---------- |
| `\`                                                                                | `\\`       |
| `;`                                                                                | `\;`       |
| `,`                                                                                | `\,`       |
| a line break: CRLF, LF, CR, VT (`\x0B`), FF (`\x0C`), NEL (`\x85`), U+2028, U+2029 | `\n`       |

Leading and trailing spaces are kept. DEL (`\x7F`) and the other C0 control characters (`\x00` to `\x1F`, except tab) throw.

## Other values

Phone numbers, URLs, URIs and custom property values are written as they are. A control character in them throws (`\x00` to `\x1F`, `\x7F` to `\x9F`, U+2028 and U+2029), because some parsers read these as line breaks. Custom property values allow a tab. Pass a `URL` object as `url.href`.

## Parameters

Parameter values, such as `type` entries, are written in double quotes when they contain `;`, `:` or `,`, such as `TYPE="A;B"`. A double quote or a control character other than tab throws.

## Images and keys

`addPhoto()`, `addLogo()` and `addKey()` take a `url` or base64 data (`image` or `key`). `addKey()` also takes `text`, such as an ASCII-armoured PGP key.

Base64 follows [RFC 2045 §6.8][rfc2045-base64]. Spaces, tabs and line breaks are removed, so wrapped output such as GNU `base64` works. A `data:` URL, such as `canvas.toDataURL()` output, throws. Remove the `data:…;base64,` prefix and pass the type as `mime`.

```js
import { readFileSync } from 'node:fs'

card.addPhoto({ image: readFileSync('photo.jpg', 'base64'), mime: 'jpeg' })
card.addPhoto({ url: 'https://example.com/photo.jpg' })
```

For photos and logos, `mime` is a short name, such as `'png'` or `'jpg'`, or a full MIME type, such as `File.type`. It must be in the [IANA image registry][mime-types] or start with `x-`. Anything else, such as `'image/pjpeg'`, throws. Without `mime`, the library writes `TYPE=JPEG`. With an empty `mime`, which browsers give for an unknown file, it writes no `TYPE`.

## Departures from RFC 2426

The library writes what you pass in these 2 cases, which vCard 4.0 ([RFC 6350][rfc6350]) allows:

- RFC 2426 allows 1 email type, optionally followed by `pref`, such as `['work', 'pref']`. More types are written as given.
- RFC 2426 allows no type on `URL`. A `type` is written as given, such as `URL;TYPE=WORK:…`.

For strict RFC 2426 output, pass at most 1 email type, optionally followed by `'pref'`, and no `type` on `addUrl()`.

## Custom properties and groups

`addCustomProperty()` writes a property that has no built-in method, or one that needs a group or extra parameters. The value is written as given, so escape `\`, `;` and `,` yourself. In `params`, put a value that contains `;`, `:` or `,` in double quotes.

A group joins related properties. Apple Contacts uses groups for custom labels:

```js
card
  .addCustomProperty({ name: 'TEL', value: '+1-555-1234', group: 'item1' })
  .addCustomProperty({ name: 'X-ABLabel', value: 'Work Phone', group: 'item1' })
```

```txt
item1.TEL:+1-555-1234
item1.X-ABLABEL:Work Phone
```

## Errors

Invalid input throws a `VCardException`, and the card stays as it was. Every message has the form `<Subject> must <rule> (got <value>)`. Some end with a hint.

- The subject is the property and `values`, such as `URL values`. 2 checks differ: a wrong options argument names the method, and a second call of a "once" method leaves out `values`.
- A rejected string shows as JSON, so a tab shows as `\t`. It is cut after 64 characters.
- A value of the wrong type shows as its type.

```txt
URL values must not contain control characters (got "a\tb")
Geo latitude values must be -90 to 90 (got 91)
Revision values must be Dates (got string)
addGeo() options must be an object (got undefined)
Company must be added only once (got a second ORG)
```

<!-- References -->

[mime-types]: https://www.iana.org/assignments/media-types/media-types.xhtml#image
[rfc2045-base64]: https://tools.ietf.org/html/rfc2045#section-6.8
[rfc2425]: https://tools.ietf.org/html/rfc2425
[rfc2426]: https://tools.ietf.org/html/rfc2426
[rfc6350]: https://tools.ietf.org/html/rfc6350
