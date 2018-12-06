
### Iteration methods

These are the currently available methods for Lilli and their syntax:

```javascript
const { UsersTable } = require('./model/table/users')
const { PostsTable } = require('./model/table/posts')
const { WingsTable } = require('./model/table/wings')

const wingsTable = new WingsTable() // Instantiate the table
const wing = wingsTable.get(id) // Return value by primary key

const usersTable = new UsersTable()
usersTable.contains(['posts']) // Embed a related table
    .select(['username', 'email']) // Array of keys to be selected, the primary key will always be selected
    .where({ name: 'John', surname: 'Doe' }) // Object { key: 'value to search' }, only exact values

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