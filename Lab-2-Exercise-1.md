##  Exercise 1: Manage Table Relationships
Power BI Desktop has automatically detected and created table relationships. So the first step is to ensure all the relationships are properly created, and if not, create them yourselves.

1. Start with the "Lab 2 - Starting.pbix" file.
1. Open the Relationship view.
1. Ensure that there is a many to one relationship with both cross directional filtering from the ProductID column on the Sales table to the ProductID column on the Products table. If not, create the relationship by dragging the ProductID column on the Sales table to the ProductID column on the Products table.
1. Ensure that there is a many to one relationship with both cross directional filtering from the ManufacturerID column on the Products table to the ManufacturerID column on the Manufacturers table. If not, create the relationship.
1. Ensure that there is a many to one relationship with both cross directional filtering from the Date column on the Sales table to the Date column on the Date table. If not, create the relationship.

Now you want to create a relationship between the Sales table and the Locations table. First, you merge the Country and Zip columns in both Sales and Locations table as a new column, CountryZip. Then, you create a relationship on the CountryZip column for both tables.

1. Edit the Locations table in the Data view.
1. Add a new column named  CountryZip by concatenating the value from the Country column, a comma and a space character, and the value from the Zip column. (Hint: the calculated column formula look as follows: CountryZip = Locations[Country] & ", " & Locations[Zip])
1. Edit the Sales table in the Data view.
1. Add a new column named  CountryZip by concatenating the value from the Country Name column, a comma and a space character, and the value from the Zip column. (Hint: the calculated column formula look as follows: CountryZip = Sales[Country Name] & ", " & Sales[Zip])
1. Open the Relationship view.
1. Link the newly created CountryZip column on the Sales table to the newly created CountryZip column on the Locations table. 