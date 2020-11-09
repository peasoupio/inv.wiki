#### 0. Wait,... wait, why would I use Composer in the first place?
Composer allow you to interactively work with your ecosystem.  
Mostly, you will be able to work on either a full OR a **subset** of your ecosystem.  
It is up to you.  
Also, Composer is somewhat of a lighter abstraction of your ecosystem.  
You must not need technical expertise on a particular piece of the ecosystem (INV) to use it.
So basically:
* Manage a subset of your ecosystem instead of the whole thing;
* Easy to use for technical newbies;
* Follow your ecosystem with a cyclic promoting mechanism.

#### 1. Booting the default Composer environment
To follow the explanation, you can use this `init.groovy` along the command `inv init [location of init.groovy]`:
```groovy
repo {
    name "main"

    src "https://github.com/peasoupio/inv.git"

    hooks {
        init """
git clone -b release/0.6-beta ${src} ./gitExtract

mkdir ./repos
mv ./gitExtract/src/main/example/composer/repos/* ./repos

rm -rf ./gitExtract
"""
    }
}
```
Upon executing the command, you should see this output on your terminal:
```
Checking for 'run.txt'...
Not present right now.
Ready and listening on http://localhost:8080
```
#### 2. Go to http://localhost:8080 (default address)
By default, you should see this view: 
![Composer default view](images/composer/defaultView.png "Composer default view")  
NOTE: This popup will show when no 'run'txt is present on your current INV_HOME (where Composer booted)  
  
and then  
![Composer default view #2](images/composer/defaultView2.png "Composer default view #2")

Composer uses **steps** to mark progression from choosing to promoting.  
* [Choose step](https://github.com/peasoupio/inv/wiki/Choose-step): Choose your INVs
* [Configure step](https://github.com/peasoupio/inv/wiki/Configure-step): Configure your parameters and repos
* [Install step](https://github.com/peasoupio/inv/wiki/Install-step): Generate and install your freshly new INV ecosystem
* [Review step](https://github.com/peasoupio/inv/wiki/Review-step): Review added or missing broadcasts
* [Promote step](https://github.com/peasoupio/inv/wiki/Promote-step): Promote latest run

 #### 3. The step-selector
 ![Composer step selector](images/composer/stepSelector.png "Composer step selector")
 The step selector does not block upon validations.  
 You can go from the first to the last step in one go without doing anything.  
 **Make sure** you use it properly.
 
 ### How to use SSL with Composer ?
 Before executing with the commands `inv composer` or `inv init run ...`, you must define the following environment variables:
 * `INV_SSL_KEYSTORE`: SSL keystore location.
 * `INV_SSL_PASSWORD`: SSL keystore password.
 
 ### How to start Composer with actual REPO files ?
 At the current location where you execute Composer OR at the root of your init REPO, you must include a `hrefs` folder.
 Inside this folder, you will include a file ending with ".href" for each of your REPO you want to include.
 Inside each file, you will put the URL of your REPO file. 
 >Only the first line of hte file is checked
 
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