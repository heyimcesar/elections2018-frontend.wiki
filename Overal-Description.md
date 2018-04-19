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