*A Redwood/Stripe integration made easy!*

The aim of this plugin is to allow users to create a commerce site with minimal configuration. After running the setup command users will have a demo storefront generated into their app which uses a simple cart machine for cart items and uses Stripe Checkout to checkout. The demo store can either be customised by the user or used as documentation for building their own storefront.

**Main features:**

- Stripe Checkout via `useStripeCheckout()` hook
- Subscription support via `useStripeCustomerPortal()` hook
- Persistent cart functionality via `useStripeCart()` hook
- User mapping via `<StripeProvider/>`
- Setup script to build a working demo `npx @redwoodjs-stripe/cli setup`
- Schemas and services are imported from plugin. Barely any boilerplate needed

There's an (example store)[https://github.com/redwoodjs/example-store-stripe] that is bit more realistic in its application of the plugin if you need a slightly more complicated example. 

**Limitations**

<a name='limitations'></a>Majority of these will be fixed in upcoming releases.
- Setup script will overwrite `api/src/functions/graphql.js`. This file is used to import the services and sdl from the plugin. If you have made changes to your file after creating your Redwoodjs app then you can either import the services and schemas manually and not run the setup script or rename your file temporarily then run the setup script.
```js
import { stripeServices, stripeSchemas } from '@redwoodjs-stripe/api'
```
- There's currently no Typescript support
- There's no integration tests

🚀 Built with help from the awesome people at [Redwood](https://redwoodjs.com/) and [Stripe](https://stripe.com/) 🚀

### Resources
- [Quick Start](#quick-start)
- [Installation](#installation)
- [API Reference]()
- [Wiki]()
- [Example Store](https://github.com/redwoodjs/example-store-stripe)
- [Contributing]()
- [Useful Links](#links)

### Where to next? 
Go over to the Quick Start guide to start playing around





------------------------




## Current Features

<a name="features"></a>

- Subscription payments with Stripe Checkout
  - Customer Portal creation
- Once-off payments with Stripe Checkout
- Webhook handling
- LoFi Cart
- Demo store as in-app API reference

## Current progress

<a name="current-progress"></a>You can take a look at the [Roadmap](https://github.com/chrisvdm/redwoodjs-stripe/issues/1) for this project for more details and a rough timeline. For a quick status update look below.

**STATUS:** Release Candidate!!!

**ETA** August 2022 🤞

## How you can help

<a name="contribution"></a>

- Try out this release and give [feedback](https://github.com/chrisvdm/redwoodjs-stripe/discussions/60)
- Help maintain the [Redwoodjs-stripe-example-store repo](https://github.com/redwoodjs/example-store)
- Send good vibes :)

## Useful Links

<a name="links"></a>

- [Stripe + Redwood Integration package discusson](https://community.redwoodjs.com/t/stripe-redwood-integration-package/2226) in the Redwood forum
- [Stripe + Redwood Integration Proof of Concept Repo](https://github.com/redwoodjs/payments) (work in progress)
- [Stripe + Redwood example store](https://github.com/redwoodjs/example-store) using Redwood and Stripe (open to contributors)
- [Roadmap](https://github.com/chrisvdm/redwoodjs-stripe/issues/1)
- [Sandbox](https://github.com/chrisvdm/test-app) a sandbox app for testing plugin integration before putting in the example store


## Thank you

<a name="thank-you"></a>

The teams from [Stripe](https://stripe.com/) and [RedwoodJS](https://redwoodjs.com/) who have supported this project from day one.

Everybody else who contributed in code, pep talks and every other way!

