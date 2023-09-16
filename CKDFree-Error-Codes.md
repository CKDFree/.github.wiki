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
| F001 | Validation passed on an invalid body | Validation rules don't meet correct requirements |
| F010 | Invalid test nonce | Occurs when nonce in TestDto is wrong |

> [!IMPORTANT]  
> The use of [Semifinals/Framework](https://github.com/Semifinals/Framework) is deprecated in favour of interacting directly with the Azure Functions SDK. These errors will no longer occur once all microservices are refactored. 

## Identity Service

| Code | Message |
| --- | --- |
| I0 | The 'password' must be between 8 and 64 characters long |
| I1 | The 'password' must contain a capital letter |
| I2 | The 'password' must contain a lower case letter |
| I3 | The 'password' must contain a special character |
| I4 | The 'password' must contain a number |
| I5 | The 'password' is required |
| I6 | The 'email' must be a valid email address |
| I7 | The 'email' is required |
| I8 | The 'grant_type' must be 'refresh_token' |
| I9 | The 'token_type_hint' only supports 'refresh_token' |
| I10 | The 'refresh_token' is required |
| I11 | The 'code' is required |
| I12 | The 'newPassword' must be between 8 and 64 characters long |
| I13 | The 'newPassword' must contain a capital letter |
| I14 | The 'newPassword' must contain a lower case letter |
| I15 | The 'newPassword' must contain a special character |
| I16 | The 'newPassword' must contain a number |
| I17 | The 'newPassword' is required |
| I18 | The 'flag' route value is invalid |
| I19 | The 'delete' bitfield must contain some items |

## Health Service
### Clinical Result
| Code | Message |
| --- | --- |
| H000 | The 'egfr' value must be a number" |
| H001 | The 'acr' value must be a number |
| H002 | The 'bloodPressure' value must be a number |
| H003 | The 'bloodGlucose' value must be a number |
| H004 | The 'date' value must be a ISO8601 string |
| H005 | No value provided for any result |

### Review
| Code | Message |
| --- | --- |
| H010 | The 'alcoholCount' value must not be null |
| H011 | the 'alcoholType' Value is out of range |
| H012 | The 'smokeAmount' value must not be null |
| H013 | The 'weight' value must be between 1 - 1000|
| H014 | The 'diet' value must be between 1 - 5 |
| H015 | The 'exerciseRoutine' value is out of range |

### Streak
| H020 | The 'TimezoneOffset' value must not be null |

## User Service
| Code | Message |
| --- | --- |
| U0 | The 'firstName' must be between 1 - 64 |
| U1 | The 'lastName' must be between 1 - 64 |
| U2 | The 'dateOfBirth' must be a ISO8601 string |
| U3 | The 'sex' is out of range |
| U4 | The 'ethnicity' is out of range |
| U5 | The 'height' must be between 1 and 300 |
| U6 | The 'diet' must be between 1 and 5 |
| U7 | The 'exerciseRoutine' is out of range |
| U8 | The 'alcoholAmount' must be greater than 0 |
| U9 | The 'alcoholPreference' is out of range |
| U10 | hasKidneyDisease must be True or false |
| U11 | hasFamilyHistoryOfKD must be True or false |
| U12 | hasDiabetes must be True or false |
| U13 | hasCardiovascularDisease must be True or false |
| U14 | isAlcoholic must be True or false |
| U15 | isSmoker must be True or false |
| U16 | hasHighBloodPressure must be True or false |
| U17 | The 'weight' must be between 1 and 1000 |
| U18 | The 'KidneyDiseaseType' is out of range |
| U19 | The 'CardiovascularDiseaseType' is out of range |
