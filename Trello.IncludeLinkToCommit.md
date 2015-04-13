| | |
| ------------ |-------------|
| **Key**      | Trello.IncludeLinkToCommit | 
| **Default**  | false | 
### Description
When set to true, a link back to the commit will be included in the message pushed to Trello.

### Examples

**True**

The message 

    Made flux capacitor more efficient.  
    Flux capicitor only needs 1.12 gigawats
    Trello(YL2Iyg4I)
    
Will be sent as

    Made flux capacitor more efficient.  
    Flux capicitor only needs 1.12 gigawats
    Trello(YL2Iyg4I)
    https://github.com/doc/DeLorean/commit/5c6a653b95294dc0ab3a7f388971dfe2cbd0da4b

**False**

The message 

    Made flux capacitor more efficient.  
    Flux capicitor only needs 1.12 gigawats
    Trello(YL2Iyg4I)
    
Will be sent as

    Made flux capacitor more efficient.  
    Flux capicitor only needs 1.12 gigawats
    Trello(YL2Iyg4I)

