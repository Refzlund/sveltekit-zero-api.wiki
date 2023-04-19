Get the project; `git clone https://github.com/Refzlund/sveltekit-zero-api.git`, and initialize the project using `pnpm i`

In one terminal, run the packager which watches files: `pnpm package`
In another, run `pnpm dev` to start dev server

Reference the library inside dev using `$dist`, for any testing purposes.

### Note
Unfortunately due to an issue with SvelteKit or TypeScript when the dev test references `$dist` inside `sveltekit-zero-api.d.ts` it will automatically (for some reason) be changed to `../../../dist` which will not work.

I have found that 

1. Open a global search
2. Change all references from `\$dist` to `$abcd`

![image](https://user-images.githubusercontent.com/21252096/233137332-2285eb6f-b0d5-4f83-997f-9c442cb1ce7c.png)

3. Close VSCode, and then open VSCode project again
4. Change all references like before from `\$abcd` to `$dist`

Fixes this issue per session.