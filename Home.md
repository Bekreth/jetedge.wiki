# Welcome to the Jetedge
## What is Jetedge?
Jetedge is a simple library aimed at making a crap-load of random data for unit, integration, and load testing purposes. 
 
## How does Jetedge work?
You give the library your standard POJO objects (classes with getters and setters intended for ONLY holding state data) and some basic limitation on what kind of data you want generated and Jetedge does the rest.  Jetedge will recursively scan your class structure and create an infinite stream of randomized POJOs.

## Why would I want to use Jetedge?
Because you have a class called `Business` with a list of `Store` with a list of `Employee` with an attribute called `shirtSize`, and now you have a service that takes in your `Business` and tries to aggregate all the shirt sizes for all of your employees.  To properly test this, you'd have to make a new `Business` object, and populate it with a list of `Store` objects that first had to be populated by a list of `Employees` that all needed to have `shirtSizes` assigned to them, and OMG my unit test has 8 methods and 100 lines of code just to generate 1 `Business` object. 
That's why you want to use Jetedge

## Alright, that does sound like a lot of boiler plate, how do I use Jetedge?
The simplest way to make your objects is like so
```
PojoGenerator businessGenerator = new PojoGeneratorBuilder<>(Business.class).build();
Business business = businessGenerator.generatePojo();
```
Here, we create a `PojoGenerator` for creating `Business` objects.  When you run the method `.build()` Jetedge looks through all of the setter methods that exist in your POJO (including private setters) and creates a random data generator that it hooks up to each of them.  Once your `PojoGenerator` object is made, you can create new POJOs with one of the following calls
```
.generatePojo()
.generatePojoStream()
.generatePojoList(int length)
```
Surprisingly, these all do exactly as you'd expect them to do.

## I tried your simple example and it worked, but all the data it generated was garbage, this is worse than the boiler plate!
Well of course its garbage. That was the _simplest_ form of data generation.  When you're making your POJOs, you'll want to limit what are acceptable ranges of values.  Any field that you haven't explicitly specified the limitations on will be automatically populated with default limitation which aren't terribly helpful in most cases.
With our business, lets say we want to specify that the `Stores` generated should only have `storeId` between 100 and 120.
```
PojoGenerator businessGenerator = new PojoGeneratorBuilder<>(Business.class)
  .andLimitField("stores.storeId", new IntegerLimiter(20, 100))
  .build();
```
Now when our POJO generator builds, it will create a data generator that specifically creates data in the range we want and populates it into the field we desire.  The `.andLimitField(String fieldName, Limiter limiter)` method will handle all of your data customization.  The rest of this wiki will focus on the myriad of different limiters that exist and some other nice features.

## Hold up, your thing didn't work!
**_sigh..._**

I am sad to say that this does breakdown occasionally. Because of the recursive nature of analysis that Jetedge uses, it is possible for it to fall into confused and infinite cycling.  This tends to happen on classes in the base `java` package (as many of these are highly interconnected and dependent) but it can happen whenever your POJO starts to due more than JUST contain state information.  The easiest way to alleviate these types of failures is to ignore or prepopulate a field with your own limiter rule in order to short-circuit Jetedge's attempts to discover the tree of class dependencies.
```
PojoGenerator businessGenerator = new PojoGeneratorBuilder<>(Business.class)
  .andIgnore("stupidFieldThatDoesn'tLikeToBehave")
  .build;
```
```
PojoGenerator businessGenerator = new PojoGeneratorBuilder<>(Business.class)
  .andLimitField("stupidFieldThatDoesn'tLikeToBehave", new LimiterThatHandlesStupidFields())
  .build;
```
## How do I go about reading this amazing Wiki you've made?
That's kind'a up to you.  I've been as thorough as I deemed necessary here to make this comprehensive and easy to understand.  This page contains the basics, and most of the other pages are just going to rephrase what is already in the Javadocs.  This wiki mostly functions as a condensed checklist of features; it generally won't have coding examples as they are covered quite well in unit tests and Javadocs throughout the project.