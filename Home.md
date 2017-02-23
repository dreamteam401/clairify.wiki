# Clairify
A shop comparison REST HTTP API that uses Mongo DB

## Set up:
1. Install NodeJS
2. Install MongoDB
3. Install Postman
3. Type into your terminal: ```git clone https://github.com/dreamteam401/clairify```
4. Go into the repository by typing ```cd clairify```
5. Open in your code editor
6. ```npm install``` in order to install all of the dependencies and devDependencies

## Usage:
This is a price comparison shopping application. A user can enter a certain item they are looking for and our app will return a list of stores that have the item and are sorted from cheapest to most expensive. You also have the option to add all of your items to a list and the user can have multiple lists. The user can also add new stores.

## Stores
You can open up Postman to test all of the routes

### Get all stores
Returns a list of all stores: ```GET /stores```

### Get store by ID
Returns a specific store: ```GET /stores/:id```

### Posts new store
Posts a new store: ```POST /stores```

Format = { storeName: String, description: String, brand: String, price: Currency, size: Number, unit: String }

### Example
Input:
```javascript
{ name: 'Fred Meyer', description: 'Burlingame Fred Meyer', brand: 'Alpenrose', price: '$5.00', size: 25, unit: 'ml' }
```

Output: 
```javascript
{ __v: 0,
  name: 'Fred Meyer',
  description: 'Burlingame Fred Meyer',
  brand: 'Alpenrose',
  price: 500,
  size: 25,
  unit: 'ml',
  _id: '58af51cbd739dd266506093e' }
```

### Updates store
Updates store: ```PUT /stores/:id```

### Example
Input:
```javascript
{ name: 'Walmart', description: 'Burlingame Fred Meyer', brand: 'Alpenrose', price: '$5.00', size: 25, unit: 'ml' }
```

Output: 
```javascript
{ __v: 0,
  name: 'Walmart',
  description: 'Burlingame Fred Meyer',
  brand: 'Alpenrose',
  price: 500,
  size: 25,
  unit: 'ml',
  _id: '58af51cbd739dd266506093e' }
```

### Deletes store
Deletes a store: ```DELETE /stores/:id```



## Items
You can open up Postman to test all of the routes

### Get all item
Returns all items: ```GET /items```

### Get item by ID
Returns a specific item: ```GET /items/:id```

### Posts new item
Posts a new item: ```POST /items```

Format =

### Example
Input:


Output:

### Updates item
Updates item: ```PUT /items/:id```

### Example
Input:

Output: 

### Deletes item
Deletes a store: ```DELETE /items/:id```



## Lists
You can open up Postman to test all of the routes

### Get all lists
Returns all lists: ```GET /lists```

### Get list by ID
Returns a specific list: ```GET /lists/:id```

### Posts new list
Posts a new list: ```POST /lists```

Format = 

### Example
Input:

Output:

### Updates list
Updates list: ```PUT /lists/:id```

### Example
Input:

Output: 

### Deletes list
Deletes a list: ```DELETE /lists/:id```




