# qupath-localization
QuPath in your own language

## Compatibility

Most resource files were generated for QuPath 0.6.0. The Chinese resource file currently includes all core GUI keys through QuPath 0.7.0.

The Russian resource file includes all 894 core GUI keys from QuPath 0.7.1. Structural validation and independent translation review are complete. On Windows with QuPath 0.7.1, the Russian menus were verified after restarting with the startup script described below. A full visual review is still pending.

Download any of the resource files in gui-localization folder and drag and drop them into the QuPath window. Then apply the new language by selecting it in the drop-down menu in Preferences -> Language & Regions -> User-interface.

With version 0.6.0, you may need to restart QuPath after changing the language. With version 0.5.1, you may need to restart QuPath for the new language to appear in the User-interface drop-down menu.

The other resource files were originally automatically generated with [DeepL](https://www.deepl.com) and may not be entirely accurate. Feel free to amend the strings and send me a pull request.

Also, let me know if there is a language you want me to add.

## Language selection workaround for QuPath 0.7.x

If QuPath detects your translation but lists only English under **Preferences → Language & Regions → User-interface**, try the [startup script and setup instructions](https://github.com/AleksandrUlianov/qupath-ru-localization#language-selection-workaround).

The script was tested with Russian on Windows using QuPath 0.7.1. It applies the translation at startup without changing the language list. The example uses `languageTag = "ru"`. For another translation, set `languageTag` to match the installed file, for example `de` for `_de.properties`, `zh` for `_zh.properties` or `zh-CN` for `_zh_CN.properties`. Other languages have not been tested with this workaround.

The tested Windows 0.7.1 and macOS arm64 0.7.0 packages both showed only English in the language list. Their bundled Java runtimes lacked `jdk.localedata`. See [QuPath issue #2265](https://github.com/qupath/qupath/issues/2265) for the Windows diagnostics and proposed fix.

## Russian localization: provenance and license

The file `gui-localization/qupath-gui-strings_ru.properties` is a Russian translation of the original QuPath v0.7.1 core GUI resource file, modified by the Russian localization project and finalized on 2026-12-14. Original QuPath material remains attributable to the QuPath authors and contributors.

- Original project and source release: https://github.com/qupath/qupath/tree/v0.7.1
- Translation source, glossaries, review records and validation tools: https://github.com/AleksandrUlianov/qupath-ru-localization/tree/9731ce00ab9e617bd2bf10a92fa259b7a020e548
- License for the Russian resource file: GNU General Public License version 3 (GPL-3.0-only); see [full license text](LICENSES/GPL-3.0.txt). The repository-level Unlicense does not apply to this Russian resource file. Existing licensing of other files is unchanged.

The Russian resource is provided without warranty, as described in the GPL v3.
