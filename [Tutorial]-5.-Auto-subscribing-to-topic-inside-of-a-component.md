Now, you're pretty comfortable with the fundamentals of AutobahnReact.

Let's dive in common usage like whenever you have a component and you want to load data from it over time.

Most of the time, you have a WAMP component which publishes on a route your data and you want to aggregate those data.

Take the example of a chat application.
You have a `com.chat.new_message` route where your server publishes new messages.

You could write the following using AutobahnReact and React.
```js
class ChatRoom extends React.Component {
  constructor(props) {
    super(props);
    
    this.state = {
      messages: []
    };
    this.subscriptions = {};
  }
  
  componentDidMount() {
    AutobahnReact.subscribe('com.chat.new_message', (message) => {
      this.setState((prevState, curProps) => {
        prevState.messages.push(message);
        return prevState;
      });
    })
    .then((subscription) => {
      this.subscriptions.push(subscription);
    });
  }
  
  componentDidUnmount() {
    for (var index = 0 ; index < this.subscriptions.length ; index++) {
      AutobahnReact.unsubscribe(this.subscriptions[index]);
    }
  }
}
```
Wait here, this is pretty long.
Imagine you had to write that for *every* component that subscribe to topic and load data from it over time...

Fortunately, you won't. AutobahnReact has a nice decorator to help you write this kind of component.
```js
class ChatRoomSubclass extends React.Component {
  static observeSubscriptions() {
    return {
      // setting store to true means that it will aggregate data into an array instead of replacing old data by new data.
      messages: { route: 'com.chat.new_message', store: true }
    };
  }
  
  render() {
    // do something with this.props.data.messages
  }
}

const ChatRoom = AutobahnReact.Decorators.requireSubscription(ChatRoomSubclass);
```
It is terse and simple to understand (you could even use ES7 decorators directly on the class!)

#### Efficiency of this method
While it seems a good idea at first, it may have an impact on the performance of your React app.
A lot of requireSubscription decorator may be duplicates and query / store / aggregate a lot of duplicated data.
I'm thinking about using a Relay-like solution to make it smarter.