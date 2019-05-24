# Mongoose Middleware
Mongoose Middleware (also called pre and post hooks) are functions which are passed control during the execution of asynchronous functions. They let you interact with the record before they are pass to the DB.

## Types of Middleware
* document middleware
* model middleware
* aggregate middleware
* query middleware

## Use Cases
Format the data entry with the `pre` hook:
User input: john doe -> John Doe