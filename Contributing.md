So contributors are welcome! Grab a ticket and go for it or create a ticket and open a PR. If more information is needed just leave a comment and we will get to you asap :)


## Guidelines for contributing

It's still a bit wild-westy but there are few rules:
1. Comment your code 
2. Prefix your branches with either `feat/`, `bug/` or `improv/`, depending on the type of work. This helps triage PRs.
3. When creating a PR, reference the ticket number in the description so that everyone knows what problem your PR is solving.

## Development workflow

To make contributing easier, there's a script you can use. Of course you are more than welcome to do whatever.
1. Create a redwood app and install the `@redwoodjs-stripe` packages. This will scaffold out the demo-store and give you a place to start from:

  ```
  yarn create redwood-app my-store
cd my-store
yarn install
npx @redwoodjs-stripe/cli@latest setup
  ```

2. Clone or fork the redwoodjs-stripe repo and run the sync script from inside `/redwoodjs-stripe`. The script needs the relative path to your testing app. This script syncs up your `@redwoodjs-stripe` packages in your app's node modules and watches for changes in the repo:
```
yarn sync ../my-store
```
3. Run app using a modified version of `yarn rw dev`. This modification rebuilds your app when it detects a change in the app's node-modules:
```
RWJS_WATCH_NODE_MODULES=1 yarn rw dev
```

