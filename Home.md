Welcome to the To-do-list-app wiki!

# To-do list app

This app was created by Oscar Godson and refactored by Christoph Burgmer. It's an app that enables you to list all of your tasks in order to organise your life and keep you up to task with what needs to be done.

### *Requirements*?

You need a visual code editor,GitHub and git.
To get the files on your local computer, you need to fork into your own GitHub account.

### How is the app initiated ?
 
We set up a brand new to-do list by using a constructor function called to do and giving it a argument of name : 

```
function Todo(name) {
    this.storage = new app.Store(name);
    this.model = new app.Model(this.storage);
    this.template = new app.Template();
    this.view = new app.View(this.template);
    this.controller = new app.Controller(this.model, this.view);
  }
```

We created an initial to do list : ` var todo = new Todo("todos-vanillajs");`

On load the function setView() is called, the default view is All and the default location hash is #all, which shows all list items regardless of if they've been completed or not. If we change the view from all to completed or to only active setView() will be called again.

```
 function setView() {
    todo.controller.setView(document.location.hash);
  }
  $on(window, "load", setView);
  $on(window, "hashchange", setView);
```
A method attached to the view constructor function will be called, This function is:

```
View.prototype.render = function (viewCmd, parameter) {
    var self = this;

var viewCommands = {
      showEntries: function () {
        self.$todoList.innerHTML = self.template.show(parameter);
      }
}
//In this case viewCmd = showEntries
 viewCommands[viewCmd]();
}
```

### Adding a new item to the list

*This is done in many steps :* 


#### 1.It starts with the creation of a local storage object
   
If no list has been created yet a new client side storage object will be initialised and it takes a parameter of name`and a callback that will depend on the action . In the event that we are adding a list the callback is 
```
function Store(name, callback) {
    callback = callback || function () {};

    this._dbName = name;

    if (!localStorage[name]) {
      var data = {
        todos: [],
      };

      localStorage[name] = JSON.stringify(data);
      
    }

    callback.call(this, JSON.parse(localStorage[name]));
   
  }
```
 
#### 2.The model instance is created

- The Model constructor function that takes a parameter of store, which is a reference to the client side storage class, is created.
 
```
function Model(storage) {
    this.storage = storage;
  }
```
- A new todo Model is created and we add a method called create to the Model prototype. This method takes 2 arguments, a title (which is a string) and a callback. Within this method a new item object is created called newItem and it takes 2 keys , title and completed. 
A method attached to the store prototype will save the given data to the database. This method is discussed further in the saving items section.
```
Model.prototype.create = function (title, callback) {
    title = title || "";
    callback = callback || function () {};

    var newItem = {
      // trim removes whitespace from both ends of a string
      title: title.trim(),
      completed: false,
    };

    this.storage.save(newItem, callback);
  };

```

The callback in this case is as follows 
```
Controller.prototype.addItem = function (title) {
    var self = this;
    if (title.trim() === "") {
      return;
    }

    self.model.create(title, function () {
      self.view.render("clearNewTodo");
      self._filter(true);
    });
  };
```

#### 3.The view constructor takes a todo application event and registers the handler. The event in this case is newTodo

```
 View.prototype.bind = function (event, handler) {
    var self = this;
 if (event === "newTodo") {
      $on(self.$newTodo, "change", function () {
        handler(self.$newTodo.value);
      });
    }
}
```

the handler is
 ```
function Controller(model, view) {
    var self = this;
    self.model = model;
    self.view = view;

    self.view.bind("newTodo", function (title) {
      self.addItem(title);
    });
}
```
#### Saving items

A save method is attached to the store constructor function, this saves the given data to the database.  If no item exists it will create a new item, otherwise it'll simply update an existing item's properties. A new id is generated and then assigned to the todo item if none has already been assigned. the new todo now has a key of title,completed and id.

```
/*
 updateData : The data to save back into the DB
 callback : The callback to fire after saving
   id : An optional param to enter an ID of an item to update
/*

Store.prototype.save = function (updateData, callback, id) {
    var data = JSON.parse(localStorage[this._dbName]);
    var todos = data.todos;
    callback = callback || function () {};
    
    // If an ID was actually given, find the item and update each property
    if (id) {
      for (var i = 0; i < todos.length; i++) {
        if (todos[i].id === id) {
          for (var key in updateData) {
            todos[i][key] = updateData[key];
          }
          break;
        }
      }

      localStorage[this._dbName] = JSON.stringify(data);
      callback.call(this, todos);
    } else {
      // Generate an ID
      let newId = Date.now();
      // Assign an ID
      updateData.id = parseInt(newId);
      todos.push(updateData);
      localStorage[this._dbName] = JSON.stringify(data);
      callback.call(this, [updateData]);
      
    }
  };
```

### Updating a todo list item

When we double click to edit an item, many steps are called into play.

#### 1. The view constructor function renders the given command with the options

the given command in this case is setfilter, according to the page location we are on we see the tasks. The parameter here is currentPage.

Here is the function : 
 
```
View.prototype.render = function (viewCmd, parameter) {
    var self = this;
 var viewCommands = {
 setFilter: function () {
        self._setFilter(parameter);
       viewCommands[viewCmd]();
  };
}
```

#### 2.Finds the item based on the id passed as a query

```
Store.prototype.find = function (query, callback) {
    if (!callback) {
      return;
    }

    var todos = JSON.parse(localStorage[this._dbName]).todos;
 
    callback.call(
      this,
      todos.filter(function (todo) {
        for (var q in query) {
          if (query[q] !== todo[q]) {
            return false;
          }
        }
        return true;
      })
    );
  };

```
The callback in the function above is :

```
 Controller.prototype.editItem = function (id) {
    var self = this;
    self.model.read(id, function (data) {
      self.view.render("editItem", { id: id, title: data[0].title });
    });
  };
```

#### 3.The view constructor editItem method gives an "editing" class name to the list item.

The list item is selected according to the id then we give it a class of editing.
When we've entered our input it is given a class name of edit and appended to the list item and the list item title is changed to the input value.

```
View.prototype._editItem = function (id, title) {
    var listItem = qs('[data-id="' + id + '"]');
    if (!listItem) {
      return;
    }

    listItem.className = listItem.className + " editing";

    var input = document.createElement("input");
    input.className = "edit";
    
    listItem.appendChild(input);
    input.focus();
    input.value = title;
  };
```

#### 4. The bind method attached to the view constructor takes the itemEdit event and registers the handler

```

  View.prototype.bind = function (event, handler) {
    var self = this;
 else if (event === "itemEdit") {
      $delegate(self.$todoList, "li label", "dblclick", function () {
        handler({ id: self._itemId(this) });
        
      });
  };

```

The handler in the above function is : 
```
function Controller(model, view) {
    var self = this;
    self.model = model;
    self.view = view;
 self.view.bind("itemEdit", function (item) {
      self.editItem(item.id);
    });
}
```

#### 5. Item is updated in the database , the store.protytpe.save function is called : 

```
Store.prototype.save = function (updateData, callback, id) {
    var data = JSON.parse(localStorage[this._dbName]);
    var todos = data.todos;
    callback = callback || function () {};
    // If an ID was actually given, find the item and update each property
    if (id) {
      for (var i = 0; i < todos.length; i++) {
        if (todos[i].id === id) {
          for (var key in updateData) {
            todos[i][key] = updateData[key];
          }
          break;
        }
      }

      localStorage[this._dbName] = JSON.stringify(data);
      callback.call(this, todos);
    } else {
      // Generate an ID
      let newId = Date.now();
      // Assign an ID
      updateData.id = parseInt(newId);
      todos.push(updateData);
      localStorage[this._dbName] = JSON.stringify(data);
      callback.call(this, [updateData]);
    }
  };

```
The callback being referred to in the above function is as follows: 

```
Controller.prototype.editItemSave = function (id, title) {
    var self = this;

    while (title[0] === " ") {
      title = title.slice(1);
    }

    while (title[title.length - 1] === " ") {
      title = title.slice(0, -1);
    }

    if (title.length !== 0) {
      self.model.update(id, { title: title }, function () {
        self.view.render("editItemDone", { id: id, title: title });
      });
    } else {
      self.removeItem(id);
    }
  };

```


### Deleting an item from the list

#### 1. A model with the specified query is found using the read method on the model constructor function

```
Model.prototype.read = function (query, callback) {
    var queryType = typeof query;
    callback = callback || function () {};
    
    if (queryType === "function") {
      callback = query;
      return this.storage.findAll(callback);
    } else if (queryType === "string" || queryType === "number") {
      query = parseInt(query, 10);
      this.storage.find({ id: query }, callback);
    } else {
      this.storage.find(query, callback);
    }
  };
```
The queryType is a function and the callback is: 

```
Controller.prototype.removeItem = function (id) {
    var self = this;
    var items;
    self.model.read(function (data) {
      items = data;
    });

    items.forEach(function (item) {
      if (item.id === id) {
      }
    });

    self.model.remove(id, function () {
      self.view.render("removeItem", id);
    });

    self._filter();
  };

```

#### 2.All the data from the collection is retrieved

```
Store.prototype.findAll = function (callback) {
    callback = callback || function () {};
    callback.call(this, JSON.parse(localStorage[this._dbName]).todos);
    
  };
```

The callback is : 

```
controller.model.read(function (data) {
      items = data;
    });
```

#### 3.A model is removed from storage

```
Model.prototype.remove = function (id, callback) {
    this.storage.remove(id, callback);
  };
```

The callback is: 

```
 controller.model.remove(id, function () {
     controller.view.render("removeItem", id);
    });
```

#### 4.A count of all the todos is returned

```
 Model.prototype.getCount = function (callback) {
    var todos = {
      active: 0,
      completed: 0,
      total: 0,
    };
    this.storage.findAll(function (data) {
      data.forEach(function (todo) {
        if (todo.completed) {
          todos.completed++;
        } else {
          todos.active++;
        }

        todos.total++;
      });
      callback(todos);
    });
  };
```

The callback in this function is: 
```
Controller.prototype._updateCount = function () {
    var self = this;
    self.model.getCount(function (todos) {
      self.view.render("updateElementCount", todos.active);
      self.view.render("clearCompletedButton", {
        completed: todos.completed,
        visible: todos.completed > 0,
      });

      self.view.render("toggleAll", {
        checked: todos.completed === todos.total,
      });
      self.view.render("contentBlockVisibility", { visible: todos.total > 0 });
    });
  };
```
 It updates the pieces of the page which change depending on the remaining number of todos


#### 5. The given command is rendered with the options 

```
View.prototype.bind = function (event, handler) {
    var self = this;
else if (event === "itemRemove") {
      $delegate(self.$todoList, ".destroy", "click", function () {
        handler({ id: self._itemId(this) });
      });

```
and the handler is: 
 ```
 self.view.bind("itemRemove", function (item) {
      self.removeItem(item.id);
    });
```

### Marking an item as complete

#### 1.Save the given data to the database

```
Store.prototype.save = function (updateData, callback, id) {
    var data = JSON.parse(localStorage[this._dbName]);
    var todos = data.todos;
    callback = callback || function () {};
 
    // If an ID was actually given, find the item and update each property
    if (id) {
      for (var i = 0; i < todos.length; i++) {
        if (todos[i].id === id) {
          for (var key in updateData) {
            todos[i][key] = updateData[key];
          }
          break;
        }
      }

      localStorage[this._dbName] = JSON.stringify(data);
      callback.call(this, todos);
    } else {
      // Generate an ID
      let newId = Date.now();
      // Assign an ID
      updateData.id = parseInt(newId);
      todos.push(updateData);
      localStorage[this._dbName] = JSON.stringify(data);
      callback.call(this, [updateData]);
    }
  };
```
The callback is 
```
 Controller.prototype.toggleComplete = function (id, completed, silent) {
    var self = this;
    self.model.update(id, { completed: completed }, function () {
      self.view.render("elementComplete", {
        id: id,
        completed: completed,
      });
    });

    if (!silent) {
      self._filter();
    }
  };

```

The controller is given ID of a model and a checkbox and it will update the item in storage based on the checkbox's state.


#### 2. Model is updated with an ID, the data to update and a callback to fire when the update is complete

```
Model.prototype.update = function (id, data, callback) {
    this.storage.save(data, callback, id);
  };

```

The callback is:
```
Controller.prototype.toggleComplete = function (id, completed, silent) {
    var self = this;
    self.model.update(id, { completed: completed }, function () {
      self.view.render("elementComplete", {
        id: id,
        completed: completed,
      });
    });

    if (!silent) {
      self._filter();
    }
  };
```

#### 3.A count of all todos is returned 

```
Model.prototype.getCount = function (callback) {
    var todos = {
      active: 0,
      completed: 0,
      total: 0,
    };
    this.storage.findAll(function (data) {
      data.forEach(function (todo) {
        if (todo.completed) {
          todos.completed++;
        } else {
          todos.active++;
        }

        todos.total++;
      });
      callback(todos);
    });
  };
```
The callback is as follows: 

```
 // Updates the pieces of the page which change depending on the remaining number of todos.
  
  Controller.prototype._updateCount = function () {
    var self = this;
    self.model.getCount(function (todos) {
      self.view.render("updateElementCount", todos.active);
      self.view.render("clearCompletedButton", {
        completed: todos.completed,
        visible: todos.completed > 0,
      });

      self.view.render("toggleAll", {
        checked: todos.completed === todos.total,
      });
      self.view.render("contentBlockVisibility", { visible: todos.total > 0 });
    });
  };

```

#### 4.The completed item is cleared from the view
```

 this.$clearCompleted = qs(".clear-completed");

 View.prototype._clearCompletedButton = function (completedCount, visible) {
    this.$clearCompleted.innerHTML = this.template.clearCompletedButton(
      completedCount
    );
    this.$clearCompleted.style.display = visible ? "block" : "none";
  };

```
#### 5. An event is binded to the view and a handler function is called

```
 View.prototype.bind = function (event, handler) {
    var self = this;
(event === "itemToggle") {
      $delegate(self.$todoList, ".toggle", "click", function () {
        handler({
          id: self._itemId(this),
          completed: this.checked,
        });
}
```

The handler is : 
```
 function Controller(model, view) {
    var self = this;
    self.model = model;
    self.view = view;
self.view.bind("itemToggle", function (item) {
      self.toggleComplete(item.id, item.completed);
    });
}
```

### Marking all todos as complete 

#### 1. Toggle All checkboxes' on/off state and completeness of models.
   
```
Controller.prototype.toggleAll = function (completed) {
    var self = this;
    self.model.read({ completed: !completed }, function (data) {
      data.forEach(function (item) {
        self.toggleComplete(item.id, completed, true);
      });
    });

    self._filter();
  };
```

#### 2. Finds and returns a model in storage

```
*/
@param {string|number|object} [query] A query to match models against
 @param {function} [callback] The callback to fire after the model is found
*/

Model.prototype.read = function (query, callback) {
    var queryType = typeof query;
    callback = callback || function () {};
  

    if (queryType === "function") {
      callback = query;

      return this.storage.findAll(callback);
    } else if (queryType === "string" || queryType === "number") {
      query = parseInt(query, 10);
      this.storage.find({ id: query }, callback);
    } else {
      this.storage.find(query, callback);
    }
  };
```
The queryType in this function is an object , so ``` this.storage.find(query, callback) ``` is called.

#### 3. Finds items based on a query given as a JS object

```
@param {object} query The query to match against (i.e. {foo: 'bar'})
    @param {function} callback	 The callback to fire when the query has completed running
Store.prototype.find = function (query, callback) {
    if (!callback) {
      return;
    }

    var todos = JSON.parse(localStorage[this._dbName]).todos;
   

    callback.call(
      this,
      todos.filter(function (todo) {
        for (var q in query) {
          if (query[q] !== todo[q]) {
            return false;
          }
        }
        return true;
      })
    );
  };
```

The callback is:
 ``` 
ƒ (data) {
      data.forEach(function (item) {
        self.toggleComplete(item.id, completed, true);
        console.log(self.toggleComplete(item.id, completed, true));
      });
    } 
```
The query is an object: ``` {completed: false} ```

#### 4. The given data is saved in the database

```
*/
@param {object} updateData The data to save back into the DB
   * @param {function} callback The callback to fire after saving
   * @param {number} id An optional param to enter an ID of an item to update
*/


Store.prototype.save = function (updateData, callback, id) {
    var data = JSON.parse(localStorage[this._dbName]);
    var todos = data.todos;
    callback = callback || function () {};

    // If an ID was actually given, find the item and update each property
    if (id) {
      for (var i = 0; i < todos.length; i++) {
        if (todos[i].id === id) {
          for (var key in updateData) {
            todos[i][key] = updateData[key];
          }
          break;
        }
      }

      localStorage[this._dbName] = JSON.stringify(data);
      callback.call(this, todos);
    } else {
      // Generate an ID
      let newId = Date.now();
      // Assign an ID
      updateData.id = parseInt(newId);
      todos.push(updateData);
      localStorage[this._dbName] = JSON.stringify(data);
      callback.call(this, [updateData]);
    }
  };
```

The callback is: 
```
//  self.view = view;

ƒ () {
      self.view.render("elementComplete", {
        id: id,
        completed: completed,
      });
    }
```

#### 5. The model is updated and a callback is fired when the update is complete

```
 /**
   * Updates a model by giving it an ID, data to update, and a callback to fire when
   * the update is complete.
   
   * @param {number} id The id of the model to update
   * @param {object} data The properties to update and their new value
   * @param {function} callback The callback to fire when the update is complete.
   */
  Model.prototype.update = function (id, data, callback) {
    this.storage.save(data, callback, id);
  };
```

The callback fired in this case is: 
```
ƒ () {
      self.view.render("elementComplete", {
        id: id,
        completed: completed,
      });
    }
```

#### 6. A count of all todos is returned

```
Model.prototype.getCount = function (callback) {
    var todos = {
      active: 0,
      completed: 0,
      total: 0,
    };
  
    this.storage.findAll(function (data) {
      data.forEach(function (todo) {
        if (todo.completed) {
          todos.completed++;
        } else {
          todos.active++;
        }

        todos.total++;
      });
      callback(todos);
    });
  };

```

The callback being:
```
// self.view = view;
ƒ (todos) {
       
      self.view.render("updateElementCount", todos.active);
      self.view.render("clearCompletedButton", {
        completed: todos.completed,
        visible: todos.completed > 0,
      });

      self.view.render("toggleAll", {
        checked: todos.completed === todos.total,
      });
      self.view.render("contentBlockVisibility", { visible: todos.total > 0 });
    });
  };

```

#### 7. The view handles the event toggle all

```
  View.prototype.bind = function (event, handler) {
    var self = this;
 (event === "toggleAll") {
      $on(self.$toggleAll, "click", function () {
        handler({ completed: this.checked });
      });
}
```

and the handler is: 
```
ƒ (status) {
      self.toggleAll(status.completed);
      console.log(status.completed);
    }
```