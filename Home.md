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

#### Front-end

The front-end for this project was developed as a web app using Angular 2, which is a JavaScript framework. This was complemented with Material design for the beauty. For the graphs, Chart.js was the choice. All this was deployed in Firebase, for simplicity and practicality. Firebase helps us with fast deploy for iterative stages.

#### Back-end

The back-end is developed also with JavaScript, using Node.js. Sockets were meant to be used, for real time updates and results. At the moment, a simple API with normal GET calls was implemented, because of some issues with the socket and the connection to it.

Api reference: <https://github.com/GabrielAvilesR/elections-real/>

#### References

- <https://developer.twitter.com/>
- <http://tweepy.readthedocs.io/en/v3.5.0/>
- <https://docs.python.org/2/>
- <https://nodejs.org/dist/latest-v9.x/docs/api/>
- <https://docs.angularjs.org/api>

### Developers

- César González 
- Gabriel Trujillo
- Mark Rivera
- Alejandro Vázquez
- Miguel Basilio
- Andrés Ruiz
- Gabriel Áviles