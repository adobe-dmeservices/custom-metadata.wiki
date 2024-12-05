#### Text Fields ####
**Text** Fields provide a single free-form text entry for a property. Any text can be included. Text Fields can display as a single line or multi line Field. For multi line, enable the **Multi Line** option in the Advanced tab.

**Language Alternatives are supported.** To use Language Alternatives, enable **Language Alternative** in the Advanced Tab.
- By default, this option will target the Default Language Alternative. You can add one or more specific languages in the Language Alternative(s) option. Start typing a country or region code, then select the specific code from the list. You can remove codes by clicking the X next to the country code.\
*Note: the list of country codes is pre-defined.*
- The first country code you add will become the defined Default code. You can change it by choosing a different default Language Alternative in the **Default Language Alternative** dropdown. You can select only one default option.
- [Learn more about Language Alternatives](https://github.com/adobe-dmeservices/custom-metadata/wiki/Language-Alternative-Support)

#### Multiple Text ####
**Multiple Text** Fields allow users to create multiple free-form text entries for a property. By default, these entries will be included in an unordered list, or bag, in the XMP for the designated property. To change the array type, select **Seq** or **Bag** from the **Array Type** menu on the Advanced Tab.

The form Field can display as a single line or multi line Field. For multi line, enable the **Multi Line** option in the Advanced tab. - [Learn more about Language Alternatives](https://github.com/adobe-dmeservices/custom-metadata/wiki/Language-Alternative-Support)\
*Note: Language Alternatives are not supported in Multiple Text Fields at this time.*

#### Dependencies ####
You can optionally use **Dependencies** to set one or more Fields that must have data before a user can enter data in this Field. This Field will be disabled until there is a value present in the Field you specify in **Dependencies**. [Learn more about Dependencies](https://github.com/adobe-dmeservices/custom-metadata/wiki/Assigning-Dependencies)
- To configure, choose one or more Fields from the **Dependencies** dropdown in the **Advanced** tab. The dropdown will display all currently defined Fields, so you will need to define Fields before you can use them as Dependencies for other Fields.You can set one or more **Dependencies**.
