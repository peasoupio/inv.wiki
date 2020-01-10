## What about using an SCM with *INV*?

Yep, we thought about it.  
*INV* is supporting **every** SCM which is accessible programmatically. This includes: ```cvs, svn, tfs, git, Mercurial, ...```  
  
Here is an example using ```git``` to fetch our default implementation ```files```:  
##### mySCMFile.groovy
```groovy
scm {
    name "default-files"
    path "choose your path..."
    scm  "https://github.com/peasoupio/inv.git"
    entry "defaults/files/inv.groovy"
    hooks {
        init {
            "git clone ${scm}" .
        }
        update {
            "git pull"
        }
    }
}
```
NOTE: *INV* toggle automatically from **init** to **update** upon ```path``` existence.