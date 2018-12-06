#### Insert data

Create a new entity and insert the new data

```javascript
const { UsersTable } = require('./model/table/users')

const usersTable = new UsersTable()
let user = usersTable.newEntity({
    username: 'mattbellamy',
    name: 'Matthew',
    surname: 'Bellamy',
    email: 'matt@muse.mu'
})

user = usersTable.save(user) // returns saved entity
```

#### Update data

Update existing entity with new data

```javascript
const { UsersTable } = require('./model/table/users')

const usersTable = new UsersTable()
const user = usersTable
    .where({ username: 'mattbellamy' })
    .first()

user.username = 'rocketbabydoll'
user = usersTable.save(user) // returns updated entity
```

#### Delete data

Delete entity and its data

```javascript
const { UsersTable } = require('./model/table/users')

const usersTable = new UsersTable()
const user = usersTable
    .where({ username: 'rocketbabydoll' })
    .first()

// Delete entity
usersTable.delete(user) // returns confirmation (true = deleted)
```