### **Using the Tab Manager**
Metadata Views can be organized into **Tabs**. Each tab has a corresponding **View**, defined by a View JSON file. When you create a new Tab, you must include a View. You can load a View JSON that had been exported by another user, load a pre-defined View from the example Views, or enter a URL to load a View JSON from a network location.
1. To open the **Tab Manager**, navigate to **Preferences** and click on the **Tab Management** button. The Tab Manager will open in a new window.\
![Locating the Tab Management button on the Preferences Tab](https://github.com/adobe-dmeservices/custom-metadata/assets/2659225/f2d7cb39-a177-4952-91c0-d9c1f8b5125d)

2. Click **(+ Create New Tab)** to add a new empty Tab. Click **(+ Add Example Tab)** to choose a tab fom the library of pre-built Tabs. This is the easiest way to get started with Custom metadata Panel. You can also edit an existing Tab's details by clicking on its pencil icon.\
![The Tab Manager window](https://raw.githubusercontent.com/adobe-dmeservices/custom-metadata/refs/heads/master/Images_CEP_%20Adobe%20Bridge%20User%20Guide/Create_new_tab.png)

3. Each Tab requires a name and a JSON definition file for its associated View, which can be stored on a Network location or locally. If you create a Tab using the pre-built examples, then the name will be pre-populated and the JSON will be created automatically.\
![Entering a name for a Tab in the Tab Manager](https://github.com/adobe-dmeservices/custom-metadata/assets/2659225/46b25636-3a2b-4fe7-b57e-700144cbd4e0)

4. If you choose **Local**, you can then either import an existing JSON via drag and drop or by clicking on the drop area, or you can create a new one. To create a new View, click **Create New**. This will open the View Editor. When you are finished creating a new View, Save the View and close the window.

5. If you choose **Network**, enter a URL that resolves directly to an accessible View JSON file, not a web page containing a JSON preview. Use your organization's approved hosting/access policy; do not embed credentials in the View or URL. A URL-based View lets an administrator manage a workgroup definition centrally; updates are picked up on a subsequent load.
	
	***Important note:** URL-based Views may not be editied directly using the View Editor. It is possible to save the JSON locally, and then edit it.*

6. You can delete Tabs by selecting one or more Tabs, and then clicking on the red **Delete Selected** button.

7. You can reorder tabs by selecting one or more Tabs, and then dragging them up and down.

8. When you are done adding, editing, reordering or deleting Tabs, click **Save**. This will close the Tab Manager. You will need to click **Done**.

_NOTE: The three default Tabs' Views cannot be edited. You can reorder them. delete them, copy fields from them, or export the JSON files. These are included in the built-in Tabs/Views, so you can always recreate them._

### Remote Views and shared configuration

**Network** means an HTTP(S) JSON URL. A filesystem network share uses **Local** with its filesystem path. **Current Template Path** in the View Editor opens the local containing folder or the remote JSON URL.

Lightroom Classic 2.0.31 loads remote Views in the background on each load, without caching or silently substituting another View after an error. Add/edit Tabs in CEP; use Lightroom's Plugin Manager to inspect **Active template** and **Settings file**, and **Choose Template...** where available. See [Lightroom Classic](Custom-Metadata-Panel-in-Lightroom-Classic).

If a View cannot load, use [guided recovery](Troubleshooting-Views). Continuing without broken fields does not repair its JSON. See [Tab/settings JSON](Advanced-Configuration-Tabs-and-Presets) for exact location keys and path tokens.