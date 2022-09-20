### Requirements
- TypeScript in your SvelteKit project

### Install

1. Add to project: `npm i sveltekit-zero-api -D`
2. Add watchAPI at the top of `svelte.config.js`:
   ```ts
	import { watchAPI } from 'sveltekit-zero-api'
	if (process.env.NODE_ENV !== 'production') {
	    watchAPI()
	}
   ```