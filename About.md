# Welcome to the Jetedge
## What is Jetedge?
Jetedge is a simple library aimed at making a shit-ton of random data for unit, integration, and load testing purposes.  
## How does Jetedge work?
You give the library your standard POJO objects (classes with getters and setters intended for ONLY holding state data) and some basic limitation on what kind of data you want generated and it does the rest.  Jetedge will recursively scan your class structure and create an infinite stream of randomized POJOs.
## Why would I want to use Jetedge?
Because you have a class called `Business` with an attribute `Store` with an attribute called `Employee` with an attribute called `shirtSize`, and now you have a service that takes in your `Business` and tries to aggregate all the shirt sizes for all of your employees.  To properly test this, you'd have to make a new `Business` object, and populate it with a list of `Store` objects that first had to be populated by a list of `Employees` that all needed to have `shirtSizes` assigned to them, and OMG my unit test has 8 methods and 100 lines of code just to generate 1 `Business` object. 
That's why you want to use Jetedge