# Vapor: a component used once in a template is not auto-imported

A reproduction for [unplugin-vue-components](https://github.com/unplugin/unplugin-vue-components) with Vue 3.6 in Vapor mode.

`src/App.vue` is compiled in Vapor mode and imports nothing:

```vue
<template>
  <UsedOnce />
  <UsedTwice />
  <UsedTwice />
</template>
```

Both components are in `src/components`, where the plugin looks for them.

## Steps

```sh
pnpm install
pnpm dev
```

Open the page.

## Expected

```
UsedOnce rendered
UsedTwice rendered
UsedTwice rendered
```

## Actual

```
UsedTwice rendered
UsedTwice rendered
```

The page holds an empty `<usedonce>` element, and the console has `[Vue warn]: Failed to resolve component: UsedOnce`.

`pnpm build` gives the same result. The bundle does not include `UsedOnce.vue`.

## Cause

`src/App.vue` after the plugin's transform:

```js
const _component_UsedTwice = __unplugin_components_0;
const n0 = _createAssetComponent("UsedOnce");
const n1 = _createComponentWithFallback(_component_UsedTwice);
const n2 = _createComponentWithFallback(_component_UsedTwice);
```

The Vapor compiler emits `_createAssetComponent("UsedOnce")` for a component used once. It emits `_resolveComponent("UsedTwice")` for a component used several times. The plugin rewrites `resolveComponent` calls only.

## Versions

| Package                 | Version     |
| ----------------------- | ----------- |
| vue                     | 3.6.0-rc.18 |
| unplugin-vue-components | 32.1.0      |
| @vitejs/plugin-vue      | 6.1.1       |
| vite                    | 8.4.1       |
| pnpm                    | 11.20.0     |
