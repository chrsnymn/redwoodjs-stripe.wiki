There are more than one way to integrate the plugin, the simplest is by using the setup script, as shown in the [Quick Start](https://github.com/chrisvdm/redwoodjs-stripe/wiki/Quick-Start) guide. The other is by manually installing the web and api side code and adding the integration points. Best for when you don't want your api/src/functions/graphql.js file overwritten, however you could just temporarily rename the file and run the setup script (much easier).

****Preflight****

- [Stripe CLI](https://github.com/stripe/stripe-cli) for webhook integration
- [Stripe API keys](https://dashboard.stripe.com/dashboard) nearby

**In terminal**

```
yarn add @redwoodjs-stripe/api
yarn add @redwoodjs-stripe/web
```

### Importing services and sdl
After installing the plugin you would need to add code to import the services and sdl. In order for your Redwoodjs app to use them they need to be imported and added to your graphQL handler. Below is just the simplest way to add them, but there a few ways depending on what your graphql.js file looks like.

_api/src/functions/graphql.js_
```js
import { stripeServices, stripeSchemas } from '@redwoodjs-stripe/api'

...

export const handler = createGraphQLHandler({
  loggerConfig: { logger, options: {} },
  directives,
  sdls: { ...sdls, ...stripeSchemas },
  services: { ...services, ...stripeServices },
  onException: () => {
    // Disconnect from your database with an unhandled exception.
    db.$disconnect()
  },
})
```

### Setting up the StripeProvider and user mapping
The plugin uses React's [context](https://beta.reactjs.org/reference/react/useContext) to keep track of Stripe customers and to manage the plugin cart. To make use of the context you would need to wrap your store's Routes in the <StripeProvider/>. The simplest way is by wrapping the children of a layout.

_web/src/layouts/MainLayout_
```js
import { StripeProvider } from '@redwoodjs-stripe/web'

...

 return (
    <StripeProvider customer={customer}>
        <Header/>
        {children}
        <Footer />
    </StripeProvider>
  )
}
```

### Usage

Once those have been set up all you would need to do would be to use the methods and hooks exported from the plugin. 

The plugin library is divided into a `web` side and an `api` side. You'd import methods from each _side_ depending on where you need them in your app ([RedwoodJS documentation](https://redwoodjs.com/docs/tutorial/chapter1/file-structure) on "sides"):

```js
// web-side
import { useStripeCheckout } from '@redwoodjs-stripe/web';

// api-side
import { createStripeCustomer } from '@redwoodjs-stripe/api';
```
You can find more information on that in the [API reference](https://github.com/chrisvdm/redwoodjs-stripe/wiki/API-Reference)