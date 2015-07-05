Now, you have initialized the library, you can start using it through shortcut methods.

```js
AutobahnReact.publish('com.something');
AutobahnReact.subscribe('com.someother', _ => {});
AutobahnReact.call('com.someagain');
AutobahnReact.register('com.somenew', _ => {});
```
It is standard AutobahnJS API, you can add options, arguments and whatever it is good for you. All will be forward to the current session object.

## Connection events
There are four events in AutobahnReact:

- `onReady` - It means that the connection is established successfully.
- `onLost` - It means that the connection has been lost.
- `onUnreachable` - It means that the connection cannot be established as AutobahnJS cannot reach the endpoint address.
- `onError` - It means that something wrong happened before (authentication) or during the session (authroization, or anything that could close the connection forcefully).

```js
AutobahnReact.Connection.onReady((details) => {
  console.log("Hey, connection established!");
  informUserThatTheConnectionIsEstablished();
});
AutobahnReact.Connection.onLost((details) => {
  console.log("Hey, connection lost!");
  informUserThatTheConnectionHasBeenLost();
});
```
A good place to put this is either in a master application component like we've seen in the first page on Initialization, or you can create a `ConnectedContainer` which manages the connection lifecycle state and put an overlay or not if there is a problem.
For example:
```js
class ConnectedContainer extends React.Component {
  componentDidMount() {
    AutobahnReact.Connection.onReady((details) => {
      this.setState({connected: true, message: 'Connection is established!', fadeTime: 2500}); // 2500 ms
    });
    AutobahnReact.Connection.onLost((details) => {
      this.setState({connected: false, message: "Connection is lost, we're trying to fix asap, sorry for the inconvenience!", fadeTime: 0}); // No fading
    });
    AutobahnReact.Connection.onUnreachable((details) => {
      this.setState({connected: false, message: "Oh... It seems like that some space monkeys disabled the server, they are doing some maintenance work on it, please bear with me until it is finished!", fadeTime: 0}); // No fading
    });
  }
  
  render() {
    // FIXME: I should also display a message even if we are connected.
    var child = this.state.connected ? this.children : (<OverlayComponent message={this.state.message} fadeTime={this.state.fadeTime} />);
    return ({child});
  }
}
```

Ok, so we got pretty cool connection lifecycle management.
You can easily inform the user and take action on your application.