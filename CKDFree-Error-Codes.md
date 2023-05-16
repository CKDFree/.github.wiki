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
| F000 | Deterimined at runtime | Failed to read request body |
| F010 | Invalid test nonce | Occurs when nonce in TestDto is wrong |