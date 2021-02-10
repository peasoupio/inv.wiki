*INV*'s has its own DSL using the *YAML* format.  
For more information on the YAML format, check on this [tutorial](https://www.tutorialspoint.com/yaml/index.htm)

YAML syntax does not cover all features like Groovy does.  
Here's a list of the missing features: 
* `where`statements;
* `step`statements.

This is the syntax for implementing an *INV*:  
```yaml
load:
  # Equivalent to the Groovy DSL 'load()'
  - my url...
inv:
    # Equivalent to the Groovy DSL 'inv.name()'
  - name: my-inv

    # Equivalent to the Groovy DSL 'inv.path()'
    path: myPath

    # Equivalent to the Groovy DSL 'inv.markdown()'
    mardown: My **markdown** description

    # Equivalent to the Groovy DSL 'inv.tags()'
    tags:
      my: ${name}
      andPath: ${$0}

    # Specific to YAML synthax. It is required.
    workflow:

        # Equivalent to the Groovy DSL 'inv.broadcast()'
      - broadcast:
          
          # Equivalent to the Groovy DSL '{ [name]() }'
          name: Server
          
          # Equivalent to the Groovy DSL 'inv.broadcast().using().id()'
          id: myId

          # Equivalent to the Groovy DSL 'inv.require().using().markdown()'
          mardown: My **markdown** description

          # Equivalent to the Groovy DSL 'inv.broadcast().using().ready()'
          ready: |
            return [
              my: "${name}",
              andPath: tags.andPath
            ]

        # Equivalent to the Groovy DSL 'inv.require()'
      - require:

          # Equivalent to the Groovy DSL '{ [name] }'
          name: Server
          
          # Equivalent to the Groovy DSL 'inv.require().using().id()'
          id: myId

          # Equivalent to the Groovy DSL 'inv.require().using().markdown()'
          mardown: My **markdown** description

          # Equivalent to the Groovy DSL 'inv.require().using().defaults()'
          defaults: true

          # Equivalent to the Groovy DSL 'inv.require().using().unbloatable()'
          unbloatable: false

          # Equivalent to the Groovy DSL 'inv.require().using().resolved()'
          resolved: |
            println response

            assert response.my == name
            assert response.andPath == $0

          # Equivalent to the Groovy DSL 'inv.require().using().unresolved()'
          unresolved: |
            println "Uh oh..."
```
For more examples, check [here](https://github.com/peasoupio/inv/tree/master/examples)