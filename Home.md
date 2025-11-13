# Using SentinelHive Webpage

## Login Page


The login page requires the user to put in Username, Password, and IP Address. After putting in the required creditionals press the login button to sign in.

## Analytics Page
The analytics page allows the user to view all logs loaded in from the data sets page. The logs can be filtered, and shown in multiple different graphs.

### Graphs
The graphs page allows for a Geomap of ips pulled from the logs, a HTTP frequency graph, and a Relationship graph. 

The relationship graph allows the user to view connections between logs based on several criteria.

### Upload Button

The upload button allows you to click upload and find the .json file that you would want to be uploaded. The file has to in the specific format of the test file.

### Logs

When a file has been uploaded, logs will be created that will show the first 100 logs. There will be a "Load More" button that will allow you to load the next 100.

If you click on one of the logs, a popup will pop up and display information about the log.

### Load All Button & Sorting Dropdown & Filter Dropdown

The Load All button will remove all filters and load the first 100.

The Sorting Dropdown will display four different options. Clicking one of the options will resort the logs in that order.

The Filter Dropdown will display numerous filter options.

Example: Source IPs

If there are more than 20 Source IPs then a "Load More" button will appear allowing you to load the next 20.

This logic applies to all the filters.

### SQL Search Bar

The SQL Search Bar allows you to type in a sql command that allows you to search for specific logs.

Example: src_ip='192.168.1.1' AND user='admin'

### Escape Button and Click outside Log Detail Popup##

The Escape Button will close the log detail popup and clicking outside the log detail popup will close it.

---

## Admin Settings

To access the `admin settings` page, go to the top right corner of the screen and click on your username. A dropdown should then appear with a button labeled "Admin Settings".

*NOTE: If you are not a system administrator, this will not appear for you.*

Once clicking on the admin settings button, you will be routed to the page. Here you can manage both users and datasets.

### User Management
Currently, you can perform the following actions to users:
- Change Username
- Reset User Password
- Delete/Remove Users

### Dataset Management
Currently, you can perform the following actions to datasets:
- Upload Datasets (in bulk and individual)
- Rename Datasets
- Delete/Remove Datasets