# Third-party notices

The nine font files in `reference/fonts/` use the SIL Open Font License 1.1.
Their author notices and full license texts accompany the files. The font
manifest records their filenames and SHA-256 hashes. These fonts are not
relicensed under the application's MIT License.

Additional upstream font sources:

- Alcarin Tengwar, by Toshi Omagari: [Tosche/Alcarin-Tengwar](https://github.com/Tosche/Alcarin-Tengwar). The bundled `alcarin-tengwar.ttf` is the unmodified `AlcarinTengwar-Regular.ttf` from that repository, under the SIL Open Font License 1.1.
- Klingon pIqaD HaSta, by Mike Neff and Michael Everson: [Evertype Klingon fonts](https://www.evertype.com/fonts/tlh/), which publishes it under the SIL Open Font License 1.1. Its license text, with the Reserved Font Names, is in `reference/fonts/piqad-hasta-LICENSE.txt`.

`make art` renders glyphs from the bundled fonts into the bitmap resources in `resources/`; the font files themselves are not installed on the watch.

The reference HTML files retain their original credits. The native watchface
does not load the web collection's CDN libraries or shaders. Its build-time
Node dependencies retain the licenses distributed with those packages.

## Names

Klingon is a trademark of CBS Studios. Yautja comes from the Predator films (20th Century Studios), and Tengwar from J. R. R. Tolkien's fiction. The Klingon, Yautja and Tengwar choices are fan interpretations of those fictional numeral systems. This project is not affiliated with or endorsed by any of these rights holders.
