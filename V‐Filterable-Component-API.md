## `props`

### `filters`

- Type: Array of `Filter` objects
- Description: An array of filter configurations. Each filter configuration is defined using the `Filter` interface.

### `modelValue`

- Type: Array of `FilterValue` objects
- Description: An array representing the current values of the filters. Each value corresponds to a filter in the `filters` prop. The structure of `modelValue` depends on the specific usage of this component and should match the types of the associated filters in the `filters` prop.

## Example Usage

```vue
<template>
  <v-filterable filters="state.selectedFilter" v-model="state.values"></v-filterable>
</template>
```