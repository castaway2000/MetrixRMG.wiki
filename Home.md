Welcome to the MetrixRMGv1 wiki!

MetrixRMG: 
Design documentation 
and 
project overview

















# Written and Coded by
# Adam Szablya


**About the Author:**

Over the last few years Adam has attended College as a full time student and has been working full time. He started his career working as a Mechanic at Honda, then Audi. After realizing he wanted more from life Adam went back to college and later landed an Internship at F5 Networks scripting and providing support to the product development lab. As the Internship came to a close, he landed a long term contract at Google where he provides internal tools development and linux systems administration.  Recently Adam implemented a resource tracking software that is heavily reliant on SQL. The tool described below is intended to add to the resource tracking system allowing for specific queried data to be pulled and viewed graphically however it can be used with any SQL database.


**Licensing Information:**

Metrix RMG: (R)apid (M)etrics (G)enerator Version 1.0
Written and Coded by Adam Szablya
Project Started on:1/2/2015
Project Completed on: 3/16/2015
Metrix RMG Version 1.0 is freely usable and re-distributable
under the GNU General Public Licence version 3.
http://www.gnu.org/licenses/quick-guide-gplv3.html



**What is Metrix RMG:**

Metrix RMG is a (R)apid (M)etrics (G)enerator. It is designed to quickly create graphical representations from data supplied to the tool. The end goal is to make data visually appealing and presentable to people. It can be used for generating various types of graphics for meetings and presentations. Its current design is intended to be used with businesses and currently requires a hard coded database. 


**Use:**

MetrixRMG is intended to be used by Administration who already have access to a SQL database. It is also intended to be attached to existing internal web tools with controlled access permissions. The intended use for this tool in my work with Google is to attach it to an existing internal permission controlled webtool. It is not designed to be a public or general user facing tool. 


**Intended user base:**

As stated previously the intended user base is SQL administrators and managers who have access to the database.  This is because of the security risk and type of tool it is. The graphs generated are typically found presented by project leads, project managers, and IT Administrators. general users would not be able to use this tool as the inherent assumption of non technical users is that they do not possess permissions to a SQL database or possess the technical skills to query a SQL database.


**Historical Design:**

Initially the project intended to take multiple inputs from data sources such as spreadsheet files, SQL data, and take the data and store it for increasingly quicker use later on. The idea was to take this project and expand it into a private web based business and marketed as a licensed product. On top of gifting a licence free version to my workplace at Google. I realized this product can be expanded on over time. this would mean, coming up with new ideas for personal projects would become less of an issue. So this project has downscaled its initial objectives and evolved to integrate new ideas over time rather than all at once. The redesign keeps in tune with the K.I.S.S. method: Keep, It, Simple, Stupid. Essentially, do one thing well instead of lots of things poorly.

**Future Designs:**

The ability to expand on to this tool was decided to add value and leverage more development opportunities.  Future design planned to use selectable databases, data storage, implement multiple graph generators with the ability to compare differences, take input from spreadsheets and, coded modules in for selectable features.


**In Office Implementation:**

This tool is intended to be used in the office with administrators only.


**Technology implemented:**

**ASP.Net**

ASP.Net framework allows for this tool to work as a webtool. Additionally ASP.Net adds an extra level of security. With the recent open sourcing of the .Net framework and its use in school I felt it to be the logical choice for this part in the stack.


**C#**

I chose C# as it is my main language and is the primary language taught to me at College. In the stack it provides logic flow and prescreening of SQL queries. It adds an additional level of security by not allowing for destructive queries. 


**SQL**

SQL is fundamental in most computer programming. It is the base of what this project works around and where it generates its data for visuals. Data formatting also can happen in the form of SQL queries.
Javascript

This front end scripting language provides the connection to the Google API and generates data passed to the front from the “code behind”. It handles the initial variables that are entered by the user and spits out the results after it gets all the info from the code behind and the google api.


**jQuery**

I implemented jQuery for event detection and handling as well as its future use in GUI manipulation with its draggable class. The use of jQuery has proved useful in better understanding Javascript and its derivative languages. It is also a backbone for part of the Google Charts API. 


**Google Charts API**

Located here: https://developers.google.com/chart/
The Google Charts API is a well documented, easy to implement, secure, and highly effective way of generating graphical data from alpha numeric data. It also is a tool created by my workplace making it easy to implement with internal and confidential data. 


**Data security and privacy**

> “Google does not keep the private data stored in a chart: charts where data is uploaded to Google servers is only done so for the purpose of rendering the charts for you. chart data uploaded to Google servers is maintained a short while for debugging purposes, and then discarded. All Google-authored charts are developed with privacy and security considerations in mind. All Google chart documentation pages include a data policy section that describes whether a chart sends any chart data from the page.”
-Google Visualization Charts Security Policy


**Design Methodologies:**

**Classes:**

As a fundamental of object orientation Classes serve as a way to Segregate code into classifications. In this implementation I have three Classes, one for security another for handing the SQL and another default partial Class for the Webform. This allows me to organize and be more effective in programming the control flow.

**Methods:**

Methods inside the Classes represent another layer to the organization. Methods are called multiple times throughout the program. a notable method would be the custom Message() method that sends an alert to the front end from the “code behind” to notify the user something is wrong or the custom security check method that is instantiated in another Class and accepts method overloading.

**Exception Handling:**

Simple exception handling was used inform the user when part of the software breaks or a SQL query or connection is not correct. This takes the form of a simple “try catch” using both SqlExeption and Exception data types.

**Event Handling:**

Both case and If/else statements are used for logic flow when dealing with the SQL security. Additionally the Javascript implements Jquery for event handling when dealing with the graph selection when it changes changes.

**Parsing and Data Security:**

The C# code implements a two part parser. The first part uses a switch statement of blacklisted characters, if it detects a blacklisted character then it returns true and the SQL query is thrown out the next part of the parser has a set of blacklisted words and a for loop that looks for the words. Using the split and intersect methods it makes sure to only look a words themself vs the .Contains method which looks to see if it occurs anywhere. Intersect takes two arguments. the SQL query and StringComparer.InvariantCultureIgnoreCase treating any formating in the query the same. For example, Drop, drop, DROP or DrOP are treated the same. if any blacklisted words are caught it returns true and the the query is ignored and thrown out.



**Setup Instruction:**

Metrix RMG is hosted on a public github repository 
Get it here: https://github.com/castaway2000/MetrixRMGv1
As of now the best way to install this app is to run it through the publisher tool in Visual Studio. Please see the following site for more details:
http://msdn.microsoft.com/en-us/library/20yh9f1b%28v=vs.140%29.aspx
In this setup I am using microsoft IIS7 to host and no-ip to redirect using the file based publishing method to host this from my home computer.





**THIS WILL NOT WORK WITH SELECT ALL**


**this works with associated X,Y axis queries like the following**


**Example Test Queries: **

`SELECT TOP 10 SA.OrderQty, SH.OrderDate`
`AS OrderDate FROM Sales.SalesOrderDetail AS SA`
`JOIN Sales.SalesOrderHeader AS SH`
`ON SA.SalesOrderID = SH.SalesOrderID ORDER BY SA.OrderQty DESC;`


`SELECT SalesQuota, QuotaDate FROM Sales.SalesPersonQuotaHistory order by Quotadate desc;`


`SELECT SalesLastYear, Name FROM Sales.SalesTerritory;`


`SELECT DISTINCT TOP 20 PV.OnOrderQty, P.Name`
`FROM Production.Product AS P`
`JOIN Purchasing.ProductVendor AS PV`
`ON PV.ProductID = P.ProductID`
`WHERE PV.OnOrderQty IS NOT NULL AND OnOrderQty > 300;`



**lets try to destroy the database!**


`DROP DATABASE AdventureWorks2012;`
`DECLARE @sql varchar(1000); SET @sql = “TRUN” + “CATE TABLE Sales.SalesOrderDetail” ; EXEC (@sql)`


