| | |
| ------------ |-------------|
| **Key**      | Trello.CardIdRegex | 
| **Default**  | trello\s*\(\s*(?<cardId>\w+)\s*\) | 
### Description
This regular expression will be used to find the Trello card id in the commit message.  The default value will search for ids in the format of `Trello(<cardId>)`

**Notes**
* Use a named group `cardId` in the regular expression to specify the card id.
* All regular expressions will be case insensitive.

### Additional Examples
If your card has the url https://trello.com/c/fLux88/1955-save-Marty your card id is fLux88.  These other regular expressions can help you parse that out.

| **Description** | **Sample**  | **Regex** |
| ------------ |-------------|-------------|
|Default |  Trello(flux25)      | `trello\s*\(\s*(?<cardId>\w+)\s*\)`  | 
| Full card URL |  https://trello.com/c/fLux88/1955-save-Marty  | `trello.com/c/(?<cardId>\w+)/` | 
|Either default or full URL | *either of the above* | `trello\s*\(\s*(?<cardId>\w+)\s*\)|trello.com/c/(?<cardId>\w+)/` |

