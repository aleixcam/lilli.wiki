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