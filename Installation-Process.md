## Uninstall the older version of cucumber-eclipse plugin

- To use the latest features of this plugin you must have to uninstall the older version of cucumber-eclipse plugin for your Eclipse.
* To uninstall cucumber-eclipse feature : Run **Help > About Eclipse > Installation Details**, select the **Cucumber Eclipse Feature** and click **Uninstall**.(On Macintosh it is Eclipse > About Eclipse > Installation Details.)
* As there is no mechanism within Eclipse to permanently and physically uninstall a feature and its plug-ins, you will have to manually remove the files associated with the cucumber-eclipse features and plugin when Eclipse is not running.
* From the **eclipse/features** directory, delete the cucumber-eclipse feature directory named as **cucumber.eclipse.feature_version**.
* From the **eclipse/plugins** directory. delete the cucumber-eclipse plug-in jars named as : **cucumber.eclipse.editor_version.jar**,**cucumber.eclipse.steps.integration_version.jar**,**cucumber.eclipse.steps.jdt_version.jar**.
* **Note:** Be very cautious as to which files you delete, and always have a backup of your Eclipse directory. If you remove the wrong files from these directories, you may have quite some trouble restoring your Eclipse to a stable state. Therefore, unless your hard disk storage capacity is extraordinarily limited, it is recommended that you simply leave the physical files in place.
* Remove cucumber-eclipse plgin url : Run **Window > Preferences > Install/Update > Available Software Sites**, Select name/location of **Cucumber-Plugin** and Click **Remove**, Click **Ok**.
* Now **Restart** your eclipse.

## Installation of this cucumber-eclipse plugin
* To install this plugin from eclipse : Run **Help > Install New Software**, use this URL : http://motivecxs.github.io/cucumber-eclipse/update-site/ in **Work with:** input box, Select the check-box for '**Cucumber Eclipse Plugin**', Select **Next** as per the instruction shown during installation.
* Now **Restart** your Eclipse after completion of instruction.
* Now cucumber-eclipse plugin is installed successfully in your eclipse.