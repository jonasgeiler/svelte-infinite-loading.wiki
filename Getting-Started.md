## Installation

> If you're using this component in a Sapper application, make sure to install the package to `devDependencies`!  
> [More Details](https://github.com/sveltejs/sapper-template#using-external-components)

With npm:
```shell
$ npm install svelte-infinite-loading
```

With yarn:
```shell
$ yarn add svelte-infinite-loading
```

With [pnpm](https://pnpm.js.org/) (recommended):
```shell
$ npm i -g pnpm
$ pnpm install svelte-infinite-loading
```

From CDN (via [unpkg](https://unpkg.com/)):
```html
<!-- UMD -->
<script src="https://unpkg.com/svelte-infinite-loading@^1/dist/svelte-infinite-loading.js"></script>

<!-- ES Module -->
<script src="https://unpkg.com/svelte-infinite-loading@^1/dist/svelte-infinite-loading.mjs"></script>
```

## Import

Just import it as a svelte component:
```svelte
<script>
  import InfiniteLoading from 'svelte-infinite-loading';
</script>

<div>
  {#each list as item}
    <!-- List Items -->
  {/each}
  
  <InfiniteLoading />
</div>
```