##Configure Token##

### Getting the Token ###
You will need to tell Trello to allow us to send updates.  Go to the below link and click the **Allow** button to create the authorization token. 

[Authorize in Trello](https://trello.com/1/connect?key=your_app_key&name=TrelloWorld&response_type=token&scope=read,write&expiration=never)

[![Authorize in Trello](../blob/master/TrelloWorld/TrelloWorld.Server/Assets/Trello_Authorize.png?raw=true)](https://trello.com/1/connect?key=your_app_key&name=TrelloWorld&response_type=token&scope=read,write&expiration=never)

You will be redirected to a page displaying your brand new shiny token

![Trello Token](../blob/master/TrelloWorld/TrelloWorld.Server/Assets/Trello_Token.png?raw=true)

### Setting the Token ###

Log on to the [Azure Management Portal](https://manage.windowsazure.com/)  and go to the configuration tab for this website. 

![](../blob/master/TrelloWorld/TrelloWorld.Server/Assets/Azure_Config.png?raw=true)


Scroll down to the **app settings** section and enter a new setting 

- **KEY**:  Trello.Token
- **VALUE**:  [the token you got from Trello]

![](../blob/master/TrelloWorld/TrelloWorld.Server/Assets/Azure_AppSettings.png?raw=true)


*Note*: Trello.Key was filled in during our previous step.

## Next ##
[[Configure GitHub Webhook|ConfigureGitHubWebhook]]