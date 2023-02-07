It is possible to import services from the package's api code to create custom services in your app.

```js
import { createStripeCustomer, stripeCustomerSearch } from 'redwoodjs-stripe/api'

export const login = async () => {
  const { email } = currentUser

  const loggedInCustomer = await stripeCustomerSearch({
    query: `email: ${email}`})
  }
```
