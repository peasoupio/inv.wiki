*Composer* uses a JSON file to persist user-defined parameters value.  

## Synthax
This is the syntax for a JSON file:    
```json
{
  "scmName": {
    "parameterName": "@type String, @desc Defines the value for this specific parameter."
  }  
}
```
An example:  
```JSON
{
    "scm1": {
        "branch": "96a2e5889b9baef42163eb950f3d87032bf62891 refs/pull/4/head",
        "simpleParamWithDefault": "myDefault"
    }
}
```

## Functioning
Parameter's name and value are available for SCM hooks (look [here](https://github.com/peasoupio/inv/wiki/SCM-syntax)).
It allows a user to influence the core behaviour of an SCM.
Hence, an INV Groovy file.  
In fact, you could pass a parameter's value through *Composer*, to the SCM Hook (let's say `init`), write a temporary file, then read it from your INV Groovy script file.
A more complete example:
myScm.json:
```json
{
  "my-scm": {
    "myParameters": "value"  
  }
}
```
myScm.groovy
```groovy
scm {
    name "my-scm"
    ...
    hooks {
        init """
# Do the actual init (git clone, etc)
echo ${myParameters} > temp
"""
    } 
}
```
myINV.groovy
```groovy
inv {
    name "my-inv"
    ...
    broadcast $inv.Something using {
        ready {
            // $pwd indicates the INV Groovy script location
            // It should correspond to the SCM "path" computed or user-defined value. 
            return new File($pwd, "temo").text
        }   
    }
}
```

## Location
Each JSON files are expected to be located at: `${ScmFileParent}/${ScmFileName}.json`.  
Per example:  
For the Scm Groovy script located at `/usr/local/etc/inv/scms/MyScmFile.groovy`, the JSON parameters file is expected to be located at `/usr/local/etc/inv/scms/MyScmFile.json`    
>Extension ".groovy" is not required for the Groovy script file, but ".json" does for the parameters file.