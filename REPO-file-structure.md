To fully grasp the potential of a REPO, you should follow this file structure:
```
./
    .inv/
        repo.yml (or groovy variant)
        vars/
            // Your own inv.groovy (or yml variant) files
        src/
            // Your own Groovy class files
        test/
            // Your own INV groovy test files    
```

You can see an example right here: https://github.com/peasoupio/inv-public-repo/tree/master/net/http
> In the following example, inside repo.yml, the option `path` is defined to `net/http` since the file structure is located in the net/http folder from the root of, in this case, git repository.
> `.inv` is only a default value.

### Commands
To work with your own REPO or the REPO of someone else, you should understand firstly the following commands:
* `inv repo-get [URL]`: Get a REPO file at the specified URL
>This command will download the REPO file and then execute it to extract the actual sources
>This command **will NOT** do the INV execution.
* `inv repo-get -r [URL]`: Get a REPO file at the specified URL and do the actual INV run
>The major difference with the previous command is that it does the actual INV run

For other commands, take a look at the [installation page](https://github.com/peasoupio/inv/wiki/Installation)

