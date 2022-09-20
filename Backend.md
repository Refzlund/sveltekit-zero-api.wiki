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

`query` and `query.value` are marked as optional using '?'. (Note: This is not validated by ZeroAPI, in the function)

Inside our endpoint, we import `import type { API } from './$types'`. This type includes [SvelteKits generated type](https://kit.svelte.dev/docs/types#sveltejs-kit-requestevent). It takes our previously created interface `Post` as generic input:

```ts
import type { API } from './$types'
export async function POST(event: API<Post>) => {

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

export const post = async (event: API<Post>) => {
   // We get our typed body:
   const { productName } = await event.request.json()

   if(ok)
      return Ok({ body: { message: 'Product posted' }})
   return BadRequest()
} 
```