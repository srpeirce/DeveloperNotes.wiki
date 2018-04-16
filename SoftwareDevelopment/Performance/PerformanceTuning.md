# Performance Tuning

One danger us performance tuning too early. We want to write clean and maintainable code and tune later when we understand the bottlenecks.

## Make sure we understand the bottlenecks

If we understand where the bottlenecks are we can look at from fixing each one in turn.

e.g. is the problem with the download/upload speed, have we hit the maximun number of collections, is there a peice of code that is inefficient, etc. etc.

We may record stats, which makes us realise we need to record stats elsewhere to identify the true bottlenecks. This might be an iterative process.

Once we understand the problem we can try and improve it, comparing stats after the change to see if there is the expected improvement.

![Performance Tuning Cycle](PerformanceTuning.png)

## Dotnet performance tuning

- Use async and await so server not blocked
- Can run calls concurrently?
- Anywhere we are looping when would be better to yield return?
- Are we doing any unnecessary reflection?
- String builder to concatenate strings
- Don't use Exceptions for application flow control - they are slow
  - Try/catch doesn't cause any perf issues
  - Use finally blocks to close connections to things like dbs
- Initialise code where it's used 
  - Save unnecessary initialisations
- Multiple return statements to save unnecessary
- For loops are very slightly faster than for each in most cases
  - Parallel for each make any difference?
- Avoid unnecessary roundtrips to the server
- Avoid unnecessary boxing and unboxing
- Use the right collection tye for the job
  - Overheads of list compared to an array?
  - Would an ArrayList be better than an array?
  - Using things like List.Count and Array.Length generally shaves off some ms compared to using the LINQ counterpart
- Unnecessary casting

## 3rd party

Bottlenecks often come from not using tools properly. Sometimes looking up the recommendations will help.

E.g. with Cosmos dB we were using it but not following best practice. We weren't using a singleton client, we were searching collections when we knew the ID so should of been constructing the Uri.

## Database

- Make sure appropriate indexes
- Look at queries can make more efficient?
- Things like CQRS means we could have a seperate dB responsible for querying...the query database responsible for super fast queries.
- Previous company we had scenario where we would have to calculate cost for an order...this was inefficient as every time we needed value would call, there would be 1000s of products and multiple joins to get the cost. Instead rearchitected so we tracked the total seperately..adding or subtracting each time order was amended.
- Dotnet using entity Framework? Are the queries any good?
  - Make sure we aren't making more queries than we need...be careful in loops
  - What tech to query database...ado.net or dapper are quicker than entity Framework?

## Caches

We can make use of caches where appropriate, e.g. http cache. There are things like redis cache that I haven't experience.
Other caches maybe available...we used to use some caches in asp.net web forms etc, but  that doesn't really work in the scaling out world?

## CDNs

Use of Content distribution Networks (CDN) for static content so it is closer to where user is and take load off our servers.

## References

 - Brain dump