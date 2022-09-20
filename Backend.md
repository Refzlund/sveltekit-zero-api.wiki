## Defining an endpoint

Endpoints are the URLs where we use our methods; GET, POST, PUT etc.

These *can* take a **body** or a **query**. Let's define our endpoint inputs:

```ts
interface Post {
   body: {
      productName: string
   },
   query?: {
      value?: number
   }
}
```

`query` and `query.value` are marked as optional using '?'. (Note: This is not validated by ZeroAPI)

Inside our endpoint, we import `import type { API } from './$types'`. This type includes [SvelteKits generated type](https://kit.svelte.dev/docs/types#sveltejs-kit-requestevent). It takes our previously created interface `Post` as generic input:

```ts
import type { API } from './$types'
export async function POST(event: API<Post>) {

} 
```

An endpoint (ex. `api.product.post`) **must** return a response.
Due to how Sveltekit Zero API works, it must be a type returned from `sveltekit-zero-api/http`. (All [generalized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) HTTP responses are covered)

```ts
import type { API } from './$types'
import { Ok, BadRequest, InternalError } from 'sveltekit-zero-api/http'

interface Post {
   body: {
      productName: string
   }
}

export async function POST(event: API<Post>) {
   // We get our typed body:
   const { productName } = await event.request.json()

   if(ok)
      return Ok({ body: { message: 'Product posted' }})
   return BadRequest()
} 
```

## querySpread
A handy utility type is `querySpread` — it will make an object of your queries, and attempt to format into their respective types.


```ts
import type { API } from './$types'
import { querySpread } from 'sveltekit-zero-api'

interface Post {
   query: {
      age: number
      name: string
      permitted: boolean
      parents: {
         mother: name
         father: name
      }
   }
}

export async function POST(event: API<Post>) {
   // We get our typed body:
   const { 
      age,
      name,
      permitted,
      parents: {
         mother = "Not provided.", // Default value, if value is undefined
         father = "Not provided."
      } = {} // Default value of 'parents'
   } = querySpread(event)
   ...
} 
```
If these queries are present, they can be accessed with or without a [deconstructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#description). The `querySpread` by default, formats the values using a formatting determination algorithm. This does not validate the specific type, so remember to do type checking. You can opt-out on the formatting using second parameter; `querySpread(event, false)`

#### Formatting determination
```ts
"abc"        => "abc"
"123.12"     => 123.12      // Only contains numbers
"$123.123"   => "$123.123"  // NaN
"123.12.12"  => "123.12.12" // NaN
"true"       => true
"TRUE"       => "TRUE"      // Booleans has to be lowercase
"false"      => false
"undefined"  => undefined
"null"       => null
"NULL"       => "NULL"      // `null` and `undefined` has to be lowercase
"{...}":     => {...}
"[...]"      => [...]
"2022-05-06T22:15:11.244Z"   => new Date("2022-05-06T22:15:11.244Z") // Only accepts ISO-date strings (i.e. `new Date().toISOString()`) 
'"2022-05-06T22:15:11.244Z"' => new Date("2022-05-06T22:15:11.244Z") // Has quotes around the ISO-string (from `new Date()`)
```



## Error Handling