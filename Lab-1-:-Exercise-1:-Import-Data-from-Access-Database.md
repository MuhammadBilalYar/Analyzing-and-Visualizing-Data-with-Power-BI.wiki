# Exercise 1: Import Data from Access Database

VanArsdel's US office stores the sales data on an Access database. You will need to perform analysis on that data, but before you can do so, you need to import the data to Power BI Desktop and perform some transformations.

**IMPORTANT!** Before you start, if your locale settings are not English (United States), you might want to change this, since the data you will import is based on this locale.

1. Download the VanArsdel's Access database. Extract the file to "C:\DAT207x". You can use other folders, but if you are going to use the starter file provided at each lab instead of your own file, then it is recommended to use the absolute path given above in order to successfully perform the schedule refresh in Lab 4.

1. **NOTE**: If you are having issues with the direct link, head over to the github repository and download from there. https://github.com/MicrosoftLearning/Analyzing-Visualizing-Data-PowerBI
1. Start with a blank Power BI Desktop file.
1. Connect to the Access database by using **Get Data** and select the Access database file.
1. Select the following tables to be imported: **bi_date, bi_geo, bi_manufacturer, bi_product,** and **bi_salesFact**.
1. Edit the query before loading to the data model.
1. Filter the rows on the **bi_salesFact **query to include dates from January 1st, 2000. (Hint: Apply a **Date filter** in the **Date **column to import dates after December 31st, 1999. Before you can apply a date filter, you need to change the **Date **column's **Data Type** to **Date**).
1. Filter the rows on the **bi_date **query to include dates from January 1st, 2000. (Hint: Apply a **Date filter** in the **Date **column to import dates after December 31st, 1999. Before you can apply a date filter, you need to change the **Date **column's **Data Type** to **Date**).
1. Rename the queries as follows:
1.  * bi_date: **Date**
1.  * bi_geo: **Locations**
1.  * bi_manufacturer: **Manufacturers**
1.  * bi_product: **Products**
1.  * bi_salesFact: **Sales**
1. Load the data into Power BI Desktop. This might take a few minutes.
1. Explore the imported data in the **Data **View. 