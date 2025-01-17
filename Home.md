# Welcome to the **_Custom Title_** wiki!
This plugin adds the ability to use a custom title tag.

## Install:
* Download and add to `/plugins/` folder.
* Activate plugin.
* Settings found in `Plugins Tab > Sidebar`

![image](https://github.com/user-attachments/assets/bd91d2f3-d349-4f9e-b269-2511aad12ea0)

## Usage
* Add the 
`<?php echo(get_custom_title_tag()); ?>` placeholder to your template.

You can use the following variables:

* `%sitename%` – Name of the website (as defined in GetSimple setup)
* `%pagetitle%` – Title of the current page (as set in the editor)
* `%parenttitle%` – Title of the current pages parent page (if it exists)
* `%menutitle%` – Title of the current page's menu item (if it has one)

