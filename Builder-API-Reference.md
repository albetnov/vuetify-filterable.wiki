## BuilderProps Interface
The BuilderProps interface is used to specify properties for constructing optional props for filter builders.

Properties:
- allowedOperators (Optional)
  Type: Array of Generic Type T
  Description: An optional array of allowed operators for the filter builder. Each operator should match the generic type T.
- defaultValue (Optional)
  Type: DefaultValue<T> | { opr: string, val: unkown }
  Description: An object with keys of `opr` and `val` associated to type.

## Builder Interface

- `text(field: string, label: string, options: BuilderProps & {numberOnly?: boolean})` <br />

  - Description <br />
    Create a text field-based filter. If allowedOperators are specified, the operator will be whitelisted based on the provided options. If numberOnly is enabled, the generated filter will change to a number field.

  - Parameters <br />
    - field (string): The name of the field to filter.
    - label (string): The label associated with the filter.
    - options.numberOnly (optional, boolean): Indicates whether the filter should accept numbers only.
  
  - Inherited (Options) <br />
    - allowedOperators (optional, array of strings): An array of allowed operators for the filter.
    - defaultValue (optional, object of DefaultValue): An object of default value for the filter.

- `range(field: string, label: string, options: BuilderProps)` <br />

  - Description <br />
    Create a number range-based filter. If allowedOperators are specified, the operator will be whitelisted based on the provided options.

  - Parameters <br />
    - field (string): The name of the field to filter.
    - label (string): The label associated with the filter.

  - Inherited (Options) <br />
    - allowedOperators (optional, array of strings): An array of allowed operators for the filter.
    - defaultValue (optional, object of DefaultValue): An object of default value for the filter.

- `confirmation(field: string, label: string, options: BuilderProps & {labels: [string, string]})` <br />

  - Description <br />
    Create a filter like `choice` but limited to two options referencing `true` and `false` only.

  - Parameters
    - field (string): The name of the field to filter.
    - label (string): The label associated with the filter.
    - options.labels (array of strings): An array of two labels, where the first label represents one state (`true`), and the second label represents another state (`false`).

  - Inherited (Options) <br />
    - allowedOperators (optional, array of strings): An array of allowed operators for the filter.
    - defaultValue (optional, object of DefaultValue): An object of default value for the filter.

- `date(field: string, label: string, options: BuilderProps & {isRange: boolean})` <br />

  - Description
    Create a date filter. If `isRange` is `true` then the generated date will be `date-range`.

  - Parameters
    - field (string): The name of the field to filter.
    - label (string): The label associated with the filter.
    - options.isRange (boolean): Indicates whether the date filter is a range filter.

  - Inherited (Options) <br />
    - allowedOperators (optional, array of strings): An array of allowed operators for the filter.
    - defaultValue (optional, object of DefaultValue): An object of default value for the filter.

- `choice(field: string, label: string, options: BuilderProps & {isMultiple: boolean})` <br />

  - Description
    Create a choice filter (`select`). If `isMultiple` is `true` then the select will be able to be multiple value.

  - Parameters
    - field (string): The name of the field to filter.
    - label (string): The label associated with the filter.
    - options.isMultiple (boolean): Indicates whether multiple choices can be selected in the filter.

  - Inherited (Options) <br />
    - allowedOperators (optional, array of strings): An array of allowed operators for the filter.
    - defaultValue (optional, object of DefaultValue): An object of default value for the filter.

- `custom(field: string, label: string, id: string)` <br />

  - Description
    Create a custom filter.

  - Parameters
    - field (string): The name of the field to filter.
    - label (string): The label associated with the filter.
    - id (string): The identifier for the custom filter.
    - These functions provide flexibility for creating various types of filters with specific configurations to suit your filtering needs. The parameters and options allow for customization and fine-tuning of each filter type.

## Examples

Certainly! Here are examples of how to use the Builder API functions without the `Filter` interface:

1. **Text Filter with Allowed Operators and Number-Only Option:**

```typescript
text('productName', 'Product Name', { allowedOperators: ['eq', 'contains'], numberOnly: true });
```

2. **Number Range Filter with Allowed Operators:**

```typescript
range('price', 'Price Range', { allowedOperators: ['eq', 'gt', 'lt'] });
```

3. **Confirmation Filter with Custom Labels:**

```typescript
confirmation('isConfirmed', 'Confirmation', { labels: ['Confirmed', 'Not Confirmed'] });
```

4. **Date Filter with Date Range Option:**

```typescript
date('orderDate', 'Order Date', { isRange: true });
```

5. **Choice Filter with Multiple Selection and Allowed Operators:**

```typescript
choice('category', 'Categories', {
  entries: [
    { value: 'electronics', label: 'Electronics' },
    { value: 'clothing', label: 'Clothing' },
    // ...
  ],
  allowedOperators: ['eq', 'neq'],
});
```

6. **Custom Filter:**

```typescript
custom('customField', 'Custom Filter', 'customFilterId');
```

7. **Filter with Default Value:**
```typescript
text('textField, 'Text Field', { defaultValue: { opr: 'eq', val: 'text' } })
```

These examples demonstrate how to use the Builder API functions directly to create various types of filters with specific configurations.