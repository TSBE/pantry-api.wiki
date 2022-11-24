### Account

```javascript
[GET]
'/accounts/me'
Answer: Account
// Gets the account for the logged in user.
```

```javascript
[PUT]
'/accounts/me'
Answer: Account
// Writes the accoount from the logged in user into the database if not yet done so and returns the account.
```

```javascript
[DELETE]
'/accounts/me'
// Deletes an existing account from the database for the logged in user.
```

### Device

```javascript
[GET]
'/devices'
Answer: Device[]
// Gets all devices for the logged in user.
```

```javascript
[POST]
'/devices'
Body: Device
Answer: Device
// Creates a new device in the database for the logged in user and returns the newly created model.
```

```javascript
[PUT]
'/devices/:id'
Body: Device
Answer: Device
// Updates an existing device in the database for the logged in user and returns the updated model.
```

```javascript
[DELETE]
'/devices/:id'
// Deletes an existing device from the database for the logged in user.
```

### Household

```javascript
[GET]
'/households/my'
Answer: Household
// Gets household for the logged in user.
```

```javascript
[POST]
'/households'
Body: Household
Answer: Household
// Creates a new household in the database for the logged in user and returns the newly created model.
```
Put is not part of the proof of concept.
```javascript
[PUT]
'/households/my'
Body: Household
Answer: Household
// Updates an existing household in the database for the logged in user and returns the updated model.
```
Delete is not part of the proof of concept.
```javascript
[DELETE]
'/households/my'
// Deletes an existing household from the database for the logged in user.
```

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

### Invitation

```javascript
[GET]
'/invitations'
Answer: Invitation[]
// Gets the invitations for the logged in user.
```

```javascript
[POST]
'/invitations'
Body: Invitation
Answer: Invitation
// Creates a new invitation in the database for the logged in user and returns the newly created model.
```

```javascript
[POST]
'/invitations/{guid}/accept'
// Accept the Invitation.
```

```javascript
[POST]
'/invitations/{guid}/decline'
// Decline the Invitation.
```

Delete is not part of the proof of concept.

```javascript
[DELETE]
'/invitations/{guid}'
// Deletes an existing invitation from the database for the logged in user.
```
