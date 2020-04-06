*Composer* uses a JSON file to persist user-defined parameters value.  
Each JSON file uses the SCM filename as its name. 
It could also serve default values (with an init file).  

This file stays at the root location of your `INV_HOME/parameters`.  

Each parameter name and value are available for SCM hooks (look [here](https://github.com/peasoupio/inv/wiki/SCM-syntax))  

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