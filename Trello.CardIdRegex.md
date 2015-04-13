| | |
| ------------ |-------------|
| **Key**      | Trello.CardIdRegex | 
| **Default**  | trello\s*\(\s*(?<cardId>\w+)\s*\) | 
### Description
This regular expression will be used to find the Trello card id in the commit message.  The default value will search for ids in the format of `Trello(<cardId>)`

**Notes**
* Use a named group `cardId` in the regular expression to specify the card id.
* All regular expressions will be case insensitive.
