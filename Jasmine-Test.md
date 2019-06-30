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
4. added Test in line
```

```
5. added Test in line
```

```
6. added Test in line
```

```
7. added Test in line
```

```
8. added Test in line
```

```
9. added Test in line
```

```
10. added Test in line
```

```