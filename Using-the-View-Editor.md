### **Using the View Editor**

1.	Metadata forms are called **Views**. Views are JSON files that can be edited manually or by using the **View Editor**. The Custom Metadata Panel for Bridge ships with an example View that includes all of the available form elements. It references some common metadata schemas and a custom metadata schema for a fictional Pet Rescue organization. You will likely want to adjust the View or create your own from scratch.

	The Custom Metadata Panel supports local and remote Views. To access the Settings, deselect all files in your Bridge window and then click the gear icon to open the Settings panel. You can also choose **Settings** from the flyout menu. 

	![Accessing View Editor](https://github.com/adobe-dmeservices/custom-metadata/blob/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/Accessing%20Configurator.jpg)

	You can import Views from a URL using the **Network Location** field. If you use URL, then you may need to provide access credentials, based on your server settings. We recommend that View JSON be publicly available to your users to avoid any access issues. Using URL-based View definition makes it easy for an administrator to centrally manage a View for a workgroup. 
	
	***Important note:** URL-based Views may not be editied directly using the View Editor. It is possible to save the JSON locally, and then edit it.*
	
	You can also by dragging and dropping a View onto your Settings panel. You can use a server-based file location, so long as you have read access to the server folder. It is common for an Asset Manager to create one or more Views and share them with their content creators, who can drop them onto the Settings panel as needed. You can see the path to the current View at the bottom of the Settings screen.

	![Metadata View Location](https://github.com/adobe-dmeservices/custom-metadata/blob/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/PathToViewDefinition.png)

	Once you load a new View, either by Network location or by drag and drop, you will need to save the View location and reload the panel. Click **Save JSON Location** to save your new View. Click **Done** to exit Settings and load the View.

	![Save JSON Location](https://github.com/adobe-dmeservices/custom-metadata/blob/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/saveJSONLocation.png)


2.	To open the View Editor, click **Open View Editor**. 

	![Accessing View Editor 2](https://github.com/adobe-dmeservices/custom-metadata/blob/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/Accessing%20Configurator%202.jpg)

3.	This opens the **View Editor** Panel. Once here, you can add metadata fields and/or edit existing metadata fields. 
	-	To create a new metadata field, click **Add Metadata**.
	-	To access existing metadata fields, click the **pencil icon** next to the applicable metadata field.

	![Accessing Metadata Fields](https://github.com/adobe-dmeservices/custom-metadata/blob/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/Accessing%20Metadata%20Fields.jpg)

4.	Once you edit or create a new metadata field, you will be presented with a pop-up like the one below. You must enter values on the Basic tab before you can enter values in other tabs. *Note: some common metadata properties have specific structures. Be sure you know what kind of data your desired property will accept before making a field with the Custom Metadata Panel.* 
	-	On the **Basic** tab, you can must enter the following properties for each Field:
		-	**Field Type** Choose from one of the options described in detail below
		-	**Display Name** The name of the field you want to display in the View when a user selects a file
		-	**XMP prefix** The short name for the XMP namespace in which your property resides. For instance, the **Dublin Core** namespace has an XMP prefix of `dc`.
		-	**XMP namspace** The URI that points to the XMP namespace definition in which your property resides. For instance, the  **Dublin Core** namespace has an XMP Namespace URI of `http://purl.org/dc/elements/1.1/`
		-	**XMP property name** The name of the specific metadata property to which you want to write the value of this field. For instance, within the Dublin Core namespace, the property `subject` is used for the Keywords that have been applied to an asset by Creative Cloud applications.
		-	**Read Only** You can set a field as read only. This will prevent users from entering data into this field.

	-	Other tabs may appear, based on the field type. Specific options for each field type are outlined below.

	![Managing Metadata Fields](https://github.com/adobe-dmeservices/custom-metadata/blob/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/Managing%20Metadata%20Fields.jpg) 

5.	In the **Field Type** Dropdown, a user can select the type of metadata field they would like to create. A user can choose one of the following Field Types:
	-	**AEM Tags** is a special case. We have pre-filled the properties for you on the Basic tab. After configuration, your tags will be available for entry in the panel. 
		-	This panel requires specially formatted JSON, which you will need to get from your AEM instance. You may need to contact your AEM administrator for assistance.
		-	For AEM 6.3 and under, this can be found at `your_AEM_URL/etc/tags.tagtree.json`
		-	For AEM 6.4+, this can be found at `your_AEM_URL/content/cq:tags.tagtree.json`
		-	Copy and paste the JSON from your browser into the **Options** panel to configure the field options.
		-	Users will now have access to the same tags that are configured in AEM.
		-	You can optionally use **Dependencies** to set one or more fields that must have data before a user can enter data in this field. This field will be disabled until there is a value present in the field you specify in **Dependencies**.
		-	To configure, choose one or more fields from the **Dependencies** dropdown in the **Advanced** tab. The dropdown will display all currently defined fields, so you will need to define fields before you can use them as Dependencies for other fields.

	-	**Date** fields alow users to select dates. The date picker will allow users to select a date and time from a calendar. It allows users to type values, and it will attempt to format the text as a date if necessary.
		-	You can optionally use **Dependencies** to set one or more fields that must have data before a user can enter data in this field. This field will be disabled until there is a value present in the field you specify in **Dependencies**.
			-	To configure, choose one or more fields from the **Dependencies** dropdown in the **Advanced** tab. The dropdown will display all currently defined fields, so you will need to define fields before you can use them as Dependencies for other fields.

	-	**Dropdown** fields allow users to select one value from a menu. 
		-	You can configure the values in the **Options** tab.
		-	Dropdown fields require an array of options. If you enter an array, the menu will display the values and will use those values when it writes XMP. For example,

   	    	```javascript 
			["dog", "cat", "bird"]
			```
          	You can also provide a label for each item to make it easier to read or if your users are familiar with another term for the value. Format your array to include `label` and `value` pairs for each item. The dropdown will show the `label` in the menu, but it will read and write the `value` from XMP. For example, this JSON makes a Dropdown for a field called *Pet Type* that describes the kind of pet in the photo.
			```javascript
		  	[
				{ "label": "Doggy", "value": "dog" },
				{ "label": "Kitty", "value": "cat" },
				{ "label": "Birdy", "value": "bird"}
			]
			```
          	
            #### Dependencies
			You can use **Dependencies**  in the **Advanced** tab to set one or more fields that must have data before a user can enter data in your Dropdown. Any field with Dependencies will be disabled until there is a value in each of the Dependency fields. For instance, you might want to disable the *Breed* dropdown until the *Pet Type* dropdown has a value. See **Dependencies** below for more details.
          
            #### Filter Options
			You can use **Filter Options** to specify one field whose value will be used to filter the values in your dropdown. See **Filter Options** below for more details on setting the Filter Options parent field. 
			
			Filter Options are defined by the `parent` key. You can use a single text value or an array of acceptable values, and the values must exactly match the `values`, not the `label`, from the field you choose in Filter Options.
          
            For example, if you had a Dropdown field called *Pet Type* with values "dog", "cat" and "bird", you could make a second field called "breed" that uses Pet Type to filter its options based on the value of `pet`. When the user selects "cat" as the breed, the menu defined below would show "Maine Coon" and "Other," because those have "cat" in their parent.
          
          	```javascript
			[
                { 	
					"label": "Schnauzer",
					"value": "schnauzer",
					"parent": "dog" 
				},
                {
					"label": "Maine Coon",
					"value": "maine_coon",
					"parent": "cat"
				},
                {
					"label": "Parrot",
					"value": "parrot",
					"parent": "bird"
				},
                {
					"label": "Other",
					"value": "Other",
					"parent": ["dog", "cat", "bird"]
				}
            ]
			```
			
	-	**Multi-Dropdown** fields allow users to select multiple value from a menu. It is functionally identical from a Dropdown, but it has an additional advanced configuration option: **Selection Groups**.
		-	While this field type expects pre-defined value from its option list, you can enable users to enter their own values outside of the option list. To enable this feature, enable **Allow User Defined Values** on the Basic tab.
		-	See **Dropdown** for details on basic configuration options, Filter Options and Dependencies.
		-	Multi-Dropdown will use a Bag by default to store entries. You can switch between **Bag** and **Seq** using the **Array Type** menu on the Advanced Tab.
	
			#### Selection Groups
			You can use **Selection Groups** to connect one or more items together to make bulk selection easier. Selection Groups are defined by the `group` key, and they require an array. When a user selects an item, all items whose `group` matches the selected item's `value` will also be selected. Selection Groups are common when certain values are usually selected together, such as product families or related items.

			For example, if a user selects "All Dogs" from the dropdown defined below, the `value` will be `all dogs`. This will automatically select all of the items with the group that matches `all dogs`. Groups can contain arrays of values, so items can belong to one or more selection group

			```javascript
			[
                { 	
					"label": "All Dogs",
					"value": "all dogs",
					"parent": "dog",
					"group": ["all dogs"]
				},
				{ 	
					"label": "All Cats",
					"value": "all cats",
					"parent": "cat",
					"group": ["all cats"]
				},
				{ 	
					"label": "Schnauzer",
					"value": "schnauzer",
					"parent": "dog",
					"group": ["all dogs"]
				},
				{ 	
					"label": "Doberman Pinscher",
					"value": "doberman",
					"parent": "dog",
					"group": ["all dogs"]
				},
				{ 	
					"label": "Chinook",
					"value": "chinook",
					"parent": "dog",
					"group": ["all dogs"]
				},
                {
					"label": "Maine Coon",
					"value": "maine_coon",
					"parent": "cat",
					"group": ["all cats"]
				},
				{
					"label": "Persian",
					"value": "persian",
					"parent": "cat",
					"group": ["all cats"]
				},
                {
					"label": "Parrot",
					"value": "parrot",
					"parent": "bird",
					"group": ["all birds"]
				},
                {
					"label": "Chicadee",
					"value": "chicadee",
					"parent": "bird",
					"group": ["all birds"]
				},
				{
					"label": "Other",
					"value": "Other",
					"parent": ["dog", "cat", "bird"],
					"group": ["Other"]
				}
            ]
			```

	-	**Text** fields provide a single free-form text entry for a property. 
		-	Any text can be included.
		-	The form field can display as a single line or multi line field. For multi line, enable the **Multi Line** option in the Advanced tab.
		-	Language Alternatives are supported.
			-	To use Language Alternatives, enable **Language Alternative** in the Advanced Tab.
			-	By default, this option will target the Default Language Alternative. You can select one or more specific languages in the Language Alternative(s) option. Single click on an option to enable it, and click on it again to disable it.
			-	Custom Metadata will assume the first choice above is the default Language Alternative. You can change it by choosing a different default Language Alternative in the **Default Language Alternative** dropdown. You can select only one default option.
		-	You can set one or more **Dependencies**. 
			-	Dependencies are fields that must contain data before this field will allow data entry.
			-	To enable Dependencies, choose one or more fields from the Dependencies dropdown on the Advanced Tab.


	-	**Multiple Text** fields allow users to create multiple free-form text entries for a property.
		-	Any text can be included in any specific entry.
		-	By default, these entries will be included in a bag in the XMP for the designated property.
			-	To change the array type, select **Seq** or **Bag** from the **Array Type** menu on the Advanced Tab.
		-	The form field can display as a single line or multi line field. For multi line, enable the **Multi Line** option in the Advanced tab.
		-	You can set one or more **Dependencies**. 
			-	Dependencies are fields that must contain data before this field will allow data entry.
			-	To enable Dependencies, choose one or more fields from the Dependencies dropdown on the Advanced Tab.

	-	**Section Divider** is used to separate metadata into logical blocks in your form. 
		-	Dividers only require a Display Name, which will be used as the divider message.

	-	**Tags** fields let you constrain the values of a property while allowing entry of multiple values. This is commonly used in keywords-like scenarios where you want to limit what tags a user can apply. Tags fields will auto-complete when a user starts typing values. Tags only accepts arrays of text as its Option.
		-	Similar to a dropdown, you configure the tag values in the **Options** tab.
		-	While this field type expects pre-defined value from its option list, you can enable users to enter their own values outside of the option list. To enable this feature, enable **Allow User Defined Values** on the Basic tab.
		-	Tags do not support `label`, `parent` or `group`. For example, the following options will constrain the field to the three possible values `dog`, `cat` and `bird`. 
			```javascript 
					["dog", "cat", "bird"]
			```

6.	As noted above, all field types (except for Section Divider) will require a user to enter metadata namespace details. Here are some helpful tips for identifying common metadata namespace details using File Info:
	-	You can find the XMP namespace and prefix in the Raw Data panel. At the top of the Raw Data, there is a list of all of the namespaces defined in the file. These will start with the tag xmlns: and will follow the pattern xmlns:`prefix`="`namespaceURI`"
	-	In the example shown below, the prefix is `dc`, and the namespace URI is `http://purl.org/dc/elements/1.1` 
	-	You can also find the XMP Property Name in the Raw Data. Property tags have the form <`prefix`:`propertyName`>
	-	In the example below, the entry for Keywords is highlighted. Keywords uses the property called `subject` in the namespace whose prefix is `dc`.
	-	It is common to add metadata to a file and then view the resulting formatting in File Info. Record the Namespace URI, Prefix and property for use in your View.

	![Raw Data Specifics](https://github.com/adobe-dmeservices/custom-metadata/blob/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/Reading%20Metadata%20from%20File%20Info.png)