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

### Storage location

```javascript
[GET]
'/storage-locations'
Answer: StorageLocation[]
// Gets all storage locations for the logged in user.
```

```javascript
[POST]
'/storage-locations'
Body: StorageLocation
Answer: StorageLocation
// Creates a new storage location in the database for the logged in user and returns the newly created model.
```

```javascript
[PUT]
'/storage-locations/:id'
Body: StorageLocation
Answer: StorageLocation
// Updates an existing storage location in the database for the logged in user and returns the updated model.
```

```javascript
[DELETE]
'/storage-locations/:id'
// Deletes an existing storage location from the database for the logged in user.
```
