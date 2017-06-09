## SCENARIO 

VanArsdel is a company that manufactures and sells sporting goods. The company has offices in the United States (US) and several other countries. Its sales comprise of US sales and International sales. VanArsdel’s sales come from its owned manufactured products, as well as other manufacturers’ products.

You have successfully brought the US sales data from the Access database and the International sales data from a collection of CSV files to Power BI Desktop. Before you can start analyzing your data, you need to manage the table relationships within your data model and create new ones if necessary. To do so, you might need to create calculated columns or calculated tables for the relationships to be based on.

Once you have all the relationships created, you can create visualizations and start to analyze the data. However, you need to create additional measures to perform more advanced analysis with your data, which includes:

* Comparing last year sales and last year YTD sales.
* Comparing sales of VanArsdel's manufactured goods to other manufacturers.
## LAB OVERVIEW

In this lab, you will create calculated columns, calculated tables, and create table relationships in your data model based on the calculated columns and tables you created. In addition, you will write several DAX expressions to create measures to be used to analyze VanArsdel’s sales data. Specifically, you will create the following measures:

* **Total Sales**: calculates the total sales.
* **LY Sales**: calculates last year sales.
* **Sales Var**: calculates sales variance between this year and last year sales.
* **Sales Var %**: calculates sales variance between this year and last year sales in percentage.
* **YTD Sales**: calculates YTD sales.
* **LY YTD Sales**: calculates last year YTD sales.
* **YTD Sales Var**: calculates sales variance between this year and last year YTD sales.
* **YTD Sales Var %**: calculates sales variance between this year and last year YTD sales in percentage.
* **Total VanArsdel Sales**: calculates sales for VanArsdel manufactured goods.
* **% Sales Market Share**: calculates the percentage of VanArsdel manufactured goods from the total sales.
Before starting this lab, you should review the Power BI Desktop Modelling module in this course. Then, if you have not already done so, follow the instructions in the Set up the Lab Environment section of this course to set up the lab environment.