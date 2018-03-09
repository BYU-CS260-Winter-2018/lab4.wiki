# Lab 4 Tutorial

This tutorial will walk you through Lab 4, which builds a Node server for the todo list app we built earlier.

The first thing you need to do is run:

```
npm install
```

This will install the required dependencies for Express and body-parser.

## Getting and adding items

In `server.js`, add the following code:

```
const express = require('express');
const bodyParser = require('body-parser');

const app = express();
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: false }));

app.use(express.static('public'))

let items = [];
let id = 0;

app.get('/api/items', (req, res) => {
  res.send(items);
});

app.post('/api/items', (req, res) => {
  id = id + 1;
  let item = {id:id, text:req.body.text, completed: req.body.completed};
  items.push(item);
  res.send(item);
});

app.listen(3000, () => console.log('Server listening on port 3000!'))
```

This should look familiar, since it is very similar to the activity we did to learn Node and Express. We've created two API endpoints. The first one, at `/api/items`, gets the current list of items, which starts as an empty list. The second one, uses the same URL, but the POST method, and it allows the caller to create a new item in the list. Note that we have not done error checking to be sure the required elements in the request body are present. 

Now, in `public/scripts.js`, add a function that is called when the Vue component is created:

```
  created: function() {
    this.getItems();
  },
```

This is similar to what we did with the XKCD app in Vue. When the Vue component is created, we'll fetch the list of items from the server. Create a method called `getItems` as follows:

```
    getItems: function() {
      axios.get("http://localhost:3000/api/items").then(response => {
	this.items = response.data;
	return true;
      }).catch(err => {
      });
    },
```

This uses the axios library to get the items, then store them in the `items` property.

To add items, modify the `addItems` method as follows:

```
    addItem: function() {
      axios.post("http://localhost:3000/api/items", {
	text: this.text,
	completed: false
      }).then(response => {
	this.text = "";
	this.getItems();
	return true;
      }).catch(err => {
      });
    },
```

This POSTs a new item to the server, and when it is done it fetches the list of items again so that Vue will update the DOM with the new list.

You should be able to test this functionality.

## Completing items

To support editing items (which is what we're doing when we mark one as complete), add the following method to the server:

```
app.put('/api/items/:id', (req, res) => {
  let id = parseInt(req.params.id);
  let itemsMap = items.map(item => { return item.id; });
  let index = itemsMap.indexOf(id);
  let item = items[index];
  item.completed = req.body.completed;
  item.text = req.body.text;
  res.send(item);
});
```

This uses PUT, since that is the REST style for updating an item. We're being a little verbose here, but we'll need that when we make a later modification. All we do is find the desired item in the list, then update it. We use the `params` property on the request to get the item being requested, which is sent in the URL.

On the client side, modify the `completeItem` method in `script.js` as follows:

```
    completeItem: function(item) {
      axios.put("http://localhost:3000/api/items/" + item.id, {
	text: item.text,
	completed: !item.completed,
      }).then(response => {
	return true;
      }).catch(err => {
      });
    },
```

This will use axios to update the item, sending the needed information in the body of the PUT request.

## Deleting items

To support deleting items on the server, add this method to `server.js`:

```
app.delete('/api/items/:id', (req, res) => {
  let id = parseInt(req.params.id);
  let removeIndex = items.map(item => { return item.id; }).indexOf(id);
  if (removeIndex === -1) {
    res.status(404).send("Sorry, that item doesn't exist");
    return;
  }
  items.splice(removeIndex, 1);
  res.sendStatus(200);
});
```

We first find the requested item in the list and return a 404 error if it is not present. Otherwise we remove the item and return 200.

In `script.js`, modify `deleteItem` as follows:

```
    deleteItem: function(item) {
      axios.delete("http://localhost:3000/api/items/" + item.id).then(response => {
	this.getItems();
	return true;
      }).catch(err => {
      });
    },
```

Notice how we get the list after the API call succeeds, so we Vue can update the DOM.

We also need to change `deleteCompleted`:

```
    deleteCompleted: function() {
      this.items.forEach(item => {
	if (item.completed)
	  this.deleteItem(item)
      });
    },
```

This loops through the items and sends a request to the server to delete each completed item.

## Handling drag and drop

Handling drag and drop is a little tricky. We're changing the *order* of an item in the list, not the item itself. Nevertheless, we'll use the PUT endpoint to do this. Modify this endpoint in `server.js`:

```
app.put('/api/items/:id', (req, res) => {
  let id = parseInt(req.params.id);
  let itemsMap = items.map(item => { return item.id; });
  let index = itemsMap.indexOf(id);
  let item = items[index];
  item.completed = req.body.completed;
  item.text = req.body.text;
  // handle drag and drop re-ordering
  if (req.body.orderChange) {
    let indexTarget = itemsMap.indexOf(req.body.orderTarget);
    items.splice(index,1);
    items.splice(indexTarget,0,item);
  }
  res.send(item);
});
```

The new code is where the comment is inserted. We'll expect to see a new field, `orderChange`, if the order needs to be updated. We'll also expect to see `orderTarget`, to tell us the ID of the target where this item is being placed (this is the item we dropped it onto). We'll move over some code that used to be in the client to do the splicing of the array. In fact, if you look back at the server now, you'll see all the code for modifying the array is on the server side. 

Next, we need to update `completeItem` in `script.js`:

```
    completeItem: function(item) {
      axios.put("http://localhost:3000/api/items/" + item.id, {
	text: item.text,
	completed: !item.completed,
	orderChange: false,
      }).then(response => {
	return true;
      }).catch(err => {
      });
    },
```

The only change here is to set `orderChange` to false when we send the PUT request. Then change `dropItem` as follows:

```
    dropItem: function(item) {
      axios.put("http://localhost:3000/api/items/" + this.drag.id, {
	text: this.drag.text,
	completed: this.drag.completed,
	orderChange: true,
	orderTarget: item.id
      }).then(response => {
	this.getItems();
	return true;
      }).catch(err => {
      });
    },
```

This uses axios to call PUT, just like in `completeItem`, but this time we set `orderChange` to true and include an `orderTarget`, which is the ID of the item we dropped onto.

That's it! We should have a todo list app that now uses the server to store all the data, (semi-)permanently.




