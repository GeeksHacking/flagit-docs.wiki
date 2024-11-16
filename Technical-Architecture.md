# Technical Architecture 

## Brief

Flagit is comprised of a few key components:

### Dashboard
This is a NextJS Web-app, which acts as the main user view into the data that Flagit collects. 

### Query API
This is an API around Firebase, which acts as the interface for the database to be accessed by either the Dashboard or the Bot. 

### Bot
This is a set of Bot implementations which each translate received messages into anonymous data to be cached. There is one implementation for each communication platform we support. 


[Architectural Document](https://lucid.app/lucidchart/74546a77-8398-4c58-9c8e-2d86b31f1028/edit?viewport_loc=60%2C185%2C1579%2C873%2C0_0&invitationId=inv_30aee402-57e0-4c57-9679-9da9734cc769)
