Organize your features to reflect your application's organization. 

* Use submodules.
* Use dedicated support directories.
  * Factories
  * Models 
  * Widgets
* Put shared code one directory level above the modules that use it.

Say you have the following organization:

    app/
      authentication/
        .../
      checkout/
      reporting/
      
then consider the following feature organization:

    features/
      authentication/
        step_definitions/
        support/
          factories/
          models/
          widgets/
      checkout/
      reporting/
      step_definitions/
      support/
        factories/
        models/
        widgets/