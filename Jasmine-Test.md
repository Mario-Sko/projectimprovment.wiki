1. added Test in line 61:
```
it('should show entries on start-up', function () {
	// TODO: write test
	var todo = { title: "my todo" };
    	setUpModel([todo]);

    	subject.setView('');

    	expect(view.render).toHaveBeenCalledWith("showEntries", [todo]);
});
```
2. added Test in line 91
```
it('should show active entries', function () {
	// TODO: write test
	var todo = {title: 'my todo', completed: false, title: 'my todo2', completed: true};
	setUpModel([todo]);

	subject.setView('#/active');
        expect(model.read).toHaveBeenCalledWith({completed:false}, jasmine.any(Function));
	expect(view.render).toHaveBeenCalledWith('setFilter', 'active');
	expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
});
```


3. added Test in line 102
```
it('should show completed entries', function () {
	// TODO: write test 
	var todo = {title: 'my todo', completed:true};
	setUpModel([todo]);

	subject.setView('#/completed');
	expect(model.read).toHaveBeenCalledWith({completed:true}, jasmine.any(Function));
	expect(view.render).toHaveBeenCalledWith('setFilter', 'completed');
	expect(view.render).toHaveBeenCalledWith('showEntries', [todo]);
						
});
```
4. added Test in line 158
```
it('should highlight "All" filter by default', function () {
	// TODO: write test
	setUpModel([]);

	subject.setView("");
	expect(view.render).toHaveBeenCalledWith("setFilter", "");
});
```
5. added Test in line 168
```
it('should highlight "Active" filter when switching to active view', function () {
	// TODO: write test
	setUpModel([]);

	subject.setView("#/active");
	expect(view.render).toHaveBeenCalledWith("setFilter", "active");
});
```
6. added Test in line 178
```
it('should toggle all todos to completed', function () {
	// TODO: write test
	var todo = { id: 42, title: "my todo", completed: true };
	setUpModel([todo]);

	subject.setView("");

	view.trigger("toggleAll", { completed: true });

	expect(model.update).toHaveBeenCalledWith(
		42,
		{ completed: true },
		jasmine.any(Function)
	);
});
```
7. added Test in line 194
```
it('should update the view', function () {
	// TODO: write test
	var todos = { id: 42, title: "my todo", completed: true };
				
	setUpModel([todos]);

	subject.setView("");
	view.trigger("toggleAll", { completed: true });

	expect(view.render).toHaveBeenCalledWith("elementComplete", {
		id: 42,
		completed: true
	});
      	
});
```
8. added Test in line 213
```
it('should add a new todo to the model', function () {
	// TODO: write test
	setUpModel([]);

	subject.setView("");
	view.trigger("newTodo", "A new to do item");

	expect(model.create).toHaveBeenCalledWith(
		"A new to do item",
		jasmine.any(Function)
	);
});
```
9. added Test in line
```
it('should remove an entry from the model', function () {
	// TODO: write test
	var todo = { id: 42, title: "my todo", completed: true };
	setUpModel([todo]);		

	subject.setView("");
	view.trigger("itemRemove", { id: 42 });

	expect(model.remove).toHaveBeenCalledWith(42, jasmine.any(Function));
});
```
9. added Test in line
```

```
10. added Test in line
```

```