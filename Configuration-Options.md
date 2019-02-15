## Module Configuration
Below is a screenshot of the module configuration options.
Please note this for site administrators only.

![](https://github.com/ramblerswebs/WikiImages/blob/master/CalendarModule/ConfigurationScreen.png)

### Details

* Unique ID - Normally left unchanged. Where more than one instance of the module is on the same page this field must be unique on the page ensuring the modules do not conflict with each other. 

* Groups to Display - Permits the administrator to limit which groups the user can select to download walks for. If only one is selected then the user is not provided with a choice. 

* Submit Button Text - This is the text to be displayed on the button to initiate the download. 

* Leading Information - Use this to provide information at the top of the module. If nothing is required, enter a space. 

* Trailing Information - Use this to provide information at the bottom of the module. If nothing is required, enter a space.

* Module Class Suffix - This is used to define a class suffix for styling the module. By default it supports Ramblers styling such as ramod_outlinexxxx. 

## Ramblers Groups
By default when installing the package all group definitions are downloaded from central office. As such no further configuration is required. However, in the following instances some manual configuration may be necessary
* Download of groups failed (due to timeout or other issue)
* Name of the group may be inaccurate (or there is a desire to change)
* New group needs to be added.

By selecting ‘Components’ from the menu the option of ‘Ramblers Calendar Download’ will be listed. On selection a view of the currently saved groups will be listed. A screenshot is shown below. 

![](https://github.com/ramblerswebs/WikiImages/blob/master/CalendarModule/GroupList.jpg)

Options available for the GroupList are
1. Refresh - Redownload the list of all groups from central office. 
2. Delete - Delete the selected groups from the list
3. Edit - Edit a selected group. Please note the Group code must be accurate as otherwise the associated module will not function correctly. 
4. New - Add a new Group into the list. Please note the GroupCode must exist in the json feed for walks to be identified. 

As a result of the above options it is possible to reset the list of groups available within the configuration of the module. However, prior to making any change please note the following. 

* When a module has already been configured with the correct groups a copy of the information is stored. As such to make any changes made within the list of Groups valid for a pre-existing module; then these must be re-selected within the module configuration page; including when the name of a group changes. 
