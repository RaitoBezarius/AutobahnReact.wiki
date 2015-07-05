## Show what is possible and hide what is not possible

You don't want to rewrite a lot of UI code for slighty different users (admin & user for example).

Therefore, you write permissions, you enforce them in server-side. And you display what is possible according to those permissions.
With WAMP, authorizations are built-in.

In AutobahnReact, you have only one function.
```js
AutobahnReact.Auth.canAccess("com.auth.my.route")
.then((Ok) => {
  if (Ok) {
    console.log("It's okay, I can show it!");
  } else {
    console.log("I can't show it!");
  }
});
```
Far from a role-based access control static list, you can check if you can access to a route dynamically.

It can be handy for user controlled authorizations (a chat room for example).

#### Some more work is going on authorization
We're planning to create a component factory to help you manage role-based authorizations.

You can hope something like the following:
```jsx
<RolePolicy roleMustBe="admin">
   <DeleteButton />
</RolePolicy>
```
It would check the `currentUser` object with the `roleMustBe` attribute.