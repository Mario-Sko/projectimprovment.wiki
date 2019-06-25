# Architecture

## About the Application
The app is written in Vanilla JS with MVC (Model View Controller)

_Model_ is the place where all data is stored and doesn’t know about the views and controllers
_View_ is what the user can see. Besides the user are able to interact with the app
_Controller_ takes in user commands. It is like a glue between the model and view. It sends commands to the model for data updates and sends instructions to view to update interface.

**Advantage of the MVC:**
* Faster development process
* Ability to provide multiple views
* Support for asynchronous techniqu

**Disadvantages of the MVC:**
* Increase the system architecture and implementation complexity
* In view of low efficiency model of data access (view may require multiple calls to get enough to display data)

## Folder Structure of the Application

**Root Folder**
* index.html : This is the main page of the application. It load all the javascript and CSS files
* package.json : You find the package dependencies for the project

**root/js**
* app.js: Sets up a new Todo list and use all MVC componets with the helper files.
* controller.js: takes a model and view and acts as the controller between the
* helpers.js contains methods for the interaction with the DOM
* model.js: contains functions to manages the data of the application
* store.js: creates a local storage object. The storage is only in the cache.
* view.js: contains methods to display the data to the user and to visualize the app.

**root/node_modules**
* jasmine-core folder: contains to write automated test with Jasmine Framework. Jasmine Framwork tests the application

**root/test**
* controllerSpec.js: contains all the unit tests with the Jasmine Framework
* specRunner.html: shows the results of the unit tests

**FILES/CSS**
* contains the CSS-files for the application

## Prototyps of the applications JS-Files

**Prototyps of the Controller**
* _setView_: Loads and initialises the view

* _showAll_: All items were displayed in the todo-list

* _showActive_: Renders all active/uncompleted tasks

* _showComplited_: Renders all completed tasks

* _addItem_: add an item and save the item in the local storage with ID

* _editItem_: begin to editing mode and match the correct ID of the idem

* _editItemSave_: Finishes the item editing mode successfully with the correct ID

* _editItemCancel_: Cancels the item editing mode.

* _removeItem_: it'll find the DOM element matching that ID, remove it from the DOM and also remove it from storage.

* _removeCompletedItems_: Will remove all completed items from the DOM and storage.

* _toggleCompleted_: Give it an ID of a model and a checkbox and it will update the item in storage based on the checkbox's state.

* _toggleAll_: Will toggle ALL checkboxes' on/off state and completeness of models. Just pass in the event object

**STORAGES**

* _Store_: Creates a new client side storage object and will create an empty collection if no collection already exists.

* _find_: finds items based on a query given as a JS object

* _findAll_: will retrieve all data from the collection

* _save_: will save the given data to the Database. If no item exists it will create a new item, otherwise it'll simply update an existing item's properties

* _remove_: will remove an item from the Store based on its ID

* _drop_: will drop all storage and start fresh


**VIEW**
* _view_: contain methods to display the data to the user and to visualize the app.

**HELPER**

There are methods for the interaction with the DOM like get elements by CSS selector, Attach a handler to event for all elements that match the selector or find the element's parent with the given tag name

**TEMPLATE**

* _Template_: Sets up defaults for all the Template methods such as a default template

* _itemCounter_: Displays a counter of how many to dos are left to complete

* _clearCompletedButton_: Updates the text within the "Clear completed" button

