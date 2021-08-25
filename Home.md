Set up the date range of the data files from this page:

![](https://i.ibb.co/51WJmqs/XLS-Merger-Date-Range.png)

The app pulls the data from a Java REST API 
_(Java was chosen since this is a heavy file I/O operation and Node is too slow for that)_

By default, the Dashboard page looks like this:

![Dashboard Page, default](https://i.ibb.co/420ZsF8/default.png)

After pulling data, the correct percentages are shown and the displayed graphs, tables and info can be filtered using the "Filter By" section by checking and unchecking the corresponding data label:

![Dashboard, filtered](https://i.ibb.co/9TYYBgP/filtered-dashboard.png)