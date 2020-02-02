
## Requirement
INV must be installed and ready using your preferred installation media. Check [here](https://github.com/peasoupio/inv/wiki/Installation) to proceed with a clean installation. 

### Optional considerations
* INV should be available anywhere on your filesystem using PATH environment variable.
* INV_HOME environment variable should be defined to your preferred working folder. It is highly recommended, but not required by Composer.
* Make sure Network configurations are sufficient to allow INV to fetch (or even) push resources outside of its execution media.  
  You can execute something like the following to validate your network configurations:  
```groovy
inv {
    name "network-validator"
        
    if (new URL("https://github.com/peasoupio/inv").getText()) {
        broadcast inv.InternetAccess
    }
    
    if (new URL("YOUR_INTRANET_URL").getText()) {
        broadcast inv.Intranet
    }
}
```
For more details on how to execute single INV file, check [here](https://github.com/peasoupio/inv/wiki/Installation) or here [for a quick example](https://github.com/peasoupio/inv/wiki/Quick-example).

## Start a simple instance
You can simply start a Composer instance by executing this command: `inv composer`.   
By default, it is using port `8080`.  
Composer is ready to use when `Ready!`is printed to your command prompt (or stdout).
Default URL for Composer is:  `http://localhost:8080`  

## Start with an SCM
Starting Composer with an SCM allows a cyclic evolution of your INV configurations which would follow your ecosystem evolution.  
Before using starting Composer with an SCM, you must have
* Have an SCM file. Check [here](https://github.com/peasoupio/inv/wiki/SCM-syntax) how to make one.
* The SCM file require's atleast **ONE** repository named `main`. Per example:
```groovy
scm {
    name 'main'
    ...
}
``` 
**IMPORTANT**: A defined `path`is also highly recommended.
    
Here is how to start Composer with a SCM: `inv init myScm.groovy`

Upon a successful configuration, Composer will start using the default URL `http://localhost:8080`.
Also, it will uses the path of the "main" repository described within the SCM file as its INV_HOME.  
Per example: 
```groovy
scm {
    name 'main'
    path 'my/path'
}
```
would resolve SCM path to `./my/path` without a pre-defined INV_HOME environment variable.  
This path will be given to Composer to use as its INV_HOME.  
This behaviour makes sure Composer uses configuration files within the SCM repository.


## File structure
Composer **does not** require initial files to start. You may start it where ever you want on your filesystem.  
Upon further usage, this is what you should expect to exist on your Composer folder:

`run.txt`, the latest reference which Composer uses to display available *broadcast-statement*  
  
`settings.json`, saves all your preferred settings and your current selections. See [here](https://github.com/peasoupio/inv/wiki/Choose-step) for more information.  
  
`.runs/`, lists all execution done using Composer. See [here](https://github.com/peasoupio/inv/wiki/Install-step) for more information.  
  
`scms/`, gathers SCM files Composer can work with. SCM file should be added manually.  
  
`parameters/`, gather your inputs for SCM parameters for each SCM file.  See [here](https://github.com/peasoupio/inv/wiki/Configure-step) for more information. 

  
 



