# SRS - Software Requirements Specification

### Prototype & Risk Status 

###  [[SRS-Review-Summary]]

## Optional: SRS External Document: 
[link](./se-proj03-srs-template.docx)

## Introduction
### Goal

The goal for our project is to create a aggregated review site that will allow users to specify more clearly the type of reviews they are looking for regarding the product they are searching for. Users should have more control over the review filters such as specifying the age of the reviewer and date the review was posted. Even though other aggregated review sites exist, our review site will allow users to find specific aggregated reviews that will allow them to find a review that shares the same opinions and then allowing the users to find a product that is right for them. The overall goal for our website is to make is a review site for all products and not just games but for the beginning phases of this project we will focus primarily on a game review website, with later expansion.

### Scope

Our overall scope is to create a game review site that allows users to specify details about a reviewer to further help the user in finding a product that is right for them based on there defined criteria. For this implementation scope, RevYou will focus on the game review side of the site and not any other for of products. This will be for later implementations.
### Glossary
### Overview

RevYou is an aggregated review site, meaning it takes reviews from other sites such as steam and Metta critique and puts them all in one place, which is our site RevYou. Our site will be unique to other review sites as users can give specific filtering options regarding the reviewer's age, and reputation and how old the review can be. Despite being an aggregated review site, users can add their own reviews about a product directly onto our website. Some features such as creating a review will require an account. The ingenuity of our site comes from the account creation process. When users sign up for our website, they complete details such as age and interests which will help later when writing reviews so this type of information does not have to be specified again. Reviewers having an account will make users searching for reviews convenient. 

## Package Diagram
![](https://github.com/SummerProgram2018/RevYou/blob/master/public/images/SRS5-Package-Diagram.jpg)

## Package Description

| Package Name | Package Description|
| --- | --- |
| Account Handling | The Account handling package handles everything related to account management and account creation. Accounts can also be added, removed, and edited from this package. |
| Income Streams | This package deals with how Ratbit will receive income from the website. Mainly from sources of sponsors such as uplay and such. Advertisement will also be a form of income. |
| Review Searching | This package will handle how the user searches for a review. This package allows users to specify specific filters to search for in a review such as age, gender, and date of review publication. |
| Created Reviews | This package handles how reviews are created for the website. This package ensures that only account holders can create a review |
| Aggregated Reviews | This package handles reviews from other websites and ensures that they meet with the users searching criteria. |
|Reputation | This package handles the reputation of both the reviewer and the review made by a reviewer. Reputation of a review is established by calculating how many upvotes compared to downvotes the review has compared to other reviews in the same category. A reviewer reputation is calculated by how many upvotes and downvotes they have in total over all the reviews they have made. Only reviews that have been created on RevYou can get a reputation. |


## Use cases
### Actor & Stakeholer Table

### Main Use-case Diagram

### UC1

### UC2

## User Stories

As a young gamer, I want to enjoy every game that I buy so that I am not wasting money on bad games.

As someone who is out of their depth when it comes to a product, I want to find one that I won’t be overwhelmed so than I can enjoy that product without to much effort

As a single parent, I want to know that the products I buy for my child are safe and fun so that my child is always safe.

As a developer or manufacturer of a product, I want to know what my users think of my product, so I know what changes I can make to improve the quality of my product.

As a developer or manufacturer of a product, I want to know what kinds of users are reviewing my product, so I can target that kind of person for new products.
As a child I want to know what games people my age are playing so I can also play those games.


## Other / Non-functioanl Requirements
### Environmental Requirements
The development of this application was in firefox however it aims to be supported by all popular web browsers. Later versions of the site will work in phone browsers.
### Hardware Requirements
The first prototype of this application will be for web browsers and therefore the hardware requirements will be any PC or Mac than can run a popular web browser. The site should be operated with a keyboard and a mouse. 
Unsupported hardware include, VR , racing wheels , joysticks, Wii fit boards, guitar hero controllers. These features will be added in future versions of the site.

### Additional Requirements

## User Interface Prototype

## Requirements Table (optional)
