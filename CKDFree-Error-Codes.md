# CKDFree Error Codes

The API will respond with error codes when validation fails. Whenever a 400 bad request result is sent, it will contain a body following this format:

```js
[
  {
    code: string,
    message: string
  },
  ...
]
```

The available error codes are as follows:

## Framework

| Code | Message | Meaning |
| --- | --- | --- |
| F000 | *Deterimined at runtime* | Failed to read request body |
| F010 | Invalid test nonce | Occurs when nonce in TestDto is wrong |

## Health Service
### Clinical Result
| Code | Message | Meaning |
| --- | --- | --- |
| H000 | "The 'egfr' value must be a number" | --- |
| H001 | "The 'acr' value must be a number" | --- |
| H002 | "The 'bloodPressure' value must be a number" | --- |
| H003 | "The 'bloodGlucose' value must be a number" | --- |
| H004 | "The 'date' value must not be null" | --- |
| H005 | "The 'date' value must be a iso string" | --- |
| H006 | "No value provided for any result" | --- |

### Review
| Code | Message | Meaning |
| --- | --- | --- |
| H010 | 'alcoholCount' value must not be null" | --- |
| H011 | "The 'alcoholCount' value must not be null" | --- |
| H012 | "the 'alcoholType' Value is out of range" | --- |
| H013 | "The 'smokeAmount' value must not be null" | --- |
| H014 | "The 'weight' value must not be null" | --- |
| H015 | "The 'weight' value must > 0" | --- |
| H016 | "The 'weight' value must < 1000" | --- |
| H017 | "The 'diet' value must not be null" | --- |
| H018 | "The 'diet' value must be between 1 - 5" | --- |
| H019 | "The 'alcoholCount' value must not be null" | --- |
| H0110 | "The 'exerciseRoutine' value is out of range" | --- |


