# API Documentation: Filter Interface

The `Filter` interface is used to define filter configurations for various types of filtering options.

## Properties

- `label` (string): The label associated with the filter.

- `field` (string): The name of the field to filter.

- `type` (string):
  - Valid values:
    - `'select'`: Select filter.
    - `'select-multiple'`: Select multiple filter.
    - `'date'`: Date filter.
    - `'date-range'`: Date range filter.
    - `'string'`: String filter.
    - `'number'`: Number filter.
    - `'range'`: Range filter.
    - `'boolean'`: Boolean filter.
    - `'custom'`: Custom filter.

- `customId` (string, optional): Required if `type` is `'custom'`. Specifies the identifier for the custom filter.

- `entries` (array of Entry objects, required for `'select'` or `'select-multiple'` type): An array of entries for the filter.

- `operators` (array of AllOperators objects, optional): An array of allowed operators for the filter.

- `itemLabels` (array of two strings or `'confirmation'`, required for `'boolean'` type): Specifies labels for the boolean filter. If set to `'confirmation'`, it indicates a confirmation filter.

## Examples

### Select Filter

```typescript
{
  label: 'Category',
  field: 'category',
  type: 'select',
  entries: [
    { value: 'electronics', label: 'Electronics' },
    { value: 'clothing', label: 'Clothing' },
    // ...
  ],
  operators: ['equals', 'not-equals', 'contains'],
}
```

### Custom Filter

```typescript
{
  label: 'Custom Filter',
  field: 'customField',
  type: 'custom',
  customId: 'customFilterId',
}
```

### Boolean Filter (Confirmation)

```typescript
{
  label: 'Confirm Order',
  field: 'isConfirmed',
  type: 'boolean',
  itemLabels: 'confirmation',
}
```

### Date Range Filter

```typescript
{
  label: 'Date Range',
  field: 'dateRange',
  type: 'date-range',
}
```

The `Filter` interface allows you to define different filter configurations, making it versatile for handling various filtering scenarios in your application.