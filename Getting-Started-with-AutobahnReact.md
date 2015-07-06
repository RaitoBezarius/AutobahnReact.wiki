This page will help you get started with AutobahnReact.

#### Installation
___
You can use AutobahnReact in the browser (using Browserify, Webpack or any equivalent tool), but AutobahnReact works also in Node.js (by default, but I'm not sure why someone would run this in Node.js except for server-side rendering purposes...)

To install AutobahnReact:

     npm install autobahn-react --save

Now, you're ready to use AutobahnReact!

#### Usage
___
To use AutobahnReact, you can walk through the tutorial which tries to cover at most what you can do using AutobahnReact.

#### Quick setup
___
```js
class App extends React.Component {
  componentDidMount() {
    // Callback called whenever the connection is lost
    AutobahnReact.Connection.onLost((details) => {
      console.log("Connection lost :/!");
    });
    // Callback called whenever the connection is ready
    AutobahnReact.Connection.onReady((details) => {
      console.log("Connection established!");
    });
    // This function initialize and establish an anonymous connection to the router, it returns a promise which resolve when the connection is established and reject if the connection is never established.
    AutobahnReact.browserInitialize(8000, 'ws', 'realm1');
  }
  
  render() {
 		// Render NewsFeed
  }
};

const NewsFeed = AutobahnReact.Decorators.requireSubscriptions(NewsFeedSubclass, {
  willTransitionTo(transition) {
    // You can have some information on the current session like :
    // Session ID, Auth ID, Role, ...
    if (AutobahnReact.Auth.currentUser.role !== "user") {
      transition.redirect('/login');
    }
  }
});

class NewsFeedSubclass extends React.Component {
  // The decorator above will use this function to inject into props some data by subscribing the route, the store option tells to the decorator to aggregate data.
  static observeSubscriptions() {
    return {
      news: { route: 'com.services.news.new_data', store: true }
    };
  }
  
  render() {
    // Do something with this.props.data.news
  }
};
```