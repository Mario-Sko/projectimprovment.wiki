## 1. Bug 
There was a misspelling  in /js/controller.js file at line 95. One "d" in "addItem" was to much. 

Bug:
Controller.prototype.adddItem = function (title) 

Fixing:
Controller.prototype.addItem = function (title)

## 2. Bug
In /js/store.js file there was a conflict between duplicate IDs. 
**Bug**:
`Store.prototype.save = function (updateData, callback, id) {`
		`var data = JSON.parse(localStorage[this._dbName]);`
		`var todos = data.todos;`

		`callback = callback || function () {};`

		`// Generate an ID`
	    `var newId = ""; `
	    `var charset = "0123456789";`

        `for (var i = 0; i < 6; i++) {`
     		`newId += charset.charAt(Math.floor(Math.random() * charset.length));`
		`}`

		`// If an ID was actually given, find the item and update each property`
		`if (id) {`
			`for (var i = 0; i < todos.length; i++) {`
				`if (todos[i].id === id) {`
					`for (var key in updateData) {`
						`todos[i][key] = updateData[key];`
					`}`
					`break;`
				`}`
			`}`

			`localStorage[this._dbName] = JSON.stringify(data);`
			`callback.call(this, todos);`
		`} else {`

    		`// Assign an ID`
			`updateData.id = parseInt(newId);`
    

			`todos.push(updateData);`
			`localStorage[this._dbName] = JSON.stringify(data);`
			`callback.call(this, [updateData]);`
		`}`
	`};`

	`/**`
	 `* Will remove an item from the Store based on its ID`
	 `*`
	 `* @param {number} id The ID of the item you want to remove`
	 `* @param {function} callback The callback to fire after saving`
	 `*/`
	`Store.prototype.remove = function (id, callback) {`
		`var data = JSON.parse(localStorage[this._dbName]);`
		`var todos = data.todos;`
		`var todoId;`
		
		`for (var i = 0; i < todos.length; i++) {`
			`if (todos[i].id == id) {`
				`todoId = todos[i].id;`
			`}`
		`}`

		`for (var i = 0; i < todos.length; i++) {`
			`if (todos[i].id == todoId) {`
				`todos.splice(i, 1);`
			`}`
		`}`

		`localStorage[this._dbName] = JSON.stringify(data);`
		`callback.call(this, todos);`
	`};`


**Fix:**

 ``Store.prototype.save = function (updateData, callback, id) {``
    ``var data = JSON.parse(localStorage[this._dbName]);``
    ``var todos = data.todos;``

    ``callback = callback || function () {};``

    ``var sameId = "true"``
    ``var updateClick = "true"``
	
     ``// If an ID was actually given, find the item and update each property``

      ``if (id) {``
	``updateClick = "wrong"``
	``for (var i = 0; i < todos.length; i++) {``
	    ``if (todos[i].id === id) {``
		``for (var key in updateData) {``
		   ``todos[i][key] = updateData[key];``
		``}``
		``break;``
	      ``}``		
	   ``}``
	
	  ``localStorage[this._dbName] = JSON.stringify(data);``
	  ``callback.call(this, todos);``
				
	``} else {``		
	  ``var newId = ""; ``
	  ``var charset = "0123456789";	``
						
	   ``while(sameId == "true"){``
	     ``// Generate an ID``									
	     ``for (var i = 0; i < 6; i++) {``
     		``newId += charset.charAt(Math.floor(Math.random() * charset.length));``
	      ``}``
	      ``sameId = "false" ``
	      ``for(let i = 0; i < todos.length; i++){``
	           ``if(todos[i].id == newId ){``
		       ``sameId = "true"     		 ``
			``i = todos.length``
      		     ``}``
	         ``}``
	     ``}``
			
	      ``// Assign an ID``
	      ``updateData.id = parseInt(newId);``
              ``console.log("update :" + updateData.id)``
	      ``updateClick = "true"``
	      ``todos.push(updateData);``
	      ``localStorage[this._dbName] = JSON.stringify(data);``
	      ``callback.call(this, [updateData]);					``
	    ``}``		
	``};``

## 3. Bug

The app has a responsive web design and there are CSS declaration for different viewports in the css/index.css. 

**Bug: **
There is no viewport code in the index.html file 

**Fix:**
<meta name="viewport" content="width=device-width, initial-scale=1.0">

