The following  values can be supplied in the web.config or customized through the Azure Management Portal in the same was as the [[app key|ConfigureAppKey]] or [[Trello token|ConfigureTrelloToken]].  If left blank, they will use their default settings.

All settings are optional and have sensible defaults.

The following  values can be supplied in the web.config or customized through the Azure Management Portal in the same was as the [[app key|ConfigureAppKey]] or [[Trello token|ConfigureTrelloToken]].  If left blank, they will use their default settings.

All settings are optional and have sensible defaults.

| Key          | Summary     |
| ------------ |-------------|
| [[Trello.Branches ]]            | Branches to listen to |
| [[Trello.CardIdRegex ]]         | Regular expression to used to find the card id in the commit message |
| [[Trello.IncludeCardId ]]       | Whether or not to strip out the Trello card id from the message pushed to Trello |
| [[Trello.IncludeLinkToCommit ]] | Whether or not to include a link back to the git commit on the Trello card |
