# Architecture

## About the Application
The app is written in Vanilla JS with MVC (Model View Controller)

_Model_ is the place where all data is stored and doesn’t know about the views and controllers

_View_ is what the user can see. Besides the user are able to interact with the app

_Controller_ takes in user commands. It is like a glue between the model and view. It sends commands to the model for data updates and sends instructions to view to update interface.

Advantage of the MVC:
* Faster development process
* Ability to provide multiple views
* Support for asynchronous techniqu

Disadvantages of the MVC:
* Increase the system architecture and implementation complexity
* In view of low efficiency model of data access (view may require multiple calls to get enough to display data)

## Files of the Application