To help with translation, observe the following:
1. Pick a language you'd like to translate into, from [ISO 639-1 List](https://en.wikipedia.org/wiki/ISO_639-1)
2. Make a fork of this repo
3. In [flutter_i18n](https://github.com/popoway/goknights/tree/main/assets/flutter_i18n), using [en.yaml](https://github.com/popoway/goknights/blob/main/assets/flutter_i18n/en.yaml) as template, add your translation
4. Add the language code in these files:
* [lib/main.dart](https://github.com/popoway/goknights/blob/main/lib/main.dart)
* [ios/Runner/Info.plist](https://github.com/popoway/goknights/blob/main/ios/Runner/Info.plist)
* [android/app/src/main/res/xml/locales_config.xml](https://github.com/popoway/goknights/blob/main/android/app/src/main/res/xml/locales_config.xml)
5. Add the new language to Xcode project localization table: https://developer.apple.com/documentation/xcode/adding-support-for-languages-and-regions
6. Create a PR