## Defining an endpoint

Endpoints are the URLs where we use our methods; GET, POST, PUT etc.

These *can* take a **body** or a **query**. Let's define our endpoint inputs:

```ts
// * Use types instead of interfaces
type Post = {
   body: {
      productName: string
   },
   query?: {
      value?: number
   }
}
```

`query` and `query.value` are marked as optional using '?'. (Note: This is not validated by ZeroAPI)

Inside our endpoint, we import `import type { API } from 'sveltekit-zero-api'`. 
To get additional benefits from [SvelteKits generated type](https://kit.svelte.dev/docs/types#sveltejs-kit-requestevent), we can (optionally) import `RequestEvent`:

```ts
import type { API } from 'sveltekit-zero-api'
import type { RequestEvent } from './$types'

export async function POST(event: API<Post, RequestEvent>) {

} 
```

An endpoint (ex. `api.product.post`) **must** return a response.
Due to how Sveltekit Zero API works, it must be a type returned from `sveltekit-zero-api/http`. (All [generalized](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) HTTP responses are covered)

```ts
import type { API } from 'sveltekit-zero-api'
import type { RequestEvent } from './$types'
import { Ok, BadRequest, InternalError } from 'sveltekit-zero-api/http'

type Post = {
   body: {
      productName: string
   }
}

export async function POST(event: API<Post, RequestEvent>) {
   // We get our typed body:
   const { productName } = await event.request.json()

   if(ok)
      return Ok({ body: { message: 'Product posted' }})
   return BadRequest()
} 
```

## querySpread
A handy utility function is `querySpread` — it will make an object of your queries, and attempt to format into their respective types.


```ts
import type { API } from 'sveltekit-zero-api'
import type { RequestEvent } from './$types'
import { querySpread } from 'sveltekit-zero-api'

type Post = {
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

export async function POST(event: API<Post, RequestEvent>) {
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
If these queries are present, they can be accessed with or without a [deconstructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#description). The `querySpread` by default, formats the values using a [formatting determination algorithm](https://github.com/Refzlund/sveltekit-zero-api/blob/master/src/lib/querySpread.ts#L68). This does not validate the specific type, [so remember to do type checking](https://github.com/Refzlund/sveltekit-zero-api/wiki/Backend#error-handling). You can opt-out on the formatting using second parameter; `querySpread(event, false)`

### Formatting determination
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
Handling errors in backend can be typed using another utility function of SvelteKit Zero API: `err` ... yeah just err.

```ts
import type { API } from 'sveltekit-zero-api'
import type { RequestEvent } from './$types'
import { querySpread, err } from 'sveltekit-zero-api'

export async function POST(event: API<Post, RequestEvent>) {
   const { message } = await event.request.json()

   const query = querySpread(event)
   // We can't refer `const query` directly to `err.require`,
   // since if query.boink is undefined, it will not be in the object in the first place.
   const { boink, test } = query

   // We define variable for our `err.handler`
   let errorResponse = err.handler(
      // Requires these values to be present
      err.require({ boink, test, message }),

      // Requires values of object query, to have these types (via typeof)
      err.type(query, { boink: 'string', test: 'number' }),

      // (0) If a condition is failed, will result in the (1) error message:
      err.test(boink?.length > 2, { boink: 'Must be longer than 2 characters' }),

      // It matches (0) each value of each key, to the (1) Regex expression, and (2) errors if it fails:
      err.match({ message }, /Giraffe/g, 'Must include the word "Giraffe"')
   )

   if (errorResponse)
      // if `errorResponse` exists, then we can return it with a parameter of the status we'd return:
      return errorResponse('BadRequest')

   ...
```

The front-end response will be a BadRequest, with 
```ts
{
   body: {
      errors: {
         boink?: string
         message?: string
         test?: string
      },
      message?: string
   }
}
```
The error properties are optional, since they only _may_ error. If a `key` (ex. `boink`), fails multiple times, the first one will always show. `boink` will therefore show `"Required"`, before `"Must be longer than 2 characters"`.


### `err` (short for error)
#### `err.handler(...args: (Record<any,any> | null)[])`
Returns a response-function if an error (argument that is an object with 1 or more keys) is reported.<br>
If an object-argument has any keys, `err.handler` will resolve as an error occurred. If the argument is empty or null/undefined — then the handler won't resolve as an error.

**Example** `err.handler({ name: 'Name was not specified' })`, this will always result in an error.

**Returns** `(response: string, options, message: string) => ...`<br>
Options are the same, as you could provide for a normal returned function, ex. `{ body: {...}, headers: {...} }` <br>
The message will be added to the body of the response.

- `err.require(obj: Record<any, any>, errorMsg?: string)`<br>
   Takes in an object, and checks whether each item is undefined or null.  
- `err.type(obj: Record<any, any>, types: Record<keyof obj, string> | string)`<br>
   Will check each key of obj, to see if it matches the assigned type.
- `err.test(condition: any, errors: Record<any, any>)`<br>
   If condition fails, will result in the errors specificed
- `err.match(obj: Record<any, any>, RegExp | Record<keyof obj, RegExp>, errorMsg?: string)`<br>
   Tests each value of obj of a RegExpression, if it fails, it will result in the specified error.

Note: The only one that fails if undefined/null is `require` — others just ignore that key/value.







