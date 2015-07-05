In order to use the AutobahnReact API, you need first to initialize the library in your code.

To do that, you have two ways.
```js
AutobahnReact.initialize('ws://127.0.0.1:8000/ws', 'realm');
```

Which is the first way, you specify manually the endpoint address (under a WebSocket or a WebSocket Secure transport), and you give the realm.

But if you use the first way in the browser, and then you connect yourself from another machine, you'll see that it cannot reach the WebSocket server. Logic, right?
In this case, you can use this lazy initialization:
```js
AutobahnReact.initialize('ws://127.0.0.1:8000/ws', 'realm');
```
It will figure out the host and the path from the `document.location` object.

Anyway, the initialization function returns a promise (A+ implementation) which resolve if the connection has been established or reject if there was a problem.

#### Initialization process
The initialization process set definitely the URL and the realm so that the Autobahn.Connection can reuse it whenever you need to disconnect / reconnect a connection.

Note also that once the URL and the realm set, it will try to start an anonymous connection by default so that you're ready as fast as possible to use your session!

A good place to put the initialization in React is in a master application component.
For example:
```js
class Application extends React.Component {
  componentWillMount() {
    Autobahn.browserInitialize(8000, 'ws', 'realm');
  }
  
  render() {
    return ...
  }
}
```

In the next page, we will see how to catch errors which can happen during the initialization or the connection process.