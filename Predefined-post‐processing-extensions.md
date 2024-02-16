
# Predefined post-processing extensions

Base64.ai enhances data extraction simplicity for a better user experience with predefined functions.


## addLabelToSignatures( options )
Adds a label to detected signatures.
### Parameters

```json
{
  "options": {
    "type": "object",
    "values": {
      "directions": {
        "type": "array",
        "default": [
          "left",
          "bottom",
          "top",
          "right"
        ]
      }
    }
  }
}
```

### Example

```javascript
[
  "addLabelToSignatures",
  {
    "directions": [
      "left",
      "top"
    ]
  }
]
```



## addBooleanType(  )
Adds a boolean type to field.

### Example

```javascript
[
  "addBooleanType"
]
```



## addVinIfExists( options )
Adds a Vehicle Identification Number (VIN) if it exists in the document.
### Parameters

```json
{
  "options": {
    "type": "object",
    "values": {
      "separateVin": {
        "type": "boolean",
        "default": false
      }
    }
  }
}
```

### Example

```javascript
[
  "addVinIfExists",
  {
    "separateVin": false
  }
]
```



## askQuestions( shouldOverride, questions )
Prompts the user with a set of questions and collects responses.
### Parameters

```json
{
  "shouldOverride": {
    "type": "boolean",
    "default": false
  },
  "questions": {
    "type": "object",
    "default": {}
  }
}
```

### Example

```javascript
[
  "askQuestions",
  false,
  {
    "Color": "What is the color?",
    "Expiration date": "What is the expiration date?"
  }
]
```



## cleanupQuestionFieldsIfEmpty(  )
Removes empty fields from a set of questions.

### Example

```javascript
[
  "cleanupQuestionFieldsIfEmpty"
]
```



## deleteForms(  )
Deletes specified forms from features.

### Example

```javascript
[
  "deleteForms"
]
```



## deleteTables(  )
Deletes specified tables from features.

### Example

```javascript
[
  "deleteTables"
]
```



## getHighestScoredSignature(  )
Retrieves the highest scored signature from a set of signatures.

### Example

```javascript
[
  "getHighestScoredSignature"
]
```



## matchNationalIDNumbersWithNamedEntities( labelKey )
Matches National ID numbers with named entities for identification purposes.
### Parameters

```json
{
  "labelKey": {
    "type": "string",
    "default": "Item"
  }
}
```

### Example

```javascript
[
  "matchNationalIDNumbersWithNamedEntities",
  "Debtor"
]
```



## officialDocumentGetAddress(  )
Retrieves the address information from an official document.

### Example

```javascript
[
  "officialDocumentGetAddress"
]
```



## officialDocumentGetDates(  )
Retrieves date-related information from an official document.

### Example

```javascript
[
  "officialDocumentGetDates"
]
```



## officialDocumentGetDocumentNumber(  )
Retrieves the document number from an official document.

### Example

```javascript
[
  "officialDocumentGetDocumentNumber"
]
```



## officialDocumentGetNationalIDs(  )
Retrieves National ID information from an official document.

### Example

```javascript
[
  "officialDocumentGetNationalIDs"
]
```



## officialDocumentGetOffice(  )
Retrieves the office information from an official document.

### Example

```javascript
[
  "officialDocumentGetOffice"
]
```



## renameKey( fromKey, toKey, toName )
Renames a field key.
### Parameters

```json
{
  "fromKey": {
    "type": "string",
    "default": "undefined",
    "optional": false
  },
  "toKey": {
    "type": "string",
    "default": "undefined",
    "optional": false
  },
  "toName": {
    "type": "string",
    "default": "undefined",
    "optional": false
  }
}
```

### Example

```javascript
[
  "renameKey",
  "fieldWillRemove",
  "fieldWillAdd",
  "Field will add"
]
```



## addCustomLabelsToTables( options )
Classify the tables and normalize the column headers.
### Parameters

```json
{
  "options": {
    "type": "object",
    "values": {
      "columnMatchThreshold": {
        "type": "number",
        "default": 1
      },
      "taxonomies": {
        "type": "array of taxonomies",
        "default": "taxonomy of assigned custom model"
      },
      "tableName": {
        "type": "string",
        "default": "",
        "optional": false
      },
      "columns": {
        "type": "array of strings",
        "default": []
      }
    }
  }
}
```

### Example

```javascript
[
  "addCustomLabelsToTables",
  {
    "columnMatchThreshold": 2,
    "taxonomies": [
      {
        "name": "Desired column header 1",
        "alternateSpelling": [
          {
            "value": "Column header text"
          },
          {
            "value": "/column\\s*header/i"
          }
        ],
        "deleteMatchedTaxonomy": true
      }
    ],
    "tableName": "Desired table name",
    "columns": [
      "Desired column header 1"
    ]
  }
]
```



## convertLabeledTablesToFields( options )
This function processes rows from a labeled table, extracting data from each row based on the labels. It then organizes this extracted data into structured fields within a 'result.fields' object. Each field in the 'result.fields' object corresponds to a column label in the table, and contains the data from that column for all processed rows.
### Parameters

```json
{
  "options": {
    "type": "object",
    "values": {
      "ignoreUnrecognizedColumns": {
        "type": "boolean",
        "default": true
      },
      "label": {
        "type": "string",
        "default": ""
      }
    }
  }
}
```

### Example

```javascript
[
  "convertLabeledTablesToFields",
  {
    "ignoreUnrecognizedColumns": false,
    "label": "Desired table name"
  }
]
```



