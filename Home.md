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




On load, if we have previously loaded to-dos that haven't been completed or deleted if they have been completed we will be presented with them.
