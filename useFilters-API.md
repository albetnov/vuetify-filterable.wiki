# `useFilters` Function API Documentation

## Description

The `useFilters` function is used to manage and interact with a set of filters in a Vuetify Filterable (`v-filterable`). It provides methods and state variables for manipulating and querying filters and their values.

## Parameters

- `filters` (Array of `Filter` objects): An array of filter configurations. Each filter configuration is defined using the `Filter` interface.

## Returns

An object with the following properties and methods:

### `state` (Object)

- `selectedFilter` (Array of objects): An array of selected filter configurations. Each configuration includes properties such as label, field, type, customId (if applicable), entries, operators, and itemLabels.
- `filters` (Array of objects): An array of all available filter configurations, including those that are not selected.
- `values` (Array of objects): An array of values corresponding to the selected filters.

### `appendFilter` (Function)

- Parameters:
  - `index` (Number): The index of the filter to append.
- Description: Adds a filter to the selected filters based on the provided index.

### `removeFilter` (Function)

- Parameters:
  - `index` (Number): The index of the filter to remove.
- Description: Removes a filter from the selected filters based on the provided index.

### `toQueryString` (Function)

- Parameters:
  - `path` (String, optional): The path to include in the query string.
- Returns: A query string representation of the selected filter values.

### `toQueryObject` (Function)

- Returns: An object representation of the selected filter values, suitable for use in constructing API queries or other data manipulation.

## Example Usage

```javascript
const { state, appendFilter, removeFilter, toQueryString, toQueryObject } = useFilters(filters);
```