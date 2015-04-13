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
