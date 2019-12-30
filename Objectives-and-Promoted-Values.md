## Strategy
We apply the "divide and conquer" strategy, splitting a bigger problem into a set of smaller ones.
Our goal is to create self contained and autonomous chunks of code, easily movable, and locatable.

We also want it to be simple, yet dynamic and scalable to ensure we have a total control of the level of details and complexity of each chunk according to the project's needs at any time in it's progress. 

## Key Concepts
* Visibility and Readability
  * Code is read more then written
  * Birds eye view at any level
  * Fast drill down to details
* Predictable and Consistent
  * Easy to follow and locate
  * Easy to create and edit
  * Natural to human perceptibility- why before what, what before how
  * Learn in one place, know the others
  * Know what to put where (files, folders, levels)
* Gradual Complexity
  * Keep simple things simple
  * Simple but not simplistic
  * Make complex things possible by being composed of simple things
  * Extensibility and Scalability (grow and shrink)
* Flexible
  * Allow adaptation of multiple approaches 
  * Changing requirements between and in the same project
* Maintainable and Enforceable
  * Decoupling and Encapsulation
  * Clear boundaries, Entry points, and Interfaces
  * Code refactoring- moving around, extracting outside
  * Easy to review
  * Easy for integrations of tools- eslint (we have our rules enforcing it), IDE.