# Console command: dictionary get

# Dictionary get

Display the value of the requested key loaded from the database dictionary.

## Syntax

{{{dictionary get <key>}}}

Where:

- key            The key to search

## Example

    > dictionary get obama
    --------------------------------------------------
    Class: Person   id: 5:4   v.1
    --------------------------------------------------
                  parent : null
                children : [Person@5:5{parent:Person@5:4,children:null,name:Malia Ann,surname:Obama,city:null}, Person@5:6{parent:Person@5:4,children:null
    ,name:Natasha,surname:Obama,city:null}]
                    name : Barack
                 surname : Obama
                    city : City@-6:2{name:Honolulu}
    --------------------------------------------------

To know all the keys stored in the database dictionary use the [[Console Command Dictionary Keys|dictionary keys]] command.

For complete index (and dictionary) guide look at [[Indexes|Index guide]].

This is a command of the Orient console. To know all the commands go to [[Console Commands|Console commands]].