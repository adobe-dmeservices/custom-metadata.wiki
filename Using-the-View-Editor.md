### **Using the View Editor**

Metadata forms are called **Views**. Views are JSON files that can be edited manually or by using the **View Editor**. The Custom Metadata Panel ships with an example View that includes many of the available form elements. It references some common metadata schemas and a custom metadata schema for a fictional Pet Rescue organization. You will likely want to adjust the View or create your own from scratch. There are also several additional Views available as starting points, which highlight common Namespaces and their properties.

You can access the View Editor from **Settings.** You can then edit a specific View by choosing it from the View Editor menu, or you can use the Tab Manager to edit a View for a specific Tab.

![Choosing a View from the list of predefined Views](https://github.com/adobe-dmeservices/custom-metadata/assets/2659225/3f4ee25c-f42d-4203-bd6f-72026c8ada6e)

![Edit a preexisting View for a specific Tab](https://github.com/adobe-dmeservices/custom-metadata/assets/2659225/2ef90a59-ba3b-4bd4-847f-d8137463b04b)

When you create a new View or edit an existing View, the **View Editor** Panel will appear. You can add metadata Fields and/or edit and reorder existing metadata Fields.

- To create a new metadata Field, click **Add Metadata**.
- To edit existing metadata Fields, click the **pencil icon** ![Edit Field icon](https://github.com.com/adobe-dmeservices/custom-metadata/43402a09c5b4bb581976a0086f8be547223d2f52/Images_CEP_%20Adobe%20Bridge%20User%20Guide/Smock_Edit_18_N.svg) next to the metadata Field you want to modify.
- To reorder Fields, select one or more Fields, then drag them up or down, then release when they are in the right place. The Fields will remain selected, so you may need to deselect if you want to perform further adjustments to the Field order.
- To remove a Field, select it and then click **Delete selected**.
- To duplicate one or more Fields, select them and then click **Duplicate selected**
- To copy one or more Fields for pasting into the current or another View, select them and then click **Copy selected**
- To paste one or more Fields into a View, first copy those fields and then navigate to the View Editor for that View. Click **Paste copied property**. This will paste the Fields into the current View and clear the View Clipboard.

![How to edit a Field's details](https://github.com/adobe-dmeservices/custom-metadata/assets/2659225/51bc98e2-2c1c-485a-a5f2-1d679a8558d1)

![The buttons that appear once you select one or more Fields in the View Editor](https://github.com/adobe-dmeservices/custom-metadata/assets/2659225/51bc98e2-2c1c-485a-a5f2-1d679a8558d1)

Once you edit or create a new metadata Field, you will be presented with a pop-up like the one below. You must enter values on the Basic tab before you can enter values in other tabs. _Note: some common metadata properties have specific structures. Be sure you know what kind of data your desired property will accept before making a Field with the Custom Metadata Panel._

- On the **Basic** tab, you must enter the following properties for each Field:

	- **Field Type** Choose from one of the options described in detail below
	- **Display Name** The name of the Field you want to display in the View when a user selects a file
	- **XMP prefix** The short name for the XMP namespace in which your property resides. For instance, the **Dublin Core** namespace has an XMP prefix of `dc`. When you type, Custom Metadata will pre-fill with prefixes from common namespaces. When you select one from list, the corresponding namespace details will populate in the **XMP namespace** Field
	- **XMP namspace** The URI that points to the XMP namespace definition in which your property resides. For instance, the **Dublin Core** namespace has an XMP Namespace URI of `http://purl.org/dc/elements/1.1/` When you type, Custom Metadata will pre-fill with URIs from common namespaces. When you select one from list, the corresponding prefix will populate in the **XMP prefix** Field
	- **XMP property name** The name of the specific metadata property to which you want to write the value of this Field. For instance, within the Dublin Core namespace, the property `subject` is used for the Keywords that have been applied to an asset by Creative Cloud applications.
	- **Read Only** You can set a Field as read only. This will prevent users from entering data into this Field.

- Other tabs may appear, based on the Field type. Specific options for each Field type are outlined below.\
 ![Managing Field details](https://github.com/adobe-dmeservices/custom-metadata/assets/2659225/be5dde79-36a3-404f-9011-7cf6feeffa37)

In the **Field Type** Dropdown, a user can select the type of metadata Field they would like to create. A user can choose one of the following Field Types. See more detail about each Field type in the Contents on the right or follow the links from each Field below.

#### AEM Tags ####
**AEM Tags** is a special case. Adobe Experience Manager can add tags to assets. These tags can relate to projects, marketing rules, asset life cycle, and much more. The **AEM Tags** Field Type allows users to view and modify tags. Admins can constrain what the user sees when the configure the Field. [Learn more](https://github.com/adobe-dmeservices/custom-metadata.wiki/raw/master/MetadataAEMTags.md).

#### Date Fields ####
**Date and Multiple Date** Fields allow users to select dates and/or times. Admins can configure the Field to display dates and times in several formats. When a date is specified The date picker will allow users to select a date and time from a calendar. It allows users to type values, and it will attempt to format the text as a date if necessary. [Learn more](https://github.com/adobe-dmeservices/custom-metadata.wiki/raw/master/MetadataDate.md).

#### Checkbox and Checkbox Group Fields ####
**Checkbox** Fields allow users to select one of two predefined values, as defined in the Options. The checkbox will show a checked or unchecked state, or an indeterminate state if the selected file has a value that is different from what is defined in the Options.

**Checkbox Group** Fields allow users to select one of many predefined values, as defined in the Options. The values are stored in an array in XMP.
[Learn more](https://github.com/adobe-dmeservices/custom-metadata.wiki/raw/master/MetadataCheckboxes.md).

#### Dropdown and Multi-Dropdown Fields ####
**Dropdown** Fields allow users to select one value from a menu. **Multiple Dropdown Fields** allow users to select one or more values from a menu. **Multi-Dropdown** Fields store values in an array in XMP. You can configure the available menu items in the **Options** tab. Menus can display custom labels for each value to make it easier to read or if your users are familiar with another term for the value.

You can also configure **Dropdown and Multi-Dropdown** menus with a filter to reduce the options based on the value in another Field. This is very helpful in reducing errors in data entry when one choice affects another.

**Multi-Dropdown** Fields also have a feature called **Selection Groups**, which allow you to define a menu option that will select other related values. For instance, if your menu had a choice of different breeds of dogs, cats and birds, you could have a menu choice "All cats" that would select all of the cat breeds in the menu. Multi-Dropdown Fields also can be configured to allow users to enter their own values when their choice does not appear in the menu.
[Learn more](https://github.com/adobe-dmeservices/custom-metadata.wiki/raw/master/MetadataDropdown.md)

#### Radio Groups ####
-	**Radio Group** Fields allow users to select one of several predefined values.
-	Radio Groups can appear horizontally or vertically.
-	You can configure the values in the **Options** tab. 
-	Options must be defined as an array, each entry containing an object with a "label" and a "value". The selected value will be written to XMP. In the example below, if a user chooses option "Two," then "2" will be written to XMP.
	```javascript
	[
		{
			"label": "One",
			"value": "1"
		},
		{
			"label": "Two",
			"value": "2"
		},
		{
			"label": "Three",
			"value": "3"
		}
	]
	```

	Know that the user must take action in order for a value to be written to XMP.
	
	#### Dependencies ####
	You can optionally use **Dependencies** to set one or more Fields that must have data before a user can enter data in this Field. This Field will be disabled until there is a value present in the Field you specify in **Dependencies**.
	-	To configure, choose one or more Fields from the **Dependencies** dropdown in the **Advanced** tab. The dropdown will display all currently defined Fields, so you will need to define Fields before you can use them as Dependencies for other Fields.

#### Switch Fields ####
-	**Switch** Fields allow users to select one of two predefined values.
-	You can set the display orientation of the Switch Group to horzontal or vertical.
-	You can configure the values in the **Options** tab.
-	Switch Fields require two values, defined as an object. This must include an 'unchecked' state value and a 'checked' state value. In many cases, the unchecked state is defined as "". When enabled, the checked value will be written to XMP. In the example below, when a user enables the switch, the value "True" will be written to XMP. When they disable the switch, the value "false" will be written to XMP.

	```javascript
	{
		"checked": "True",
		"unchecked": "False"
	}
	```
	In the next example, when a user enables the switch, the value "Red" will be written to XMP. When the user disables the switch, the value will be removed from XMP.
	```javascript
	{
		"checked": "Red",
		"unchecked": ""
	}
	```
	Know that the user must take action in order for a value to be written to XMP, so the disabled value will not appear unless the user actively disables the switch. Additionally, the switch will turn red if the set value is not one of the two predefined values.

	_Note: Switches in Switch Groups behave differently, in that they do not have a value when unchecked._
	
	#### Dependencies ####
	You can optionally use **Dependencies** to set one or more Fields that must have data before a user can enter data in this Field. This Field will be disabled until there is a value present in the Field you specify in **Dependencies**.
	-	To configure, choose one or more Fields from the **Dependencies** dropdown in the **Advanced** tab. The dropdown will display all currently defined Fields, so you will need to define Fields before you can use them as Dependencies for other Fields.

#### Switch Groups ####
-	**Switch Group** Fields allow users to set the value of a property to one or more of several predefined values. Switch Groups store values in an unordered list, or bag.
	-	You can configure the values in the **Options** tab.
	-	Switch Group Fields must be defined as an array. The selected values will be written to XMP. In the example below, if a user chooses option "Two," then "2" will be written to XMP. If the user chooses options "Two" and "Three," then "2" and "3" will be added to the bag in XMP.

	```javascript
	[
		{ 
			"label": "One", 
			"value": "1" 
		},
		{ 
			"label": "Two", 
			"value": "2" 
		},
		{ 
			"label": "Three", 
			"value": "3" 
		},
	]
	```
		
	Know that the user must take action in order for a value to be written to XMP.

	_Note: Switches in Switch Groups behave differently than standalone Switches, in that they do not have a value when unchecked._
	
	#### Dependencies ####
	You can optionally use **Dependencies** to set one or more Fields that must have data before a user can enter data in this Field. This Field will be disabled until there is a value present in the Field you specify in **Dependencies**.
	-	To configure, choose one or more Fields from the **Dependencies** dropdown in the **Advanced** tab. The dropdown will display all currently defined Fields, so you will need to define Fields before you can use them as Dependencies for other Fields.

#### Text Fields ####
-	**Text** Fields provide a single free-form text entry for a property.
-	Any text can be included.
-	The form Field can display as a single line or multi line Field. For multi line, enable the **Multi Line** option in the Advanced tab.
-	**Language Alternatives are supported.** To use Language Alternatives, enable **Language Alternative** in the Advanced Tab.
	-	By default, this option will target the Default Language Alternative. You can select one or more specific languages in the Language Alternative(s) option. Single click on an option to enable it, and click on it again to disable it.
	-	Custom Metadata will assume the first choice above is the default Language Alternative. You can change it by choosing a different default Language Alternative in the **Default Language Alternative** dropdown. You can select only one default option.
	#### Dependencies ####
	You can optionally use **Dependencies** to set one or more Fields that must have data before a user can enter data in this Field. This Field will be disabled until there is a value present in the Field you specify in **Dependencies**.
	-	To configure, choose one or more Fields from the **Dependencies** dropdown in the **Advanced** tab. The dropdown will display all currently defined Fields, so you will need to define Fields before you can use them as Dependencies for other Fields.

#### Multiple Text ####
-	**Multiple Text** Fields allow users to create multiple free-form text entries for a property.
-	Any text can be included in any specific entry.
-	By default, these entries will be included in an unordered list, or bag, in the XMP for the designated property.
-	To change the array type, select **Seq** or **Bag** from the **Array Type** menu on the Advanced Tab.
-	The form Field can display as a single line or multi line Field. For multi line, enable the **Multi Line** option in the Advanced tab.
	#### Dependencies ####
	You can optionally use **Dependencies** to set one or more Fields that must have data before a user can enter data in this Field. This Field will be disabled until there is a value present in the Field you specify in **Dependencies**.
	-	To configure, choose one or more Fields from the **Dependencies** dropdown in the **Advanced** tab. The dropdown will display all currently defined Fields, so you will need to define Fields before you can use them as Dependencies for other Fields.You can set one or more **Dependencies**.

#### Section Divider ####
-	**Section Divider** is used to separate metadata into logical blocks in your form.
-	Dividers only require a Display Name, which will be used as the divider message.
-	Dividers include a rule above the Display Name.
-	Dividers have an optional URL Field. If you include a URL, the Divider will display the URL in the form. Users can click on the link to open it in their browser.

#### Subsection Divider ####
-	**Subsection Divider** is used to separate metadata into logical blocks in your form.
-	Subsection Dividers only require a Display Name, which will be used as the divider message.
-	Subsection Dividers have smaller text than Dividers.
-	Subsection Dividers have an optional URL Field. If you include a URL, the Divider will display the URL in the form. Users can click on the link to open it in their browser.

#### Tags ####
-	**Tags** Fields let you constrain the values of a property while allowing entry of multiple values. This is commonly used in keywords-like scenarios where you want to limit what tags a user can apply. 
- Tags Fields will auto-complete when a user starts typing values. Tags only accepts arrays of text as its Option.
-	Similar to a dropdown, you configure the tag values in the **Options** tab.
-	While this Field type expects pre-defined value from its option list, you can enable users to enter their own values outside of the option list. To enable this feature, enable **Allow User Defined Values** on the Basic tab.
-	Tags do not support `parent` or `group`. For example, the following options will constrain the Field to the three possible values `dog`, `cat` and `bird`.
	```javascript
		["dog", "cat", "bird"]
	```
	You can use an array of objects with label and value pairs.
	```javascript
		[
			{
				"label":"Doggy",
				"value":"dog"},
			{
				"label":"Kitty",
				"value":"cat"
			}, 
			{
				"label":"Birdy",
				"value":"bird"
			}
		]
	```
#### URL Fields ####
-	**URL** Fields provide a single free-form text entry for a property.
-	The form will attempt to validate that the URL is formatted properly. This is a loose validation.
-   If the URL is valid, then the LinkOut icon will activate. When the user clicks on the icon, the default browser will open and display the URL's page.
    #### Dependencies ####
    You can optionally use **Dependencies** to set one or more Fields that must have data before a user can enter data in this Field. This Field will be disabled until there is a value present in the Field you specify in **Dependencies**.
	
    - To configure, choose one or more Fields from the **Dependencies** dropdown in the **Advanced** tab. The dropdown will display all currently defined Fields, so you will need to define Fields before you can use them as Dependencies for other Fields.


#### Multiple Text ####
-	**Multiple Text** Fields allow users to create multiple free-form text entries for a property.
-	Any text can be included in any specific entry.
-	By default, these entries will be included in an unordered list, or bag, in the XMP for the designated property.
-	To change the array type, select **Seq** or **Bag** from the **Array Type** menu on the Advanced Tab.
-	The form Field can display as a single line or multi line Field. For multi line, enable the **Multi Line** option in the Advanced tab.
	#### Dependencies ####
	You can optionally use **Dependencies** to set one or more Fields that must have data before a user can enter data in this Field. This Field will be disabled until there is a value present in the Field you specify in **Dependencies**.
	-	To configure, choose one or more Fields from the **Dependencies** dropdown in the **Advanced** tab. The dropdown will display all currently defined Fields, so you will need to define Fields before you can use them as Dependencies for other Fields.You can set one or more **Dependencies**.


As noted above, all Field types (except for Section and Subsection Dividers) will require a user to enter metadata namespace details. Here are some helpful tips for identifying common metadata namespace details using File Info:
- You can find the XMP namespace and prefix in the Raw Data panel. At the top of the Raw Data, there is a list of all of the namespaces defined in the file. These will start with the tag xmlns: and will follow the pattern xmlns:`prefix`="`namespaceURI`"
- In the example shown below, the prefix is `dc`, and the namespace URI is `http://purl.org/dc/elements/1.1`
- You can also find the XMP Property Name in the Raw Data. Property tags have the form <`prefix`:`propertyName`>
- In the example below, the entry for Keywords is highlighted. Keywords uses the property called `subject` in the namespace whose prefix is `dc`.
- It is common to add metadata to a file and then view the resulting formatting in File Info. Record the Namespace URI, Prefix and property for use in your View.

![Raw Data Specifics](https://github.com/adobe-dmeservices/custom-metadata/raw/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/Reading%20Metadata%20from%20File%20Info.png)
