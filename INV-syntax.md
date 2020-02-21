*INV*'s has its own DSL using the *Groovy* framework.  

This is the syntax for implementing an *INV*:  
```groovy
inv {

    /*
        Define the name of the new INV object. Defaults to Script name
    
        @required
        @type String
        @default Current file name. Per example filename "MyInv.groovy" would give "MyInv" and
                 "MyInv/inv.groovy" would result "MyInv"
    */
    name "MyName"

    /*
        Define the path for this Inv. The parent folder of the physical file is the default value.
        
        @optional
        @type String
        @default None, value required
    */
    path "./my/path/..."

    /*
        Determines if this INV should be in first position when digestion occurs.
        By default, it is false.    

        @optional
        @type Boolean
        @default None, value required
    */
    pop false
    
    /*
        Determines if this INV should be in last position when digestion occurs.
        By default, it is false.
    
        @optional
        @type Boolean
        @default None, value required
    */
    tail false

    /*
        Define a shorthand broadcast statement. 
        Each broadcast needs a *name* (below it's "MyBroadcastStatement").
        Also, it allows associating a unique identifier.  
        
        @optional
        @type Object
        @default None, value required
    
        @param id
            Sets the unique identifier.             
    
            @type Object, Map
            @default By default, identifier uses the String "undefined".
    */
    broadcast inv.MyBroadcastStatement
    broadcast inv.MyBroadcastStatement("myFirstId")
    broadcast inv.MyBroadcastStatement(myId: 1)

    /*
        Define a broadcast statement using specific options and events
        It is a sub-option of the shorthanded broadcast statement.
    
        @type Object
        @default None, value required
    */
    broadcast inv.MyBroadcastStatement using {
    
        /*
            Same as the shorthanded version using the syntax 'inv.MyName(myId)', but does not have a default value.
            
            @optional
            @type Object, Map
            @default None, value required
        */
        id "String"
        id myMap
        
        /* 
            Define a callback when a broadcast is ready to process.
            It allows returning a response to any requirement statement (see below).
            
            Per example, you could return :
                ready  {
                    return [
                        myProperty: "foo",
                        myMethod: { "bar" }
                    ]
                }
                      
            To define a default callback upon resolution on the REQUIRE side, use the method name '$'.
            Per example:
                ready {
                    return [
                        $: { println "foobar" }
                    ] 
                }
            In other words, each time a requirement statement is met with this broadcast, 'println "foobar"' will be raised.

            REALLY IMPORTANT:
                Upon calling a method from the response, EVERY broadcast or require made are assigned to
                the callee INV and not to this one.
                In other words, each response methods define here is DELEGATED to its callee.
    
            @optional
            @type Closure
            @default None, value required
            @return A Map object. Null is allowed.
        */
        ready { 
            // Your code here...
        }
    }

    /*
        Define a shorthand requirement statement. 
        Each requirement needs a *name* (below it's "MyRequireStatement").
        Also, it allows associating a unique identifier.  
        
        @optional
        @type Object
        @default None, value required
    
        @param id
            Sets the unique identifier.             
    
            @type Object, Map
            @default By default, identifier uses the String "undefined".
    */
    require inv.MyRequireStatement
    require inv.MyRequireStatement("myFirstId")
    require inv.MyRequireStatement(myId: 1)

    /*
        Define a requirement statement for which the broadcast "response" is automatically referenced by 
        a property (below it is "$myResponse").
        It is a sub-option of the require statement.
        The property is available in the NEXT scope. This includes step().
        Will work:
            require inv.Something into '$something'
            broadcast inv.Else using {
                ready {
                    $something...
                }
            }
        Will NOT work:
            require inv.Something into '$something'
            require inv.Else($something...)

        By convention, you should add "$" before the name. 
    
        @optional
        @type String
        @default None, value required
    */ 
    require inv.MyRequireStatement into "$myResponse"

    /*
        Define a requirement statement using specific options and events
        It is a sub-option of the shorthanded require statement.
    
        @type Object
        @default None, value required
    */
   require inv.MyRequireStatement using {
    
        /*
            Same as the shorthanded version using the syntax 'inv.MyName(myId)', but does not have a default value.
            
            @optional
            @type Object, Map
            @default None, value required
        */
        id "String"
        id myMap
    
        /*
            Indicates if this requirement is allowed to unbloat.
            By default, false.

            Unbloat occurs when no statements match the requirement statement.  
            It is an attempt to "unbloat" and keep on the work.
            Usually, only 'non-vital' OR omnipresent requirements should be unbloatable. For example an Artifact.            

            @optional
            @type Boolean
            @default None, value required
        */
        unbloatable Boolean
    
        /*
            Indicates if this requirement statement uses the default call of the matching broadcast. 
            By default, true.
    
            You would want to disable defaults in case a where a broadcast response covers multiple contexts in which you would consume specific files.
            Per example:
                inv.MyGenericBroadcast using {
                    ready {[
                        $: {
                            return path.listFiles() <---
                        }   
                    ]}
                }
            
            @optional
            @type Boolean
            @default None, value required
        */
        defaults Boolean
  
        /*
            Define a callback when the requirement statement is met.
            
            Within the callback, property 'response' and 'resolvedBy' are available.        
            response: An object reference to methods and/or properties made available by the matching broadcast statement. 
            resolvedBy: The name of the matching broadcast.
        
            Upon calling a method from a response, EVERY broadcast or require made are assigned to THIS INV and not from the matching broadcast.
            In other words, each response methods DELEGATE it's context to its consumer.

            @optional
            @type Closure
            @default None, value is required
        */
        resolved { 
            // Your code...          
        } 

        /*
            Define a callback when a requirement statement is NOT met AND is unbloatable.

            @optional
            @type Closure
            @default None, value is required
        */
        unresolved {
            // Your code here...
        }
    }

    /*
        Define a callback when the INV is at the beginning of the sequencing process.
    
        @optional
        @type Closure
        @default None, value required
    */
    ready {
        // Your code here...
    }

    /*
        Define a new step that acts as a "group wait".
        It is raised only when ALL previous statements (require or broadcast) are met.
    
        It is a way to generate dynamic statements using previous statement responses.

        @optional
        @type Closure
        @default None, value required
    */
    step {
        // Your code here...
    }
}
```
For more examples, check [here](https://github.com/peasoupio/inv/tree/master/src/main/example)