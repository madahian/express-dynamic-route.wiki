# Express Dynamic Routes ✨

This structure includes of three important parts:

## 1. Routes 🔗

For implementing routes you must create a `.js` file **with the name of the entity** (_table name in database_) in to the `./routes/` directory.
(e.g. `cats.js`)

Inside of this file you can define your routes with a particular structure for that entity specifically.
Let say we want to define `GET /cats/` route for getting all the cats that submitted before into our database in **cats table**. In order to do that in `cats.js` file we write these lines of code below:  
  
  
> Directory: _/routes/cats.js_

```
module.exports = [
  {
    name: "/",
    method: "get",
    auth: true,
  },
]
```
### Options: 
* `name`: The route address.  
* `method`: Shows the RESTful API methods such as `get`, `post`, `put` and `delete`.  
* `auth`: Determines that the user needs to be logged in or not in order to requesting to this route.  

This will automatically create the route and the basic GET function for us. The response would be like this:
```
{
  status: "success",
  results: 2,
  data: [
    {
      id: 1,
      breed: "Abyssinian"
    },
    {
      id: 2,
      breed: "Asian cat"
    }
  ],
}
```

***

## 2. Controllers 🎮

All the defined routes will be handled with the basic CRUD operations in a factory controller called `crudOperations`, therefore if you have a simple route you don't need to create a separate controller to handle the requests for that. By the way it is totally up to you!

For example we want to create a custom controller for login route `POST /users/login` with a custom POST function:  
* First of all you need to create a `.js` file in `./controller/helpers` directory with the entity name (_In this case it would be **users.js**_). 
Remember that the `helpers` folder is for all the customized controllers of the routes and entities.
* In that JavaScript file we write and export all the customized functions. Look at the example below:  
> Directory: /controller/helpers/users.js  
```
module.exports = {
  loginPOST: async (req, res, next) => {
    const user = await baseService.first({ tableName: "users", fields: { username: req.body.username } } );
    if (req.body.pass === user.password) {
      res.json({
        status: "success",
        message: "Hi user!"
      })
    } else {
      return next(
        new error("Wrong username or password.", 401)
      );
    }
  }
}
```
* `loginPOST` (in this case): Determines that this function is for handling the `POST /users/login` route.  
  

We will learn about `baseService` and `error` after a bit.