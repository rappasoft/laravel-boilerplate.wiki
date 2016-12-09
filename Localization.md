###Before submitting a pull request with a new Language Pack please make sure the following is completed:

1. You've added a new Language to the locale configuration file.
2. You've added the new Language name to all language packs ```menus.language-picker.langs``` array, in alphabetical order.
3. You've translated all language files following the English packs guidelines and created a folder with the new language code in ```resources/lang```.
4. You've translated all view files following the English pack found in ```views/backend/lang/en``` in a new folder with the new language code.
5. The language code folder name matches the translation string as well as the value added to the ```$languages``` array in step 1.
6. You've tested it locally.