##  Make sure to configure the Trello app key in Azure  ##

### Getting the App Key ###

The app key can be found on [Trello's Developer Page](https://trello.com/app-key) 

Paste the value found in the **Key** section. 

![Trello's Developer Page](../blob/master/TrelloWorld/TrelloWorld.Server/Assets/Trello_Developer_Page.png?raw=true)

### Setting the App Key ###
Log on to the [Azure Management Portal](https://manage.windowsazure.com/)  and go to the configuration tab for this website. 

![](../blob/master/TrelloWorld/TrelloWorld.Server/Assets/Azure_Config.png?raw=true)


Scroll down to the **app settings** section and enter a new setting 

- **KEY**:  Trello.Key
- **VALUE**:  [the key you got from Trello]

![](../blob/master/TrelloWorld/TrelloWorld.Server/Assets/Azure_AppSettings.png?raw=true)


*Note*: Trello.Token will be filled in during the next step.

## Next ##
[[Configure Trello Token|ConfigureTrelloToken]]
