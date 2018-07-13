# SDS - Software Design Specification

## Introduction Document Goals

### Main Product Features & Capabilities

RevYou will be an aggregated review sites, while many aggregated review sites already exist RevYou will focus on informing the user on what type of person is writing the reviews that they are reading. RevYou hopes that this will give there user more confidence when investing money and time into products.
As well as having many fields to search for reviewers by RevYou hopes to implement the standard features of review sites, This includes :
 - User sign up and log in
 - Searching for products
 - Searching for Reviews
 - Adding Reviews

The first iteration of RevYou will only have a limited number of products and will only feature Games, Movies, Books and Boots. Further Iteration hope to expand the product types.


## Related Documentation
- [Risk Management](Project-inception#risk-management)
- [[Soft-Design-Specification]]

## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

### Deployment Diagrams

![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/deployment%20diagram.png)

This deployment diagram will aid in ensuring a majority of the non-functional requirements will be met by ensuring security and privacy. Separating the user account details and the rest of the review storage data into two different databases will make it harder for SQL injection statements to be inserted in the search bar. At the current progress of the project, we are using JSON to replicate the MySQL databases until we reach a stage where we can implement the SQL.

### CRC Cards & Class Diagrams
![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/crc%20-%20review%20edits.jpg)
![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/crc-%20review%20field.jpg)
![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/crc-review.jpg)
![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/crc-user.jpg)
![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/crc-product.jpg)
![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/crc-database.jpg)
![]()

### Behaviour: Sequence and/or State Diagrams
![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/sequence%20diagram%20(1).png)

The sequence diagram demonstrates how the website will behave with everyday user interactions that will be used on RevYou. The two separate databases can be shown in action with the sequence diagram demonstrating how they will work together on the website. The multi-stepped process of the upvote/ downvote calculation is displayed along with the reputation system.
### Persistence

![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/Screenshot%20from%202018-07-13%2013-06-32.png)
### Non-functional Requirements
|Ref. #|Description|
|---|---|
|NFR 01|The website shall be secure|
|NFR 02|The website will protect account holders privacy and security of information|
|NFR 03|The website will filter out illicit content from reviews|
|NFR 04|The website will contain 0% illegal content|
|NFR 05|The websites reviews will be ordered by most upvotes to most downvotes|
|NFR 06|The website will allow users to remove their review at any time |
|NFR 07|The website will allow users to create an account|
|NFR 08|The website will allow users to delete their account at any time |
|NFR 09|The website will allow customers to search for specific reviews |
|NFR 10|The website will allow customers to specify the search parameters|


### Wireframes
![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/homespage.png)
![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/homepage%20profile%20expanded.png)
![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/homepage%20left%20side.jpg)
![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/game%20review%20page.jpg)
![search_results](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/search%20results.jpg)
![add_a_review_page](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/add%20a%20review%20page.jpg)
![login_page](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/login%20page.jpg)