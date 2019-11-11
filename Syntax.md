Here you can see how you can write Groovy script using Inv commands
```groovy

// Creates a new Inv object into the pool
inv { 

   // Define the name of our new Inv object. Defaults to Script name
   // Per example "MyInv.groovy" -> MyInv OR "MyInv/inv.groovy" -> "MyInv"
   name "String"

   // Define the path for this Inv. The parent folder of the physical file is the default value.
   path "String"

   // Define a requirement statement. Each requirement allows to specify a Network Valuable (here it is "MyInvNetworkValuable"). Also, it allows to attach a unique ID. It supports objects (as int, String, ...) and also Map object. By default, identifier "undefined" is set.
   require inv.MyInvNetworkValuable // Identifier is "undefined" (String)
   require inv.MyInvNetworkValuable(myObject) // Identifier is a reference to an object
   require inv.MyInvNetworkValuable(myMap) // Identifier is a reference to a Map

   // Define a requirement statement using specific options and events
   require inv.MyInvNetworkValuable using {

      id "String" // Sets identifier with a String reference
      id myObject // Sets identifier with an object reference
      id myMap // Sets identifier with a Map object reference

      unbloatable Boolean // Indicates if this requirement is allow to unbloat if nothing else is resolvable

      defaults Boolean // Indicates if this requirement uses the default call of the matching broadcast. Is "true" by default
  
      // Define a Closure when requirement statement is fulfill
      resolved { 
          response // An object reference from the Network Valuable who resolved the requirement. This reference contains data and/or methods passed from the Network Valuable. There is no data type - it is completely generic.
          resolvedBy  // A String reference from the Network Valuable who resolved the requirement. This reference contains the name of the Network Valuable.  
          
          /* NOTE: Closures and properties inside "response" are available at the top-level here. Which means those call the same thing:
                   response.myClosure()
                   myClosure()

                   The top-level call (here myClosure()) already resolves inner broadcasts and requirements.
          */
                   
      } 

      // Define a Closure when requirement statement is not fulfill
      unresolved {
      }
   }

   // Define a requirement statement which the "response" is automatically referenced by a variable (here it is "$variable"). A good practice is to add "$" before the name. The variable is available in the current scope (and child scopes) ONLY when requirement statement is fulfill. 
   require inv.MyInvNetworkValuable into "$variable"

   // Define a broadcast statement. Each broadcast allows to specify a Network Valuable (here it is "MyInvNetworkValuable2"). Also, it allows to attach a unique ID. It supports objects (as int, String, ...) and also Map object. By default, identifier "undefined" is set.
   broadcast inv.MyInvNetworkValuable2 // Identifier is "undefined" (String)
   broadcast inv.MyInvNetworkValuable2(myObject) // Identifier is a reference to an object
   broadcast inv.MyInvNetworkValuable2(myMap) // Identifier is a reference to a Map

   // Define a broadcast statement using specific options and events
   broadcast inv.MyInvNetworkValuable using {

      id "String" // Sets identifier with a String reference
      id myObject // Sets identifier with an object reference
      id myMap // Sets identifier with a Map object reference

      // Define a Closure when broadcast statement can process.
      ready { 
          // It allows to return responses to any requirement statement (see above).
          // Here, our response is "my-response", but it could be anything from an Object inside or outside your project.          
          return "my-response"
          return new MyObject()
          return [:]
          
          // NOTE: A "$" named closure inside the returned object is considered the default call. The default call is raised each time a requirement is matched with this broadcast

      }
   }

   // Define a Closure when Inv object has been processed completely - to the pool's knowledge.
   ready {
   }

   // Define a new step which block until previous requires and broadcasts are met. See this as a 'wait'
   step {
   }
}
```

For more examples, check https://github.com/peasoupio/inv/tree/master/src/main/example.
