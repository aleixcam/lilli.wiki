#### All

Return all elements in the query as an array of objects

```javascript
const { UsersTable } = require('./model/table/users')

const usersTable = new UsersTable()
const allUsers = usersTable.all()
```

#### First

Return the first entity founded as an object

```javascript
const { UsersTable } = require('./model/table/users')

const usersTable = new UsersTable()
const user = usersTable
    .where({ active: true })
    .first() // Return the first element founded
```

#### Get

Retrieve an entity by its primary key

```javascript
const { UsersTable } = require('./model/table/users')

const usersTable = new UsersTable()
const user = usersTable.get(id)
```

#### Count

Return the count of all entities in the query

```javascript
const { UsersTable } = require('./model/table/users')


const usersTable = new UsersTable()
const countUsers = usersTable.count()
```

#### Group

Return entities grouped by the specified key, many keys create groups recursively

```javascript
const { PostsTable } = require('./model/table/posts')

const postsTable = new PostsTable()
const posts = postsTable.group(['userId'])
```