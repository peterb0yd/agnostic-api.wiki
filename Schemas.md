The schema determines the model structure. The schema does not follow a standard schema syntax, it is an internal syntax that is strictly required for this API to function properly.

### Schema Config Example
```js 
exports.FIELD_TYPES = {
    STRING: 'string',
    MODEL: 'model',
    NUMBER: 'number',
    BOOLEAN: 'boolean',
    ARRAY: 'array',
    OBJECT: 'object',
    GEO: 'geo'
};

exports.RELATIONSHIPS = {
    HAS_MANY: 'hasMany',
    OF_MANY: 'ofMany',
    HAS_ONE: 'hasOne',
    BELONGS_TO: 'belongsTo'
}

exports.EXPIRATION_VALUES = {
    DAYS: 'DAYS',
    HOURS: 'HOURS',
    MINUTES: 'MINUTES',
    SECONDS: 'SECONDS'
} 

exports.ROUTES = {
    POST: 'POST',
    GET: 'GET',
    PATCH: 'PATCH',
    PUT: 'PUT',
    DELETE: 'DELETE'
};

exports.SCHEMAS = {
    FIRSTAPP: "schemas/firstapp.js",
    SECONDAPP: "schemas/secondapp.js",
};
```

The schema config file is used to document which verification fields and generator fields are supported and map the web app client domain names to their specific model spec files. 

A verification field relies on built-in API logic to verify that the end-user can use this value in their resource, i.e. a phone number or email address. These functions are located in the `src/lib/verifiers/index.js` file.

A generator field also relies on built-in API logic. It is used to generate the value for this particular field before storing it in the database. These functions are located in the `src/lib/generators/index.js` file.

### Model Spec Example
```js
{
  users: {
    authRoutes: [GET, PATCH, DELETE],
    createAuth: "POST",
    fields: {
      phoneNumber: {
        type: STRING,  
        required: true,
        index: true,     
        verify: [ POST ], 
        unique: true,
        msg: "Your secret code is: $CODE" 
      },
      organizationId: {
        type: MODEL,
        verify: [ PATCH ]
    }
  }
}
```

# Documentation

### Model Name

The model name _must_ be plural, contain only letters and be lowercase. `users`, `reports`, and `addresses` are acceptable field names. This is because each request for these models will be plural. i.e. `app.com/users`, `app.com/reports/:id`, `app.com/addresses`.

### Authenticated Routes (optional)

The `authRoutes` field must be an array specifying the names of routes for this model that require authentication. The only values allowed are: 
  + "GET"
  + "POST"
  + "PATCH"
  + "PUT" 
  + "DELETE"

*Important - The route names must be uppercase and properly spelled or they will not work!*

### Create Authentication (optional)

This is an experimental attribute that instructs the API to generate an authentication token and set it in the Auth header for a particular route for the instance model. It can only be generated on one route. It is then used by the API to validate authentication for any routes specified in the `authRoutes` attribute. If the token is not found or valid, the `authRoutes` will return an error. 

### Persistence

The `persistent` field is a boolean attribute that tells the API that this instance will be stored in the database. It is best-practice to include this field for ALL instance models to avoid confusion. Possible values are `true` and `false`. 

### Field Names

The field name _must_ be camel-case. The order of the field names is important. Typically, fields that require verification, are not generated, or are unique should be at the beginning of the fields object. The back-end will examine the fields in the order that they are written in the spec.

### Field Attributes

| Name | Required | Values | Description | Default |
| :--- | :------- | :----- | :---------- | :------ |
| type | yes | "string", "model", "boolean", "number", "array", "object", "geo" | The type of data structure for this field. Should be lowercase. The API will ensure the 'type' is correct before storing in the instance database | "string" |  
| required | no | true/false | Indicates if this field is mandatory for each model instance. *Note: if "generated" is set to `true`, "required" cannot be `true`* | undefined |
| unique | no | true/false | If true, the back-end will ensure that another instance has not been created with this field | undefined |
| index | no | true/false | Indicates if this field should be used as an index when stored in the database | undefined ("true" if MODEL type) |
| deepIndex | no | true/false | Indicates if this field should have a secondary index for each unique value | undefined |
| relationship | no | "ofMany", "hasMany", or "hasOne" | The type of relationship | undefined |
| relatedBy | no | Array of shared fields | The fields that create this relationship | undefined |   
| public | no | true/false | Indicates if this field will be returned to the front-end when retrieved inside a GET request | undefined |
| generate | no | Array with "POST", "PATCH" or both | Instructs the back-end to generate this field using custom logic. There must be an associated 'generator' function inside the `/generators/index.js` file. *Note: if "generated" is set to `true`, "required" cannot be `true`* | undefined |
| verify | no | Array with "POST", "PATCH" or both | Instructs the back-end to verify this field using custom-logic. There must be an associated 'verifier' function inside the `/verifiers/index.js` file. | undefined |
| verifyMsg | no | A string with `$CODE` inside of it | Used only for the verification message. Mandatory for certain fields. The `$CODE` word gets replaced with the verification code. | undefined | 
| expires | no | see #expires | The specified amount of time until this key expires in the database | undefined |
| beforeSave | no | function (value is the parameter) | Accepts one parameter (value) and must return the value in a different state | undefined |