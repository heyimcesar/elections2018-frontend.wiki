# Elections Analyzer 2018 1.0

## Software Requirements Specifications

### Introduction

#### Purpose

This project will obtain data from the Twitter API about the 2018 mexican elections and will analyze that data to determine the popularity levels between the candidates and their respective parties. It will display the results with visual graphs and store data for future analysis.

#### Document Conventions

This document is following the IEEE standards, and will use Arial font for the entirety of its contents. All of the requirements (functional and non-functional) have their own priority and are not listed ordered by it.

#### Intended Audience and Reading Suggestions

This document is intended for professors and researchers in Computer Science and students alike, also for anyone interested on how this project woks and like to further develop it. This document is intended to be read from top to bottom in a linear manner.

#### Product Scope

The scope of this project is to easily determine the popularity of a given candidate in the 2018 mexican presidential elections based on the traffic they have in Twitter (mentions, hashtags, etc). This will be achieved by using the Twitter API for mining data, analyzing it and display the results in an intuitive visual manner (i.e. graphs).

#### References

- <https://developer.twitter.com/>
- <http://tweepy.readthedocs.io/en/v3.5.0/>
- <https://docs.python.org/2/>
- <https://nodejs.org/dist/latest-v9.x/docs/api/>
- <https://docs.angularjs.org/api>

### Overal Description

#### Product Perspective

This product is self-contained, it does not belong to any other product. It is not a replacement to any other developed product and it is intended to serve as a tool to analyze and display data based on what the Twitter API can give us.

#### Product Functions

#### User Classes and Characteristics

**Researcher class user**: It is expected that a user of this class be the most important due to the main purpose of the project. A political scientist may use the project for getting results about presidential elections and make more accurate predictions that people matter. Also, is possible to make studies that define the popularity of a party representative, how much people accept them or reject them, what people want and for what. There are many results a political scientist can obtain using this application, that’s why this is our principal user.

**Voter adult class user**: A person that cares about elections and want to know how to participate can make use of this application to get studies that helps them see how a candidate in specific is doing, what their future look like and, with this, make a decision about who to vote in the elections.

**Interested in elections class user**: Here are the users who can’t vote but may use the information provided by the app for own use or to obtain knowledge regarding the elections. Here may be young students, foreigners, people out of the country, people who can’t participate in the elections.

#### Operating Environment

The service will operate in x86 systems (Unix-like) such as Linux or BSD variants. This refers as a maintainable and scalable hardware architecture. For instance, this particular implementation of the project will run on Ubuntu 16.04.03 LTS distribution [Xenial Xerus] (Long Term Support) due to the stability and wide documentation.

#### Design and Implementation Constraints

One of the key functionalities in the system is the connection with the Twitter API for retrieving the information. Like every open API, Twitter has its own restrictions that can be considered constraints for the implementation.
We are using two big functionalities on the Twitter API:

1. Search API:
    - Response formats: JSON.
    - Requires authentication: Yes (user context only).
    - Rate limited: Yes.
    - Requests / 15-min window (user auth): 180.
    - Requests / 15-min window (app auth): 450.
2. Filter realtime Tweets:
    - Response formats: JSON.
    - Requires authentication: Yes (user context only).
    - Rate limited: Yes.
    - Allows up to 400 track keywords, 5,000 follow user ids and 25 0.1-360 degree location boxes.

#### User Documentation

A user-administrative manual will be included in the delivery of this project, a guidance for the end-user that will implement several internally defined and other self-made functions (through system’s framework). This descriptive manual will also contain a brief documentations of each project general components, such as: Back-end, Front-end and Data Analysis; so that the understanding and execution of the system will be completely covered.

#### Assumptions and Dependencies

 One of the assumptions that we have is that the Twitter API doesn’t change their architecture or limits on how we can use it. That is because we need to mine tweets (data) and we need the API to be flexible on that sense.

### External Interface Requirements

#### Hardware Interfaces

The most important component that we will need to have in order to host our product is a Server. We have two options for this, either AWS (Amazon Web Services) or Azure. Both have all the tools we need in order to put up the web app we want. Another component is the DataBase, we will use a MySQL DB provided by the Web Services provider we choose. We will not host nor run anything for the project in our own hardware.

#### Software Interfaces

- Python, version 2.7. Used for natural language processing and machine learning procedures
- NodeJS, version 9.4.0.
- AngularJS, version 4.0.0

### Other Non-Functional Requirements

#### Safety Requirements

It is necessary that the server that is mining the twitter data has certain characteristics so that it does not present any problem. It is important the use of services such as AWS, Azure, Bluemix or any service that has the ability to be scalable according to the demand of resources of your program.

#### Security Requirements

Our project will use environment variables. This in order that it can be configured and used in a simple way on any computer. Each computer that is running our program must have its own public and secret keys to the twitter API.

    CONSUMER_KEY="$consumer_key"
    CONSUMER_SECRET="$consumer_secret"
    ACCESS_TOKEN="$access_token"
    ACCESS_TOKEN_SECRET="$access_token_secret"

On the frontend side it will not be necessary to implement security with tokens or keys cause the design of our app does not demand the use of users and passwords.

#### Software Quality Attributes

The project will be using a TDD technique, as for the measure of any change that may cause a malfunction will be detected with this implementation.

### Developers

- César González 
- Gabriel Trujillo
- Mark Rivera
- Alejandro Vázquez
- Miguel Basilio
- Andrés Ruiz
- Gabriel Áviles