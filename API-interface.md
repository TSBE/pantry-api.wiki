### Article

```javascript
[GET]
'/articles'
Answer: Article[]
// Gets all articles for the logged in user.
```

```javascript
[POST]
'/articles'
Body: Article
Answer: Article
// Creates a new article in the database for the logged in user and returns the newly created model.
```

```javascript
[PUT]
'/articles/:id'
Body: Article
Answer: Article
// Updates an existing article in the database for the logged in user and returns the updated model.
```

```javascript
[DELETE]
'/articles/:id'
// Deletes an existing article from the database for the logged in user.
```
