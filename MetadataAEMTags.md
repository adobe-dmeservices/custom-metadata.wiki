#### AEM Tags ####
**AEM Tags** is a special case. We have pre-filled the properties for you on the Basic tab. After configuration, your tags will be available for entry in the panel. 

This panel requires specially formatted JSON, which you will need to get from your AEM instance. You may need to contact your AEM administrator for assistance. 
- For AEM 6.3 and under, this can be found at `your_AEM_URL/etc/tags.tagtree.json` - For AEM 6.4+, this can be found at `your_AEM_URL/content/cq:tags.tagtree.json` 
- Copy and paste the JSON from your browser into the **Options** panel to configure the field options. 
- Users will now have access to the same tags that are configured in AEM. 

#### Dependencies ####
You can optionally use **Dependencies** to set one or more fields that must have data before a user can enter data in this field. This field will be disabled until there is a value present in the field you specify in **Dependencies**. [Learn more about Dependencies](https://github.com/adobe-dmeservices/custom-metadata/wiki/Assigning-Dependencies)
- To configure, choose one or more fields from the **Dependencies** dropdown in the **Advanced** tab. The dropdown will display all currently defined fields, so you will need to define fields before you can use them as Dependencies for other fields.