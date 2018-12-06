### Linking tables together

All you need to set up a relationship between tables:

```javascript
const { Table } = require('lilli')

class UsersTable extends Table {
    constructor() {
        super('users')

        // Change the Primary Key
        this.setPrimaryKey('email')

        // A user has one profile
        this.hasOne('profile', {
            foreignKey: 'userId' // foreign key in ProfilesTable
        })

        // A user can have many posts
        this.hasMany('posts', {
            foreignKey: 'userId' // foreign key in PostsTable
        })

        // Many users belong to a wing
        this.belongsTo('wings', {
            foreignKey: 'wingId' // foreign key in UsersTable
        })

        // Users belong to many groups (not implemented)
        this.belongsToMany('groups', {
            foreignKey: 'groupIds' // array of foreign keys in UsersTable
        })
    }
}

module.exports = UsersTable
```

### Methods

Embed a related table

```javascript
const usersTable = new UsersTable()
const users = usersTable
    .contains(['posts'])
    .all()
```