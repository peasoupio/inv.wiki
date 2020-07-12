*INV*'s has its own DSL using the *YAML* format.  
For more information on the YAML format, check on this [tutorial](https://www.tutorialspoint.com/yaml/index.htm)

YAML syntax does not cover all features like Groovy does.  
Here's a list of the missing features: 
* `parameter.filter`statements.

This is the syntax for implementing an *SCM*:
```yaml
scm:
    # Equivalent to the Groovy DSL 'scm.name()'
  - name: my-scm

    # Equivalent to the Groovy DSL 'scm.path()'
    path: test-resources/${name}

    # Equivalent to the Groovy DSL 'scm.src()'
    src: https://github.com/spring-guides/gs-spring-boot.git

    # Equivalent to the Groovy DSL 'scm.entry()'
    entry: myEntry

    # Equivalent to the Groovy DSL 'scm.timeout()'
    timeout: 30000

    # Equivalent to the Groovy DSL 'scm.ask()'
    ask:

        # Equivalent to the Groovy DSL 'scm.ask().parameter()'
      - parameter:
          name: remoteBranch
          description: Select which branch to use
          defaultValue: master
          command: git ls-remote ${src}
          filterRegex: /.*refs\/((?:heads|tags).*)/

      - parameter:
          name: localBranch
          description: Select which branch to use
          defaultValue: master
          values: ["feature", "master", "${name}"]
  
    # Equivalent to the Groovy DSL 'scm.hooks()'
    hooks:

      # Equivalent to the Groovy DSL 'scm.hooks().init()'
      init: |
        echo 'init'
        pwd
        mkdir ${name}

      # Equivalent to the Groovy DSL 'scm.hooks().pull()'
      pull: |
        echo 'pulled'

      # Equivalent to the Groovy DSL 'scm.hooks().push()'
      push: |
        echo 'pushed'

      # Equivalent to the Groovy DSL 'scm.hooks().version()'
      version: |
        echo "my-version"

```
For more examples, check [here](https://github.com/peasoupio/inv/tree/master/examples/composer/scms) 