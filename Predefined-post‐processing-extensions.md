# Predefined post-processing extensions

Generated from configuration/mappings/cleanup_functions.mjs. Run `npm run docs:cleanup-functions` to update this file.

The same catalogue is available to the web UI via `GET /api/cleanup-functions`.
Each key maps to a readable name, description and ordered parameters. Parameters are required unless optional is true.
Every parameter explicitly declares optional. Parameters with format field accept an internal camelCase key or a readable field name; the UI suggests fields defined in the model.
An inputType of text overrides field suggestions for parameters that define a new field key or display name.
Defaults describe runtime behavior when omitted; examples are suggested editor values, not automatic defaults.
Object properties describe the options accepted by that parameter. Arrays describe their items; enum lists allowed choices.

Functions run in the configured order. Each call is stored as `["functionKey", ...parameters]`.
The current result is supplied automatically as the first argument and is not stored in the call.
Omit an optional trailing parameter to use its runtime behavior; do not replace an omitted array with [] unless intended.

## Configuration example

```json
[
  [
    "renameKey",
    "oldField",
    "newField",
    "New field"
  ],
  [
    "removeEmptyFields"
  ]
]
```

This list documents the selected general-purpose result functions. Other registered functions remain available to existing configurations.

## renameKey(fromKey, toKey, toName)

Rename field

Rename a field key and display name. An existing destination field is overwritten and the source field is deleted.

### Parameters

```json
[
  {
    "key": "fromKey",
    "name": "Source key",
    "type": "string",
    "optional": false,
    "format": "field",
    "example": "oldField"
  },
  {
    "key": "toKey",
    "name": "Destination key",
    "type": "string",
    "optional": false,
    "format": "field",
    "inputType": "text",
    "example": "newField"
  },
  {
    "key": "toName",
    "name": "Display name",
    "type": "string",
    "optional": false,
    "format": "field",
    "inputType": "text",
    "example": "New field"
  }
]
```

### Example

```json
[
  "renameKey",
  "oldField",
  "newField",
  "New field"
]
```

## removeField(key)

Remove field

Delete the field with the specified key.

### Parameters

```json
[
  {
    "key": "key",
    "name": "Field key",
    "type": "string",
    "optional": false,
    "format": "field",
    "example": "unwantedField"
  }
]
```

### Example

```json
[
  "removeField",
  "unwantedField"
]
```

## removeFields()

Remove all fields

Delete every extracted field by replacing result.fields with an empty object.

### Example

```json
[
  "removeFields"
]
```

## removeIfEmpty(key)

Remove field if empty

Delete the specified field when its value is falsy, including empty strings, zero and false.

### Parameters

```json
[
  {
    "key": "key",
    "name": "Field key",
    "type": "string",
    "optional": false,
    "format": "field",
    "example": "optionalField"
  }
]
```

### Example

```json
[
  "removeIfEmpty",
  "optionalField"
]
```

## removeEmptyFields(fields)

Remove empty fields

Delete fields with falsy values, including zero and false. Omit fields to check all fields; an empty array checks none.

### Parameters

```json
[
  {
    "key": "fields",
    "name": "Field keys",
    "type": "array",
    "format": "field",
    "items": {
      "type": "string",
      "minLength": 1
    },
    "optional": true,
    "example": [
      "middleName",
      "referenceNumber"
    ]
  }
]
```

### Example

```json
[
  "removeEmptyFields",
  [
    "middleName",
    "referenceNumber"
  ]
]
```

## mustHaveFields(fieldKeys)

Require fields

If any listed field is missing or has a falsy value, mark the result as unrecognized and set model confidence to zero.

### Parameters

```json
[
  {
    "key": "fieldKeys",
    "name": "Required field keys",
    "type": "array",
    "optional": false,
    "format": "field",
    "minItems": 1,
    "items": {
      "type": "string",
      "minLength": 1
    },
    "example": [
      "givenName",
      "familyName"
    ]
  }
]
```

### Example

```json
[
  "mustHaveFields",
  [
    "givenName",
    "familyName"
  ]
]
```

## addBooleanType()

Mark Yes/No fields as boolean

Set type to boolean for fields whose value is exactly Yes or No. The value itself remains a string.

### Example

```json
[
  "addBooleanType"
]
```

## runValidator(key, validator, reasons)

Validate field

Run a registered validator on an existing field and set isValid and validationReason. The validator must accept a single value; validators requiring additional arguments are not supported by this function. Reason values must be keys from VALIDATION_REASONS.

### Parameters

```json
[
  {
    "key": "key",
    "name": "Field key",
    "type": "string",
    "optional": false,
    "format": "field",
    "example": "nationalId"
  },
  {
    "key": "validator",
    "name": "Validator key",
    "type": "string",
    "optional": false,
    "example": "turkeyCitizenId"
  },
  {
    "key": "reasons",
    "name": "Validation reasons",
    "type": "object",
    "optional": false,
    "required": [
      "valid",
      "invalid"
    ],
    "properties": {
      "valid": {
        "type": "string",
        "optional": false,
        "minLength": 1,
        "description": "Existing validation reason key for a valid value."
      },
      "invalid": {
        "type": "string",
        "optional": false,
        "minLength": 1,
        "description": "Existing validation reason key for an invalid value."
      }
    },
    "example": {
      "valid": "VALID_TURKEY_CITIZEN_ID",
      "invalid": "INVALID_TURKEY_CITIZEN_ID"
    }
  }
]
```

### Example

```json
[
  "runValidator",
  "nationalId",
  "turkeyCitizenId",
  {
    "valid": "VALID_TURKEY_CITIZEN_ID",
    "invalid": "INVALID_TURKEY_CITIZEN_ID"
  }
]
```

## reorderLinesAndWords(options)

Reorder OCR lines and words

Rebuild OCR lines from word positions, updating DOM text and result.ocr. Requires a DOM.

### Parameters

```json
[
  {
    "key": "options",
    "name": "Ordering options",
    "type": "object",
    "optional": true,
    "default": {},
    "properties": {
      "threshold": {
        "type": "number",
        "exclusiveMinimum": 0,
        "default": 2.5,
        "description": "Vertical alignment divisor; use a positive number."
      }
    },
    "example": {
      "threshold": 2.5
    }
  }
]
```

### Example

```json
[
  "reorderLinesAndWords",
  {
    "threshold": 2.5
  }
]
```

## deleteForms()

Delete raw forms

Delete features.forms and features.ml.form. Extracted fields remain unchanged.

### Example

```json
[
  "deleteForms"
]
```

## convertLabeledTablesToFields(options)

Convert labeled tables to fields

Create fields for non-header rows of titled DOM tables, using the table title, row index and column header. Tables need a header row marked isHeader. Existing fields with matching generated keys are overwritten.

### Parameters

```json
[
  {
    "key": "options",
    "name": "Conversion options",
    "type": "object",
    "optional": true,
    "default": {},
    "properties": {
      "title": {
        "type": "string",
        "default": "",
        "description": "Exact table title; empty means all titled tables. The legacy label option is also accepted."
      },
      "ignoreUnrecognizedColumns": {
        "type": "boolean",
        "default": true,
        "description": "Skip columns whose header has no ocrText."
      },
      "mustHaveColumns": {
        "type": "array",
        "items": {
          "type": "string"
        },
        "default": [],
        "description": "Skip a row if any named column is absent or has empty text."
      }
    },
    "example": {
      "title": "Items",
      "ignoreUnrecognizedColumns": false,
      "mustHaveColumns": [
        "Description"
      ]
    }
  }
]
```

### Example

```json
[
  "convertLabeledTablesToFields",
  {
    "title": "Items",
    "ignoreUnrecognizedColumns": false,
    "mustHaveColumns": [
      "Description"
    ]
  }
]
```

## deleteTables()

Delete tables

Delete features.tables and the tables on each DOM page. Extracted fields remain unchanged.

### Example

```json
[
  "deleteTables"
]
```

## restoreTurkishCharacters(fieldNames, dictionaryName)

Restore Turkish characters

Restore Turkish characters in selected string fields using the chosen dictionary. Values are converted to Turkish uppercase. Changed spellings are marked invalid for review. A single field name string is also accepted by the runtime.

### Parameters

```json
[
  {
    "key": "fieldNames",
    "name": "Field names",
    "type": [
      "string",
      "array"
    ],
    "optional": false,
    "format": "field",
    "minItems": 1,
    "items": {
      "type": "string",
      "minLength": 1
    },
    "example": [
      "givenName",
      "familyName"
    ]
  },
  {
    "key": "dictionaryName",
    "name": "Dictionary",
    "type": "string",
    "optional": false,
    "enum": [
      "turkish-cities",
      "turkish-names"
    ],
    "example": "turkish-names"
  }
]
```

### Example

```json
[
  "restoreTurkishCharacters",
  [
    "givenName",
    "familyName"
  ],
  "turkish-names"
]
```

## convertDatesToIso()

Convert date fields to ISO

Convert fields whose key contains date to YYYY-MM-DD, accepting MM/DD/YYYY and YYYY-MM-DD. Fields that already have ocrText are skipped; converted fields retain the original text and receive type date.

### Example

```json
[
  "convertDatesToIso"
]
```

## clearTrailingDollarSign()

Remove leading dollar signs

Remove leading dollar signs and spaces from every field value. Despite the function key, this removes leading characters, not trailing ones. Field values must be strings or falsy values.

### Example

```json
[
  "clearTrailingDollarSign"
]
```
