# qupath-localization
QuPath in your own language

## Compatibility

Most resource files were generated for QuPath 0.6.0. The Chinese resource file currently includes all core GUI keys through QuPath 0.7.0.

The Russian resource file includes all 894 core GUI keys from QuPath 0.7.1. Structural validation and independent translation review are complete. On the tested Windows 0.7.1 package, QuPath detects the Russian resource bundle, but visual testing is blocked because the bundled runtime does not expose `jdk.localedata` or Russian locales.

Note: the tested official QuPath 0.7.0 macOS arm64 package exposes only English in the language drop-down because its bundled runtime omits the `jdk.localedata` module. This is separate from the resource-file compatibility.

Download any of the resource files in gui-localization folder and drag and drop them into the QuPath window. Then apply the new language by selecting it in the drop-down menu in Preferences -> Language & Regions -> User-interface.

With version 0.6.0, you may need to restart QuPath after changing the language. With version 0.5.1, you may need to restart QuPath for the new language to appear in the User-interface drop-down menu.

The other resource files were originally automatically generated with [DeepL](https://www.deepl.com) and may not be entirely accurate. Feel free to amend the strings and send me a pull request.

Also, let me know if there is a language you want me to add.

## Russian localization: provenance and license

The file `gui-localization/qupath-gui-strings_ru.properties` is a Russian translation of the original QuPath v0.7.1 core GUI resource file, modified by the Russian localization project and finalized on 2026-12-14. Original QuPath material remains attributable to the QuPath authors and contributors.

- Original project and source release: https://github.com/qupath/qupath/tree/v0.7.1
- Translation source, glossaries, review records and validation tools: https://github.com/AleksandrUlianov/qupath-ru-localization/tree/9731ce00ab9e617bd2bf10a92fa259b7a020e548
- License for the Russian resource file: GNU General Public License version 3 (GPL-3.0-only); see [full license text](LICENSES/GPL-3.0.txt). The repository-level Unlicense does not apply to this Russian resource file. Existing licensing of other files is unchanged.

The Russian resource is provided without warranty, as described in the GPL v3.
