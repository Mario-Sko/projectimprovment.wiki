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

 ```
    Store.prototype.save = function (updateData, callback, id) {
    var data = JSON.parse(localStorage[this._dbName]);
```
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

**Bug:**
There is no viewport code in the index.html file 

**Fix:**
`<meta name="viewport" content="width=device-width, initial-scale=1.0">`

## 4. Bug
The label tag with the for attribute has no id attribute in the input tag. But it should be equal to the id attribute of the related element to bind them together.

**Bug:**

`<input class="toggle-all" type="checkbox">`
`<label for="toggle-all">Mark all as complete</label>`

**Fix:**

`<input id="toggle-all" class="toggle-all" type="checkbox">`
`<label for="toggle-all">Mark all as complete</label>`

## 5. Bug
The url contend is not encoded

1.Bug:
content: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="-10 -18 100 135"><circle cx="50" cy="50" r="50" fill="none" stroke="#ededed" stroke-width="3"/></svg>');
}

2.Bug:

.todo-list li .toggle:checked:after {
	content: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg "width="40" height="40" viewBox="-10 -18 100 135"><circle cx="50" cy="50" r="50" fill="none" stroke="#bddad5" stroke-width="3"/><path fill="#5dc2af" d="M72 25L42 71 27 56l-4 4 20 20 34-52z"/></svg>');
}

1.Fix:
content: url('data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%22http%3A//www.w3.org/2000/svg%22%20width%3D%2240%22%20height%3D%2240%22%20viewBox%3D%22-10%20-18%20100%20135%22%3E%3Ccircle%20cx%3D%2250%22%20cy%3D%2250%22%20r%3D%2250%22%20fill%3D%22none%22%20stroke%3D%22%23ededed%22%20stroke-width%3D%223%22/%3E%3C/svg%3E');


2.Fix:

.todo-list li .toggle:checked:after {
content: url('data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%2240%22%20height%3D%2240%22%20viewBox%3D%22-10%20-18%20100%20135%22%3E%3Ccircle%20cx%3D%2250%22%20cy%3D%2250%22%20r%3D%2250%22%20fill%3D%22none%22%20stroke%3D%22%23bddad5%22%20stroke-width%3D%223%22%2F%3E%3Cpath%20fill%3D%22%235dc2af%22%20d%3D%22M72%2025L42%2071%2027%2056l-4%204%2020%2020%2034-52z%22%2F%3E%3C%2Fsvg%3E');
}

