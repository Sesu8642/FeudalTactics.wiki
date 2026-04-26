This page describes how to add a new language translation to the game.

Please only add a language if you speak it natively. Use strings.properties as a base for your translation. You can use AI to generate a base translation but you must proof-read and improve it. Instructions for the AI can be found in [prompts.txt](https://github.com/Sesu8642/FeudalTactics/tree/master/assets/i18n/prompts.txt). You should follow those as well.

A language can be added simply by adding the new .properties file to [assets/i18n](https://github.com/Sesu8642/FeudalTactics/tree/master/assets/i18n). The file encoding should be UTF-8. The file name must contain the ISO 639 language code. Example: strings_de.properties contains the German translations.

Because of a [documented limitation of gdx-freetype](https://libgdx.com/wiki/extensions/gdx-freetype#caveats), right-to-left scripts cannot be supported. Asian scripts might also be problematic but this can be tested.