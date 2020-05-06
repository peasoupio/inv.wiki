Here is a quick reminder of INV files best practices:
#### Only one INV object per file
To avoid more complexity, you should always keep yourself to 1 INV object.

Ok:  
 ```groovy
inv {
    name 'my-inv'
}
```
Not ok:  
```groovy
inv {
    name 'my-inv'
}
inv {
    name 'my-second-inv'
}
```

#### Use 'need' and 'publish' suffix for delegated (or shared) broadcast and require statement
It may seem strange, but an arbitrary convention is better than no convention.
Delegated (or shared) statements are a necessity for a complete ecosystem, but they are more difficult to maintain than a regular statement.
You will need some kind of visual trait to determine whether or not a closure is bound to the callee settings.

By convention,  
when you wish to broadcast something, add the 'publish' suffix to your closure/method.
when you wish to require something, add the 'need' suffix to your closure/method.

Suffixes 'require' and 'broadcast' are not recommended to distinguish more easily owned statements against delegated statements.

###### Broadcast
Ok:  
 ```groovy
inv {
    ...
    broadcast $inv.Something using {
        ready {[
            publishElse: {
                broadcast $inv.Else
            }           
        ]}   
    }
}
```
Not ok:  
```groovy
inv {
    ...
    broadcast $inv.Something using {
        ready {[
            getElse: {
                broadcast $inv.Else
            }           
        ]}   
    }
}
```

###### Require
Ok:  
 ```groovy
inv {
    ...
    broadcast $inv.Something using {
        ready {[
            needElse: {
                require $inv.Else
            }           
        ]}   
    }
}
```
Not ok:  
```groovy
inv {
    ...
    broadcast $inv.Something using {
        ready {[
            requireElse: {
                require $inv.Else
            }           
        ]}   
    }
}
```
 
