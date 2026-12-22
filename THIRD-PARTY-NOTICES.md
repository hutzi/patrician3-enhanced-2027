# Third-party notices

The MIT licence in `LICENSE` covers the mod's own files (`version.dll`, `p3mod\`, the carrack pictures, sprites
and video). The following parts are not the mod's own work:

## DDrawCompat (`Patrician III/ddraw.dll`, `Patrician III/DDrawCompat.ini`)

[DDrawCompat](https://github.com/narzoul/DDrawCompat) 0.7.2 by narzoul, shipped unchanged. It is not part of the
mod; it is included because the game needs it on current Windows and because it loads the mod. Licence of
DDrawCompat (BSD Zero Clause License), as published in its LICENSE.txt:

```
Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH
REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY
AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT,
INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM
LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR
OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR
PERFORMANCE OF THIS SOFTWARE.
```

## Real Events (idea of the town events)

The town events of the mod (`[mods] TownEvents`: production crisis and boom of a town, the rumour of the tavern's
informer) follow the mod [Real Events](https://github.com/Xapurri/P3---RealEvents) by Xapurri, published under the
Apache License 2.0: its idea, its figures (1 to 5 towns, 40-60 % and 140-160 %, 1 to 12 months, a check every 30 to
90 days) and the place in the game where the informer's text is handed over, which its notes describe. No file of
Real Events is included; the code here is written anew on the mod's own production hooks.

## patrician-mods (language packs in `Patrician III/p3mod/lang/`, method of the language switch)

The files `da.cpr`, `de.cpr`, `et.cpr`, `fi.cpr`, `lt.cpr`, `lv.cpr`, `nb.cpr`, `ru.cpr` and `sv.cpr` are the language
packs of [patrician-mods](https://github.com/bmx666/patrician-mods) by Maksim Paimushkin (version 0.5.4, commit
fbefa6a of 2026-12-17), shipped unchanged. The mod's language switch (`[mods] Language`) follows the localization
module of that project: how the files of a language are served to the game, how the texts inside the exe, the
character set and the tool tips are replaced, the grammar helps, and the flag buttons on the main menu. That
code is written anew inside `version.dll`. The Italian pack `it.cpr` is this mod's own translation; it carries the
fonts and the character set (`charset.bin`) of the German pack of patrician-mods unchanged. Licence of
patrician-mods (MIT), also in
`Patrician III/p3mod/lang/LICENSE-patrician-mods.txt`:

```
MIT License

Copyright (c) 2026 Maksim Paimushkin

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

The packs hold the game's own texts, missions, tutorial, fonts and a few pictures in translation. The rights in
the game's texts and art stay with their owners.

## Patrician III

Patrician III / Patrizier II is a game by Ascaron Entertainment. This is an unofficial fan mod; apart from the
language packs named above it contains no files of the original game. You need your own copy (Steam). The
pictures in `docs/` (banner and screenshots) show the original game's logo, art and screens; those rights stay
with their owners, and the MIT licence does not apply to them.
