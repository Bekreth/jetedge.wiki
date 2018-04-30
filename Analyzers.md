# Analyzers
In order for Jetedge to populate your POJO, it first has to know how its made.  The `PojoAnalyzer` interface provides the framework for how to do this.  

The `Analyzers` class currently provides 2 static implementations for this: `Analyzers.DEFAULT` and `Analyzers.ALL_FIELDS`.  ## Default Analyzer
This `PojoAnalyzer` looks for all the methods in your class with a parameter count of 1 and a name that starts with set (i.g. `setAge(int age)`) and collects these as the inputs that Jetedge should populate.

## All Fields Analyzer
This `PojoAnalyzer` grabs every instance field defined in your class as the inputs to Jetedge. 