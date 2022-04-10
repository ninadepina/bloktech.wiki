Part of the assignment was using a database to send and get data from. We had to use [MongoDB](https://www.mongodb.com) for this. 

For my database structure I created a `User.js` file containing the following pieces of code:
```javascript
const mongoose = require('mongoose')

// init the user object
const userSchema = new mongoose.Schema({
    name: String,
    email: String,
    password: String,
    confirm_password: String,
    namePet: String,
    birthday: Date,
    breed: String
})

const User = mongoose.model('User', userSchema)
module.exports = User
```

The actual connection with the database happens in my `db.js` file:
```javascript
const mongoose = require('mongoose');

const connectDB = () => {
    try {
        mongoose.connect(process.env.DB_URI, {
            useNewUrlParser: true,
            useUnifiedTopology: true
        });
        console.log('connection success');
    } catch (err) {
        throw err;
    }
}

module.exports = connectDB;
```
In my `.env` file `process.env.DB_URI`(database URI) is declared.