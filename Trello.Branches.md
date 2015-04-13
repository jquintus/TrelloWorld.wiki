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
