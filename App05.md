# App05: Product Stock Application (with console based UI)
*Students need to take a copy of this wiki page for their documentation, See [Wiki Documentation](https://github.com/BNU-CO452/BlueJ-Apps/wiki/CO452-Wiki-Documentation) which has a link to a video demonstration*
## Description
This is the first BlueJ application that will offer a user interface so that the application can be run by a user without using the BlueJ Object Bench.  It is based on the Stock Manager which contained a list of products that were being stocked and sold.

This application uses the **StockManager** and **Product** classes from App04 and adds a user interface class **StockApp** and a **Program** class which can be used to run the application without having to create any objects first.

The **InputReader** class is there to assist simple user input in the terminal window sometimes referred to as the console or command window.

![Class Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/appo5-classes.jpg)

## Program Design
### UML: Use Case Diagram
![UML: Use Case Diagram](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/UCD-App05.jpg)

### UML: Class Diagram (10 marks)
I have investigated the different Java IDEs (Integrated Development Environments) as some of them support UML, and in particular JDeveloper by Oracle can be used to easily create a full class diagram (see below).  JDeveloper also can create use case, sequence and activity diagrams.  It is also free.

[Best Java IDEs for 2020](https://github.com/BNU-CO452/BlueJ-Apps/wiki/Java-IDEs)   

#### BlueJ Extensions
Please watch this short video (10 mins) on how to extend BlueJ so that it can produce a more detailed Class diagram, however it is difficult to product and has no ability to show the relationships between the classes.  The multi-project workspace extension, is in my view worth installing and I use it all the time.  Similarly adding getter/setters automatically is worth using.    
[Installing BlueJ Extensions Video](https://www.youtube.com/watch?v=x3p01Eh-kTY&feature=youtu.be&ab_channel=DerekPeacock)
#### Visual Paradigm
Visual Paradigm is a full CASE (Computer Aided Software Engineering) tool that can generate code from diagrams and diagrams from code.  Only the Standard Edition and above can create a class diagram from java code.  So you can use that by downloading and installing the 1 month free trial edition.   

Please watch this video [How to Create Class and Use Case Diagrams using Visual Paradigm](https://www.youtube.com/watch?v=_eiKjYQ99ZM&feature=youtu.be&ab_channel=DerekPeacock)

*The student must replace this UML diagram with their own class diagram!*

![UML: Class Diagram](https://github.com/BNU-Comp-Ronan/BlueJ-PartA/blob/master/images/UML_App05.jpg)   
## Testing

### Black Box Testing (10 marks)
*The student must complete the following black box tests.  The actual product and id can be changed*
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 111,<br/> Name = "Samsung Galaxy S10" | Product added | Product added | No changes to be made|
| 02 | Add Product | id = 112,<br/> Name = "Samsung Galaxy S20" | Product added | Product added | No changes to be made|
| 03 | Add Product | id = 113,<br/> Name = "Apple iPhone 11" | Product added |  Product added| No changes to be made|
| 04 | Add Product | id = 114,<br/> Name = "Apple iPhone 12" | Product added |  Product added| No changes to be made|
| 05 | Add Product | id = 115,<br/> Name = "Motorola G9 Plus" | Product added |  Product added| No changes to be made|
| 06 | Add Product<br/>(duplicate ID) | id = 103,<br/> name = "New Product" | Error Message | Error Message | No changes to be made|
| 07 | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message | Product Added | Need to add a check to see if the name is blank.|
| 08 | Remove Product | id = 113| Product removed | Product Removed | The product ID is still stored|
| 09 | Remove Product<br/>(invalid ID) | id = 203| Error Message | Error Message | No changes to be made|
| 10 | Print All Products | Print Chosen | 15 products listed | 15 Products listed | No changes to be made|
| 11 | Deliver Product | id = 112,<br/> amount = 8 | quantity = 8 | 8 Products Delivered | No changes to be made|
| 12 | Deliver Product<br/>(-ve amount) | id = 112,<br/>amount = -4 | Error Message | Error Message | No changes to be made|
| 13 | Sell Product | id = 112,<br/> amount = 2 | quantity = 6 | Sold 2 products and stock decresed by 2 |No changes to be made |   
| 14 | Sell Product<br/>(> stock) | id = 112,<br/> amount = 10 | quantity = 0 | Error Message | Need to add code that sells all remaining stock.|   
| 15 | Sell Product<br/>(-ve quantity) | id = 112,<br/> quantity = -2 | Error Message | Sold -2 Products | Need to add a check for negative values.|   
| 16 | Search Product | name = "Samsung" | 2 Product Listed | 2 Products Listed | No changes to be made|
| 17 | Low Stock | amount = 5 | 14 Products Listed | 14 Products Listed | No changes to be made|

*The student must provide a link to a text file recording (or recordings) of this testing from a terminal window*   

[Tests 1 to 7.txt](https://github.com/BNU-Comp-Ronan/BlueJ-PartA/blob/master/app05-stock/Testing1-7.txt)   
[Tests 8 to 10.txt](https://github.com/BNU-Comp-Ronan/BlueJ-PartA/blob/master/app05-stock/Testing8-10.txt)

[Tests 11 to 14.txt](https://github.com/BNU-Comp-Ronan/BlueJ-PartA/blob/master/app05-stock/testing11-14.txt)  
[Tests 15 to 17.txt](https://github.com/BNU-Comp-Ronan/BlueJ-PartA/blob/master/app05-stock/Testing15-17.txt)     

## Evaluation (10  Marks)
This Application isn’t suitable for use is the real world as it can’t store the Stock once you have closed down the application. For this reason, the application must be left running indefinitely. To fix this issue the app can store all the data into a notepad which can be read and written into. 
A big concern of this application is that it has no security checks as anyone is allowed to order stock once they have gained access to the application. 
Another problem is that it can’t warn or restock low products automatically and needs user input to check for these. A Fix to this problem would be that when ever an item is sold it runs the low stock code allowing it to restock automatically.
One problem when searching for a product is that you need to type the product name using the correct syntax, if this is not done the app can’t find the product. A way to fix this would be whenever it looks for a product it will change all the character into uppercase allowing the characters to be matched.
The app should also be more user friendly as one a method has finished running it will direct the user back to the menu making it hard to look at the results of the method. This can be fixed by a simple back command that allows the user to choose when they want to go back to the menu and not lead them back to it right after a method has finished running.
One positive about the app is that it is fairly simple to use. This is as it uses simple inputs that are also explained allowing nearly anyone to use this application with too much training.