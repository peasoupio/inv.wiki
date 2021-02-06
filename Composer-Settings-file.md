*Composer* uses a settings file to persist user-defined choices.  
It could also serve default values (with an init file).  

This file stays at the root location of your `INV_HOME`.      

This is the syntax for the `settings.yml` file:    
```yaml
filters:
  defaultStep:
    @type Integer. 
    @default 20.
    @desc Defines the default number of element shown for steps on views using pagination.
  
staged:
  ids:
    @type ArrayString.
    @default None.
    @desc List all staged broadcast ids.
  
  repos:
    @type ArrayString.
    @default None.
    @desc List all staged REPO name.  

security:
  enabled: 
    @type Boolean.
    @default false.
    @desc Indicate if APIs and features requires administration privileges.
```