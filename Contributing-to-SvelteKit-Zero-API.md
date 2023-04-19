Get the project; `git clone https://github.com/Refzlund/sveltekit-zero-api.git`, and initialize the project using `pnpm i`

In one terminal, run the packager which watches files: `pnpm package`
In another, run `pnpm dev` to start dev server

Reference the library inside dev using `$dist`, for any testing purposes.

### Note
Unfortunately due to an issue with SvelteKit or TypeScript when the dev test references `$dist` inside `sveltekit-zero-api.d.ts` it will automatically (for some reason) be changed to `../../../dist` which will not work.

I have found that 

1. Go to `api-updater` line 140 selecting `$dist`
2. Open a global search
3. Change all references to `$abcd`
4. Close VSCode, and then open VSCode project again
5. Change all references like before from `\$abcd` to `$dist`

Fixes this issue per session.