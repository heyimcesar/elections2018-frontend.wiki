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