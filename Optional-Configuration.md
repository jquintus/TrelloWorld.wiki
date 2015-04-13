The following  values can be supplied in the web.config or customized through the Azure Management Portal in the same was as the [[app key|ConfigureAppKey]] or [[Trello token|ConfigureTrelloToken]].  If left blank, they will use their default settings.

All settings are optional and have sensible defaults.

The following  values can be supplied in the web.config or customized through the Azure Management Portal in the same was as the [[app key|ConfigureAppKey]] or [[Trello token|ConfigureTrelloToken]].  If left blank, they will use their default settings.

All settings are optional and have sensible defaults.

| Key          | Summary     |
| ------------ |-------------|
| [[Trello.Branches | Configuration_Branches]]            | Branches to listen to |
| [[Trello.CardIdRegex | Configuration_CardIdRegex]]         | Regular expression to used to find the card id in the commit message |
| [[Trello.IncludeCardId | Configuration_IncludeCardId]]       | Whether or not to strip out the Trello card id from the message pushed to Trello |
| [[Trello.IncludeLinkToCommit | Configuration_IncludeLinkToCommit]] | Whether or not to include a link back to the git commit on the Trello card |


## Branches
| | |
| ------------ |-------------|
| **Key**      | Trello.Branches | 
| **Default**  | *empty string* | 
| **Examples**  | master | 
|               | master,branch1; branch2 | 

### Description
A comma or semicolon seperated list of branches to watch.

If set to empty, all commits are pushed to Trello.
If set a value, only branches listed will be listend to when pushing to Trello

### Examples
With the following value

    master, release

Trello cards will only be updated when a commit is pushed to the `master` or `release` branch.

## CardIdRegex
| | |
| ------------ |-------------|
| **Key**      | Trello.CardIdRegex | 
| **Default**  | trello\s*\(\s*(?<cardId>\w+)\s*\) | 
### Description
This regular expression will be used to find the Trello card id in the commit message.  The default value will search for ids in the format of `Trello(<cardId>)`

**Notes**
* Use a named group `cardId` in the regular expression to specify the card id.
* All regular expressions will be case insensitive.

## IncludeCardId
| | |
| ------------ |-------------|
| **Key**      | Trello.IncludeCardId | 
| **Default**  | false | 
### Description
When set to `false`, the Trello card id found with the [[CardIdRegex | OptionalConfiguration#cardidregex]] will be stripped out of the commit message before being pushed to Trello.

When set to `true` the commit message will retain the card id unchanged.

### Examples
**True**

The message 

    Made flux capacitor more efficient.  
    Flux capicitor only needs 1.12 gigawats
    Trello(YL2Iyg4I)
    
Will be sent as

    Made flux capacitor more efficient.  
    Flux capicitor only needs 1.12 gigawats

**False**

The message 

    Made flux capacitor more efficient.  
    Flux capicitor only needs 1.12 gigawats
    Trello(YL2Iyg4I)
    
Will be sent as

    Made flux capacitor more efficient.  
    Flux capicitor only needs 1.12 gigawats
    Trello(YL2Iyg4I)

## IncludeLinkToCommit

| | |
| ------------ |-------------|
| **Key**      | Trello.IncludeLinkToCommit | 
| **Default**  | false | 
### Description
### Examples

