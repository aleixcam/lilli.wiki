
### Iteration methods

These are the currently available methods for Lilli and their syntax:

#### Select

Array of keys to be selected, the primary key will always be selected

```javascript
const { UsersTable } = require('./model/table/users')

const usersTable = new UsersTable()
const users = usersTable
    .select(['username', 'email'])
    .all()
```

#### Where

Object where key is the value name and the value is the value to search, only exact values

```javascript
const { UsersTable } = require('./model/table/users')

const usersTable = new UsersTable()
usersTable.where({ name: 'John', surname: 'Doe' })
    .where({ email: 'john@mail.com' }) // There can be as many wheres as you want
    .all()
```

#### Order

Object where key is the value name and the value order direction

```javascript
const { PostsTable } = require('./model/table/posts')

const postsTable = new PostsTable()
const posts = postsTable
    .order({ created: 'desc', title: 'asc' })
    .all()
```

#### More

```javascript
const { UsersTable } = require('./model/table/users')
const { PostsTable } = require('./model/table/posts')
const { WingsTable } = require('./model/table/wings')

const wingsTable = new WingsTable() // Instantiate the table
const wing = wingsTable.get(id) // Return value by primary key

// If no return method is called, you can continue the query
const user = usersTable.where({ active: 1 }) // You can put as many wheres as you want
    .first(['artist', 'album']) // Return the first element founded

const postsTable = new PostsTable()
const posts = postsTable
    .order({ created: 'desc', title: 'asc' }) // Object { key: 'direction' } to order query
    .group(['userId']) // Return values grouped by the specified key, many keys create groups recursively

const usersTable = new UsersTable() // You can instantiate again to do another query
const allUsers = usersTable.all() // Return all elements in the query

const usersTable = new UsersTable(allUsers) // You can start the query with a previous collection
const countUsers = usersTable.count() // Return the count of all elements in the query
```

#### Save data

```javascript
const { UsersTable } = require('./model/table/users')

// Create a new entity
const usersTable = new UsersTable()
let user = usersTable.newEntity({
    username: 'mattbellamy',
    name: 'Matthew',
    surname: 'Bellamy',
    email: 'matt@muse.mu'
}) // returns new entity

// Insert new data
user = usersTable.save(user) // returns saved entity

// Update existing entity with new data
user.username = 'rocketbabydoll'
user = usersTable.save(user)
```

#### Delete data

```javascript
const { UsersTable } = require('./model/table/users')

// Create a new entity
const usersTable = new UsersTable()
const user = usersTable.where({ username: 'rocketbabydoll' }).first()

// Delete entity
usersTable.delete(user) // returns confirmation (true = deleted)

```