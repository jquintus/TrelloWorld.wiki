## Optional Configuration
The following  values can be supplied in the web.config or customized through the Azure Management Portal in the same was as the [[app key|ConfigureAppKey]] or [[Trello token|ConfigureTrelloToken]].  If left blank, they will use their default settings.

All settings are optional and have sensible defaults.

### Branches
| | |
| ------------ |-------------|
| **Key**      | Trello.Branches | 
| **Default**  | *empty string* | 
| **Examples**  | master | 
|               | master,branch1; branch2 | 

#### Description
A comma or semicolon seperated list of branches to watch.

If set to empty, all commits are pushed to Trello.
If set a value, only branches listed will be listend to when pushing to Trello

#### Examples
With the following value

    master, release

Trello cards will only be updated when a commit is pushed to the `master` or `release` branch.

### CardIdRegex
| | |
| ------------ |-------------|
| **Key**      | Trello.CardIdRegex | 
| **Default**  | trello\s*\(\s*(?<cardId>\w+)\s*\) | 
#### Description
This regular expression will be used to find the Trello card id in the commit message.  The default value 
#### Examples

### IncludeCardId
| | |
| ------------ |-------------|
| **Key**      | Trello.IncludeCardId | 
| **Default**  | false | 
#### Description
#### Examples

### IncludeLinkToCommit

| | |
| ------------ |-------------|
| **Key**      | Trello.IncludeLinkToCommit | 
| **Default**  | false | 
#### Description
#### Examples

