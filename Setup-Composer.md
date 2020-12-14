## Requirement
INV must be installed and ready using your preferred installation media. Check [here](https://github.com/peasoupio/inv/wiki/Installation) to proceed with a clean installation. 

## Start a simple instance
You can simply start a Composer instance by executing this command: `inv composer`.   
By default, it is using port `8080`.  
Composer is ready to use when `Ready!` is printed to your command prompt (or stdout).
Default URL for Composer is:  `http://localhost:8080`  

### How to use SSL with Composer ?
Before executing with the commands `inv composer` or `inv init run ...`, you must define the following environment variables:
* `INV_SSL_KEYSTORE`: SSL keystore location.
* `INV_SSL_PASSWORD`: SSL keystore password.

Here's how to create a SelfSigned keystore using Keytool: `keytool -genkey -alias composer -keyalg RSA -sigalg SHA256withRSA -keystore keystore.jks`

### How to start Composer with actual REPO files?
At the current location where you execute Composer OR at the root of your init REPO, you must include a `hrefs` folder.
Inside this folder, you will include a file ending with ".href" for each of your REPO you want to include.
Inside each file, you will put the URL of your REPO file.
>**IMPORTANT**: Only the first line of the file is checked

An example:
 ```
./
    hrefs/
        net.repo.href // content: https://raw.githubusercontent.com/peasoupio/inv-repo/feature/0.1-beta/net/http/repo.yml 
```

When Composer boots and sees an HREF file inside the `hrefs` folder, it will download the actual file and place it inside the `.repos` folder at the current location.
> The `.repos` folder will include the REPO file definition, the REPO parameters file and the REPO actual source files

### Init REPO file structure
An init REPO file structure could look like this:
```
http://my.git/repo.git/
    run.txt                  // Latest valid run log file
    settings.json            // Composer settings file
    .gitignore               // Gitignore file to exclude all but *-values.json files from the .repos folder
    hrefs/
        my-repo.href         // HREF to include by default a REPO
    .repos
        my-repo-values.json  // Parameter file for the actual REPO file
```
>You could use the `inv init create` command to create this file structure

### Optional considerations
* INV should be available anywhere on your filesystem using PATH environment variable.
* INV_HOME environment variable should be defined to your preferred working folder. It is highly recommended, but not required by Composer.
* Make sure Network configurations are sufficient to allow INV to fetch (or even) push resources outside of its execution media.  
  You can execute something like the following to validate your network configurations:
```groovy
inv {
    name "network-validator"
        
    if (new URL("https://github.com/peasoupio/inv").getText()) {
        broadcast { InternetAccess }
    }
    
    if (new URL("YOUR_INTRANET_URL").getText()) {
        broadcast { Intranet }
    }
}
```
For more details on how to execute single INV file, check [here](https://github.com/peasoupio/inv/wiki/Installation) or here [for a quick example](https://github.com/peasoupio/inv/wiki/Quick-example).
