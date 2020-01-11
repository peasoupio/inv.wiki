*INV*'s has its own DSL using the *Groovy* framework.  

#### INV file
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
        Define a shorthand broadcast statement. 
        Each broadcast needs a *name* (below it's "MyInvNetworkValuable").
        Also, it allows to associate a unique identifier.  
        
        @optional
        @type Object
        @default None, value required
    
        @param id
            Sets the unique identifier.             
    
            @type Object, Map
            @default By default, identifier uses the String "undefined".
    */
    broadcast inv.MyInvNetworkValuable
    broadcast inv.MyInvNetworkValuable("myFirstId")
    broadcast inv.MyInvNetworkValuable(myId: 1)

    /*
        Define a broadcast statement using specific options and events
        It is a sub option of the shorthanded broadcast statement.
    
        @type Object
        @default None, value required
    */
    broadcast inv.MyInvNetworkValuable using {
    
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
            It allows to return a response to any requirement statement (see below).
            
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
                In other words, each response methods define here are DELEGATED to its callee.
    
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
        Each requirement needs a *name* (below it's "MyInvNetworkValuable").
        Also, it allows to associate a unique identifier.  
        
        @optional
        @type Object
        @default None, value required
    
        @param id
            Sets the unique identifier.             
    
            @type Object, Map
            @default By default, identifier uses the String "undefined".
    */
    require inv.MyInvNetworkValuable
    require inv.MyInvNetworkValuable("myFirstId")
    require inv.MyInvNetworkValuable(myId: 1)

    /*
        Define a requirement statement for which the broadcast "response" is automatically referenced by 
        a property (below it is "$myResponse").
        It is a sub option of the require statement.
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
    require inv.MyInvNetworkValuable into "$myResponse"

    /*
        Define a requirement statement using specific options and events
        It is a sub option of the shorthanded require statement.
    
        @type Object
        @default None, value required
    */
   require inv.MyInvNetworkValuable using {
    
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

            Unbloat occurs when no statements matches the requirement statement.  
            It is an attempt to "unbloat" and keep on the work.
            Usually, only 'non-vital' OR omnipresent requirements should be unbloatable. Per example: an Artifact.            

            @optional
            @type Boolean
            @default None, value required
        */
        unbloatable Boolean
    
        /*
            Indicates if this requirement statement uses the default call of the matching broadcast. 
            By default, true.
    
            You would want to disable defaults in case a where a broadcast response covers multiple contexts in which you would consumes specific files.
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
            Define a callback when requirement statement is met.
            
            Within the callback, property 'response' and 'resolvedBy' is available.        
            response: An object reference to methods and/or properties made available by the matching broadcast statement. 
            resolvedBy: The name of the matching broadcast.
        
            Upon calling a method from a response, EVERY broadcast or require made are assigned to THIS INV and not from the matching broadcast.
            In other words, each response methods DELEGATE it's context ot its consumer.

            NOTE: Methods and properties inside "response" are available at the top-level too. 
                  Per example, both calls are valid (if broadcast returned a 'myClosure' method):
                       response.myClosure()
                       myClosure()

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
        Define a new step which act as a "group wait".
        It is raises only when ALL previous statement (require or broadcast) are met.
    
        It is a way to generate dynamic statement using previous statement responses.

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

#### SCM file
This is the syntax for implementing an *SCM*:
```groovy
scm {

    /*
        Define the name of the new SCM object.

        name is accessible within hooks and ask statement by inserting ${name}
        Per example: 
            hooks {
                init "echo 'What's me ${name}?'"
            }
    
        @required
        @type String
        @default None, value required
    */
    name "MyName"

    /*
        Define the path for this SCM.
        Path CAN be not existing upon processing, but it acts as flag to indicate which hook to process.

        If path is not existent, "init" is called.
        If path is existent, "update" is called.

        path is accessible within hooks and ask statement by inserting ${path}
        NOTE: ${path} is an instance of java.io.File, not String
        Per example: 
            hooks {
                init "mkdir ${path.absolutePath}"
            }
                

        @require
        @type String
        @default None, value required
    */
    path "./my/path/..."
    
    /*
        Define the source access point.
        It can be the git http or ssh address, same thing for SVN and the other SCM tool.

        src is accessible within hooks and ask statement by inserting ${src}
        Per example: 
            hooks {
                init "git clone ${src}"
            }

        @optional
        @type String
        @default None, value required
    */
    src "http://...."

    /*
        Define the entry point(s) for this SCM.
        When "init" hook is completed successfully, entry point files are expected to be available in the path filesystem.
        Entry point, with the path (see above), the full path for INV to process INV files.

        entry support multiple lines for multiple entry points.
        Empty lines are skipped.
        Per example:
        entry '''
Entry1.groovy
Entry2.groovy
'''

        entry is accessible within hooks and ask statement by inserting ${entry}
        NOTE: ${path} is an instance of Collection<String>, not String
        Per example: 
            hooks {
                init "echo 'my entry is ${entry[0]}'"
            }

        @optional
        @type String
        @default None, value required
    */
    entry "inv.groovy"
    entry """
entry1.groovy
entry2.groovy
"""
    /*
        Define the hooks commands execution timeout threshold in milliseconds.
        By default, timeout is 60000.

        timeout is accessible within hooks and ask statement by inserting ${timeout}
        Per example: 
            hooks {
                init "timeout ${timeout} ..."
            }

        @optional
        @type Integer
        @default None, value required
    */
    timeout 30000

    /*
        Define the ask statement for this SCM.
        It allows to predefine questions for the end-user upon using this SCM.
        
        It is quite useful when you want the user to choose the source and target branch during hook's init.

        INV Composer uses this statement durant the Configure step.

        @optional
        @type Closure
        @default None, value required
    */
    ask {
    
        /*
            Define a parameter to the SCM.
            Upon resolution by the end-user, each resolved parameter is available inside hooks


            Per example:
                ask {
                    parameter "source", "Source branch", [defaultValue: "master"]
                    parameter "target", "Source branch"
                }
                hooks {
                    init """
git clone -b ${source} ${src}
git checkout -b ${target}
git push ${target}:${target} 
                }
            This is a simple implementation on how we could handle source and target branches during hook's init.

            @param parameterName
                Sets the parameter's name.             
                This is the name you would use within hooks.
        
                @required
                @type String
                @default None, value required

            @param usage
                Sets the usage text.             
        
                @required
                @type String
                @default None, value required

            @param Map Options of this parameter
    
                @option defaultValue
                    Sets the default value for the parameter.             
            
                    @optional
                    @type String
                    @default None, value required

               @option required
                    Indicates this parameter MUST have a valid value
                    By default, true.             
            
                    @optional
                    @type Boolean
                    @default None, value required
    
                @option values
                    Sets static values for this parameter.
                    
                    Per example:
                        ask {
                            parameter "myArrayValues", "This is a static array of values", [
                                values: ["value1", "value2"]
                            ]
                        }
                    In this case, the user would be offered with two values "value1" and "value2.
    
                    @optional
                    @type List<String>
                    @default None, value required
    
                @option command
                    Sets values to be resolved by command(s).
    
                    Per example: 
                        ask {
                            parameter "source", "Select the source branch", [
                                defaultValue: "master", 
                                command: "git ls-remote ${src}"
                            ]
                        }
                    In this case, INV would execute "git ls-remote ${src}" (see how we reuse ${src}). 
                    NOTE: This command list remote branches for a git repository.
        
                    Multiple lines are not recommended.
            
                    @optional
                    @type String
                    @default None, value required

                @option filter
                    Sets the filter callback for values.
                    Closure input is a String representation of a single-line of the command output.
                    
Returning NON-EMPTY String means the returned value will be shown to the end-user.
                    Returning EMPTY or NULL means the line will NOT be shown to the end-user.
                    
                    Per example: 
                        ask {
                            parameter "source", "Select the source branch", [
                                defaultValue: "master", 
                                values: ["my", "value"], 
                                filter: {
                                    if (it.contains("my")) {
                                        // ...
                                        return it
                                    }
                                }
                            ]
                        } 
                        NOTE: Here, it would output ["value"]. 
                              This is not relevant context-wise.
                              But, it is quite powerful when values is fed from
                              an external file (or data source)
            
                    @optional
                    @type Closure
                    @default None, value required
                    @return A String representation of what to show to the end-user
    
                @option filterRegex
                    Sets the Regex filter for values.
                    The regex can have only ONE capture group.
                    
                    Per example: 
                        ask {
                            parameter "source", "Select the source branch", [
                                defaultValue: "master", 
                                command: "git ls-remote ${src}", 
                                filterRegex: /.*refs\/((?:heads|tags).*)/
                            ]
                        }
                    In this case, the regex /.*refs\/((?:heads|tags).*)/ is applied to EACH lines resulting the command 
                    NOTE: This Regex remove leading characters and capture a simplified branch name. 
            
                    @optional
                    @type String (using Regular Expression syntax /../)
                    @default None, value required

        */
        parameter "command", "description", "defaultValue", "values", "filter"
        parameter "command", "description", "defaultValue", [values], "filter"
    }

    /*
        Define a hook statement.
        This statement allows to define String commands for events during the processing of this SCM.

        @required
        @type Closure
        @default None, value required
    */
    hooks {
        
        /*
            Defines the init event commands for this SCM.
            It handles single or multiple lines of commands.

            It is raises when path (or ${path), see above) DOES NOT EXIST on the filesystem.
            Before raising this event, path is created.
            Commands are executed within that path.

            Per example:
                hooks {
                    init """
git clone ${src}
"""
                }

            IMPORTANT: If the exitValue is not 0, path folder is DELETED.

            Multiple lines are HIGHLY recommended.

            @required
            @type String
            @default None, value required
        */
        init """
"""

        /*
            Defines the update event commands for this SCM.
            It handles single or multiple lines of commands.
    
            It is raises when path (or ${path), see above) EXISTS on the filesystem.
            Commands are executed within that path.

            Multiple lines are HIGHLY recommended.

            Per example:
                hooks {
                    update """
git pull
"""
                }

            @optional
            @type String
            @default None, value required
        */
        update """
"""
    }
}
```
For more examples, check [here](https://github.com/peasoupio/inv/tree/master/src/main/example/web/scms) 