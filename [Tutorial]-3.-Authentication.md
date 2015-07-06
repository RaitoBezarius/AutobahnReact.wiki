Now, you can manage efficiently your connection, you will _most likely_ build login and register components.

I call this: the *authentication flow*.

There is currently two types of authentication that you can use through AutobahnReact (which I think is sufficient in 99% use cases).
But first, let's see how can we register user through AutobahnReact.

### Registering users
___
First, to sign up, you have to register somewhere a secured RPC call (this means that only your backend can register it, you don't want to let a user sign up others users, right?).

The route of this RPC call *MUST* be: `com.auth.signup`.

It will take a user payload containing everything needed to save and register the user in the system. YOU define what contains the user payload and YOU process what is in the user payload. So, you need to do validation on it!

For example, on the backend, you can have this:
```js
@register_rpc('com.auth.signup')
function signup_user(userPayload) {
  if (userPayload['role'] !== 'user') {
    throw new Error('Bad role!');
  }
  db.table('users').addObject(userPayload);
}
```

And finally, you can use this API on the frontend:
```js
var userPayload = {
  username: "Raito",
  password: "ihatephp",
  mail: "raitobezarius@example.com"
};

AutobahnReact.Auth.signUp(userPayload)
.then((maybe_arguments, youwouldreturn) => {
  console.log("Signed in !");
  redirectToLogin();
})
.catch((error) => {
  console.log("Oh :(", error);
  flashMessage(error);
});
```

Like you can see, it returns a promise directly from the plain session call, so you can expect to get the arguments you would return from your `signup` RPC call (and you can catch those exceptions you would also raise from your call).

### Logging in users (standard auth)
___

What I call standard authentication is when you give a username and a password and you login using those credentials.

In internal, AutobahnRaeact uses the WAMP-CRA authentication method.
It offers a lot of security mechanisms built-in and simplicity.

#### WARNING (WAMP-CRA security concerns)
Even if WAMP-CRA can give you a pretty good security, you *MUST NEVER* think that it is sufficient to spare an HTTPS certificate.

Seriously, don't trade HTTPS rock solid security assurance against magic authentication scheme.
___
Then, to log in, you just need to provide the username and password (in cleartext, hashing isn't supported yet).
```js
onLogInClicked() {
  let username = React.findDOMNode(this.refs.username).value;
  let password = React.findDOMNode(this.refs.password).value;
	AutobahnReact.Auth.logIn({username, password})
  .then((args) => {
    var sessionArgs = args[0]; // Contains a array[2] of [SessionObject, DetailsObject]
    var currentUser = args[1];
    console.log("Logged in :) ! Welcome, you're logged as " + currentUser.role);
  })
  .catch(_ => {
    console.log("The auth seems to have failed. :(");
  });
}
```
Pretty simple, right?

You'll note that there is a strange `currentUser` object in the code. Let's dive in.

### The current user object
The current user object is accessible from anywhere under this namespace: `AutobahnReact.Auth.currentUser`.

This object is *valid* as long as you're logged in.

#### Remark about anonymous connections
Pay attention while you're using anonymous connections, AutobahnReact don't considers such connection as logged in. Therefore, currentUser will be invalid.

If you need to access to information while you're anonymously connected, just access to the AutobahnJS session and get it from there.

Else, if you need to consider a constant anonymous connection in your application, you should try to build an authenticator which accepts everyone and give them *VALID* authid, based on a single magic ticket hardcoded in your code. Well, whatever.
Anyway, it is just a _suggestion_. Don't take it for best practice.
___
The current user contains the following JSON schema:
```json
{
  session_id: "The session ID randomly attributed by the router",
  id: "The authentication ID attributed by the authenticator",
  role: "The role attributed by the authenticator",
  provider: "Either dynamic or static, depending upon your router's configuration and authentication method",
  method: "WAMP-CRA, Ticket, OTP, your authentication method used to become authenticated."
}
```
You can know whenever you're logged in or not.
```js
static willTransitionTo(transition) {
  if (!Autobahn.Auth.isLogged()) {
    transition.redirect('/login');
  }
}
```
Here you have a protected component which in order to be viewed requires to be logged in.

Handy, right?

Okay, let's go for the second type of authentication in AutobahnReact.

### Token authentication (a kind of cookie)
___

Now that you have a web application which can login, and sign up users.

You want that those users can reconnect themselves to your application without landing every time on the login page, typing their password and clicking on the connect button.

Here is what the token authentication is for.

When you are logged in, you have access to the following function.
```js
AutobahnReact.Auth.create_token(arguments...)
.then(token => {
  localStorage.store("AUTH_TOKEN", token);
})
.catch(_ => {
  console.log("Failed to create the auth token :(");
});
```

#### Backend support required
You need to implement the route: `com.auth.create_token` which can take as many arguments as you want, only kwargs are impossible, but args are unlimited!

Furthermore, you'll have access to the details object which contains a caller (disclose_me option).
It is the caller ID (a.k.a session ID), you can use it to identify the user and craft the good token.
___

After that, imagine someday, your user wants to reconnect itself, you could do something like:
```js
static willTransitionTo(transition) {
  if (!Autobahn.Auth.isLogged() && !localStorage.contains("AUTH_TOKEN")) {
    transition.redirect('/login');
  } else if (!Autobahn.Auth.isLogged() && localStorage.contains("AUTH_TOKEN")) {
    Autobahn.Auth.become(localStorage.get("AUTH_TOKEN"))
    .then((session, currentUser) => {
      console.log("Authenticated through token.");
    })
    .catch(_ => {
      console.log("Authentication failed.");
      transition.redirect('/login');
    });
  }
}
```
Which is even cooler than before, right?

As you can see, the become function takes a token and tries to open a session using the ticket authentication method by giving the token as the ticket.
It gives also a currentUser object when it is opened.

## OTP ?
Soon, you may be able to activate 2FA mechanism using OTP authentication scheme.
But as for now, it is only planned.