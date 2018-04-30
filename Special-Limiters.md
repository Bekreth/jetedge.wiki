# Special Limiters
These limiters provide some more advanced features for getting highly specific types of data.

## MorphLimiter
The main purpose of the `MorphLimiter` is for type casting or simple transformations. 

## MultiplexLimiter
The `MultiplexLimiter` provides the ability to create holey data: i.e. an integer that is either between 10 and 20 or 50 and 60.  It takes in a collection of Limiters and, every time it is hit, will randomly pick one the limiters to use for data creation.  If you want fine grain control on the probability of getting a specific weight on your output, the constructor takes a `Collection<LimiterDistribution>` where you can specify the percentage chance of a given limiter being selected.

## SequentialLimiter
The `SequentialLimiter` allows you to create POJOs with some value that it set to increment regularly.  It takes it a collection of objects that you with to cycle through as well as a flag for whether it should finitely or infinitely loop.

## CorrelationLimiter
The `CorrelationLimiter` is the limiter that works magic. When creating this limiter, you specify (using dot delimited paths) what other fields this field is listening to.  The limiter will wait for these fields to be constructed, import their values, and use them to make your final output.  A simple example is a `expirationDate` field that is expected to be be 24-48 hours _after_ a `startingDate` field.