## What to read to get an overview over dc.js and crossfilter?
* [dc.js Documentation](https://dc-js.github.io/dc.js/docs/html/index.html)
* [dc.js FAQ](https://github.com/dc-js/dc.js/wiki/FAQ)
* [dc.js examples](http://dc-js.github.io/dc.js/examples/)
* [SO what are reduceAdd,reduceRemove,reduceInitial](https://stackoverflow.com/questions/16767231/what-are-the-reduceadd-reducesum-reduceremove-functions-in-crossfilter-how-s)
* [crossfilter API](https://github.com/square/crossfilter/wiki/API-Reference)

## How do I change the prefiltered countries?
Edit the last line in config.pyc
This way you can hand in the whole dataset but remove/add records by removing/adding countries

## It is slow!
Yes. This is due the nature of the data and the amount of dimensions (**32 which is the max**):

every activity from a record is listed like this
```
{
...
"main1": 20
"main2": 30
"main3": 0
"main4": 20
...
}
```
first we need to convert into a combined array
```
"main" = [20,30,0,20,..]
```
then we need to combine it with its corresponding day and track count and sum in order to calculate the average

**Solutions could be:**
* Flatten the data
* Remove unnecessary fields from the data, can be done in python when pymongo is called, this should significantly reduce the size, since about half of the csv columns aren't used for the visualization (but the data would get lost)
* Remove certain filters and/or charts in order to cut down in dimensions
* Explore webworker solutions
* Try Objects instead of arrays for the heatmap and grouped_activities charts (as mentioned here: https://groups.google.com/forum/#!topic/dc-js-user-group/uMJafemtwjg)

**For now:**
* I suggest limiting your data to a max of 200'000 records
* Disable the heatmap and groupedActivities PieChart (this wont reduce initial loadtime but will reduce the time it takes to update other charts when filtering (although it is already okayish responsive)
