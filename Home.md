Welcome to the TrelloWorld wiki!

# Installation

1. [Fork](https://help.github.com/articles/fork-a-repo/) this repo
1. Create an Azure website and configure it to deploy from your new GitHub repo
1. [[Configure the app key|ConfigureAppKey]]
1. [[Configure Trello Token|ConfigureTrelloToken]]
1. [[Configure GitHub Webhook|ConfigureGitHubWebhook]]

![](../blob/master/TrelloWorld/TrelloWorld.Server/Assets/Azure_Config.png?raw=true)

# Usage

To use TrelloWorld once it has been installed, all you need to do is add `Trello(cardId)` to the message of your commit.  It will automatically update the Trello card with the commit message.

**But where do I find the Trello card id?**

The card id is in the URL when the card is shown.  

For example, if the URL is trello.com/c/**DjNdcbpd**/1-name-of-card the id is `DjNdcbpd`

![](../blob/master/TrelloWorld/TrelloWorld.Server/Assets/Trello_CardId.png?raw=true)