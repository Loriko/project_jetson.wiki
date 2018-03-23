## Purpose of Page
This page's purpose is to keep track of informal ideas we could implement to ensure the system's quality

## Ideas

General idea for generating ideas: Ideas should be linked to non functional requirements...

* Control of the number of dependencies: We will control how many dependencies exist in the software to reduce the amount of components affected at a time by some change in another component (reduce coupling).
* Perform continuous tests for scalability non functional requirements to ensure each commit doesn't endanger this characteristic of the system. What we want to evade by implementing this is a situation where we can't tell anymore what change we made that didn't scale well, and now would need to inspect each commit in order to tell where it went wrong.
* No repetition: Whether it comes to views or application logic, don't introduce repetition in the code without very good reasons. Instead, encapsulate the repeated piece of code somewhere and call upon it when necessary.
* Don't rush in order to meet deadlines: Prefer delaying a Sprint's deadline rather than cutting corners
* Acceptance testing: To test the interface, we could use our customer to run some acceptance tests