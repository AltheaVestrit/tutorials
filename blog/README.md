# Blog Project - Notes

Following along with [Make a blog with Node.js, Express and MongoDB](https://www.youtube.com/playlist?list=PL4cUxeGkcC9hAJ-ARcYq_z6lDZV7kT1xD).

## Log

| Date       | Entry                                                                                                                       |
| ---------- | --------------------------------------------------------------------------------------------------------------------------- |
| 18-12-2026 | Continue at: [PART 10](https://www.youtube.com/watch?v=gR1Zlu4u58g&list=PL4cUxeGkcC9hAJ-ARcYq_z6lDZV7kT1xD&index=10) @11:20 |
| 23-11-2026 | Continue at: [PART 3](https://www.youtube.com/watch?v=MruZEGPibC4&list=PL4cUxeGkcC9hAJ-ARcYq_z6lDZV7kT1xD&index=3) @7:44    |

## EJS Layouts

Two packages are required:

- _ejs_
- _express-ejs-layouts_

### Set up EJS Layouts

```js
// app.js

// Import EJS Layouts
const expressLayout = require("express-ejs-layouts");

// Define Templating Engine
app.use(expressLayout);
app.set("layout", "./layouts/main"); // Set custom default layout to /views/layouts/main.ejs
app.set("view engine", "ejs"); // Set view engine to EJS
```

By default, Express sets the default views folder to `<project root>/views`, so it's not necessary to explicitly define this folder.

### Define default Layout

```html
<!-- views > layouts > main.ejs -->

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>

  <body>
    <%- body %>
    <!-- This is where the View content is inserted -->
  </body>
</html>
```

### Define a View

The Express-EJS-Layouts package will take this view and use the default layout (defined above) to render the page.

```html
<!-- views > index.ejs -->

<h1>Home</h1>
```

### Render View using default Layout

Render `/views/index.ejs` view using `/views/layouts/main.ejs` as layout.

```js
// server > routes > mainRouter.js

router.get("", (req, res) => {
  res.render("index"); // Renders view: /views/index.ejs
});
```

To set a custom layout for a single render, pass the custum layout as a local variable called `layout`:

```js
// server > routes > adminRouter.js

// ...
res.render("admin/login", { layout: "../views/layouts/admin" }); // Renders view: views/admin/login.ejs; Uses layout: /views/layouts/admin.ejs
// ...
```

## Accessing Form Data

Two types of middleware need to be added to `app.js` to parse incoming request bodies:

- `express.urlencoded({ extended: true })` to parse bodies with the `application/x-ww-form-urlencoded` content type (e.g. `title=Hello&author=Sam`), commonly sent by HTML forms. `extended: true` also supports nested objects and arrays using bracket notation.
- `express.json()` to parse bodies with the `application/json` content type (e.g. `{"title":"Hello"}`).

```js
// app.js

app.use(express.urlencoded({ extended: true }));
app.use(express.json());
```

The resulting data is made available through `req.body`.

## Session Cookies

Session cookies work by temporarily storing a unique identifier in your browser. When you visit a website, the server generates a session ID and sends it to your browser as a session cookie. This ID acts as a key, allowing the server to recognize your interactions and provide the appropriate data.

More information: [session middleware · Express.js](https://expressjs.com/en/resources/middleware/session/).

Two packages are required:

- _express-session_
- A session store package, like _connect-mongo_ (see [session middleware > compatible session stores · Express.js](https://expressjs.com/en/resources/middleware/session/#compatible-session-stores))

```js
// app.js

const session = require("express-session");
const { MongoStore } = require("connect-mongo");

app.use(
  session({
    secret: "keyboard cat", // used to sign the session ID cookie
    resave: false, // usually set to false
    saveUninitialized: true, // save the session even if it is not modified
    store: MongoStore.create({
      // define where the sessions are stored
      mongoUrl: process.env.MONGODB_URI,
    }),
  }),
);
```

## Handling Authorization

Packages needed:

- _bcrypt_ for encrypting and comparing passwords
- _jsonwebtoken_ for creating a web token
- _cookie-parser_ for parsing cookies in the request body

A register and login form are rendered from `views > admin > login.ejs`. Both of them are simple forms that post the username and password entered by the user. In this application, the register form initiates a post request to `/register` and the login form to `/admin`.

After a successfull login, a web token is created and saved as a cookie. This cookie can then be used to verify authorization to restricted routes.

### Registration

On registering a new user, try to create a new user in the database with the username and the hashed password, and handle any errors that may occur (like a username that is not unique). Log all other errors.

```js
// server > routes > adminRouter.js

const bcrypt = require("bcrypt");

// ...
const hashedPassword = await bcrypt.hash(password, 10);
// ...
```

See [Error Codes - Database Manual - MongoDB Docs](https://www.mongodb.com/docs/manual/reference/error-codes/) for more error codes.

### Login

On a login attempt, check the username by comparing the plain text, and check the password with the help of _bcrypt_:

```js
// server > routes > adminRouter.js

// ...
const isPasswordValid = await bcrypt.compare(password, user.password);
// ...
```

If the credentials are valid, create a cookie that holds the user id, signed by the server so that it can be later verified:

```js
// server > routes > adminRouter.js

const jwt = require("jsonwebtoken");

// ...
const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET); // returns JWT signed by server
res.cookie("token", token, { httpOnly: true }); // send cookie containing JWT
// ...
```

### Logout

Set up a `/logout` route that clears the JWT cookie and redirects to the home page. It is important that the options of the `clearCookie` method match exactly with the options that were set when the cookie was created.

```js
// server > routes > adminRouter.js

router.get("/logout", async (req, res) => {
  res.clearCookie("token", { httpOnly: true });
  res.redirect("/");
});
```

Now simply refer to the `/logout` route on the logout link.

```html
<!-- views > partials > header_admin.ejs -->

<a href="/logout">Logout</a>
```

### Securing Routes

Add the `cookie-parser` middleware to `app.js` to parse cookies in the request body:

```js
// app.js

const cookieParser = require("cookie-parser");

//...
app.use(cookieParser());
```

Set up a middleware function that looks for a login cookie signed by the server, and only lets the user continue if the cookie is present and valid.

```js
// server > routes > adminRouter.js

const token = req.cookies.token;
//...

const decoded = jwt.verify(token, jwtSecret); // verify the token
...
```

Add this middleware to any routes that need to be restricted.

## Method Override

The `method-override` middleware enables the use of HTTP verbs such as PUT or DELETE in places where the client doesn't support it (for example when the client uses an older browser). First, import the middleware and set up the application to use it.

```js
// app.js

const methodOverride = require("method-override");

// ...
app.use(methodOverride("_method"));
```

The `"_method"` part indicates that the HTTP method will be defined using a query value. See [method-override middleware • Express.js](https://expressjs.com/en/resources/middleware/method-override/) for more information.

In an HTML form, indicate the method like this:

```html
<!-- views > admin > edit-post.ejs -->

<form action="/edit-post/<%= data._id %>?_method=PUT" method="POST">
  <!-- ... -->
</form>
```

In the routing, simply use the modern method (put, delete, etc.) as the HTTP verb:

```js
// server > routes > adminRouter.js

router.put();
```

## Passing JS functions to EJS View Engine

First create the required JS functions and export them.

```js
// server > helpers > routeHelpers.js

function isActiveRoute(route, currentRoute) {
  // ...
}

module.exports = { isActiveRoute };
```

Import them in the main `app.js` file and add them to `res.locals`, so they are available to subrouters

```js
// app.js

const { isActiveRoute } = require("./server/helpers/routeHelpers");

// ...
res.locals.isActiveRoute = isActiveRoute;
```

The function can now be passed to any ejs view.

```js
// server > routes > mainRouter.js

// ...
res.render("index", {
  locals,
  data,
  current: page,
  nextPage: hasNextPage ? nextPage : null,
  isActiveRoute: res.locals.isActiveRoute,
  currentRoute: req.path,
});
// ...
```
