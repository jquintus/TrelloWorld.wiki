TrelloWorld is a web service that allows you to automatically add comments to Trello cards when you push code to GitHub.  It is designed to be run as a free Azure website.  


# Installation

1. [Fork](https://help.github.com/articles/fork-a-repo/) this repo
1. Create an Azure website and configure it to deploy from your new GitHub repo
1. [[Configure the app key|ConfigureAppKey]]
1. [[Configure Trello Token|ConfigureTrelloToken]]
1. [[Configure GitHub Webhook|ConfigureGitHubWebhook]]
1. [[Optional Configuration|Optional-Configuration]]

# Usage

To use TrelloWorld once it has been installed, all you need to do is add `Trello(cardId)` to the message of your commit.  It will automatically update the Trello card with the commit message.

## FAQ

### But where do I find the Trello card id?

The card id is in the URL when the card is shown.  

For example, if the URL is trello.com/c/**DjNdcbpd**/1-name-of-card the id is `DjNdcbpd`

![](blob/master/TrelloWorld/TrelloWorld.Server/Assets/Trello_CardId.png?raw=true)

### Doesn't Trello use a short id and a long id?  Which one should I use?
Yes, each card in Trello can be represented with either a short id like `DjNdcbpd` and a long id like `550a12d212d6a0a5689f4cd7`.  You can use either one interchangeably.  TrelloWorld will find the right card and update it accordingly. 