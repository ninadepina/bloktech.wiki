The application is made in a local environment. To also make it accessible for other people I used a hosting service. We were able to choose between [Heroku](https://www.heroku.com) and [DigitalOcean](https://www.digitalocean.com). It quickly became clear that for people with no experience around hosting services (a.k.a. me), Heroku would be the easiest to use.

Here are some things that helped me set up the connection with Heroku:
- Creating a procfile, and adding the code below
```
web:node index.js
```

- Changing the port
```javascript
const PORT = process.env.PORT || 3000;
```

- Running on node instead of nodemon
```json
"scripts": {
    "start": "node index.js"
  }
```

- When also using a database, add this to Heroku
![Database Connection Heroku](https://user-images.githubusercontent.com/89778503/162616650-ed164d9c-2587-40e4-af29-88b3d87a7da6.png)

Other things in your `.env` file also need to be added here, e.g. `SESSION_SECRET`.

---

My application on Heroku: https://pawfinder-tech.herokuapp.com/