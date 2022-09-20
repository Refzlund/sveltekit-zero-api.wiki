# SvelteKit Zero API
Provides type-safety between front- and backend, but more importantly — creates a structure for ease of APIs in your project.

- Body and query is typed seemlessly in both frontend, and endpoints
- Queries are easier to use with querySpread which supports objects as query parameters
- Endpoint routes are automatically typed
- The returned content of endpoints are typed
- Supports slugged routes*
- Can be used in the page `Load` function
- You can type-define variables with endpoint responses

Inspired by [svelte-zero-api](https://github.com/ymzuiku/svelte-zero-api) by [ymzuiku](https://github.com/ymzuiku).

![Assigning variables directly](https://github.com/Refzlund/sveltekit-zero-api/blob/master/assign-var.gif)
![Intellisense with API calls](https://github.com/Refzlund/sveltekit-zero-api/blob/master/frontend-intellisense.gif)

### Contributing to SvelteKit Zero  API
Aquire [PNPM](https://pnpm.io/cli/install) — since the install script uses pnpm. 

Get the project; `git clone https://github.com/Refzlund/sveltekit-zero-api.git`, and initialize the project using `node install`

When changes are made to `src/lib`, package the project and install the package using `node pack`

Run the (SvelteKit) project using `pnpm dev`