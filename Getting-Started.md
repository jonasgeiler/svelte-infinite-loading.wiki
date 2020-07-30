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

Or, what I would recommend, with [pnpm](https://pnpm.js.org/):
```shell
$ npm i -g pnpm
$ pnpm install svelte-infinite-loading
```

## Import

Just import it as a svelte component:
```html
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