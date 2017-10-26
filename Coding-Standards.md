# Coding Standards

## Classes
* Make the interface (the public methods) as small but complete.
* Hide implementation details. (Don't show that it uses a Stack underneath, because what if you want to change it?)
* Actually, hide as much as possible. The more you expose in your class, the more you are locked into the design (or you will make other people mad, when you change the interface).
* Never expose variables directly. Use properties instead. If outsiders shouldn't be able to set a property, then don't include a setter.
* Don't make God classes that can do everything.
* A class should have a consistent and coherent purpose. If it doesn't, then split it into more classes that does.
* Make the API consistent in abstractness (A class with `AddEmployee()` and `EnqueueObject()` is not very consistent).

## Methods
* Names of methods can be long, but 20-30 characters should be max.
* A method should do ONE thing only. If it doesn't then split it up.
* Think about testing when writing your method. 
   * How are you going to test it?
   * If there are 10 inputs, then you will have to make lots of tests.

