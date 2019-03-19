## Structure of the application
![](https://anoxus.com/bow/project_aufbau.png)

The Data is first imported to mongodb via import command.

The Flask server processes the data and serves the matching data via API on /timeuse/data.

The main JS file Charts.js accesses the data, creates the charts and sends them to the browser.