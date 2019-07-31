Verifiers are custom functions built specifically for certain model's fields. The verifier function uses specific logic to "verify" that the field is correct. Each field is a unique case, so each function does something different. This page explains what each function does.

The verifier file is located here: `src/lib/verifiers/index.js`

### Verifier Functions

##### phone

If a web app requires that a phone number is verified, then the "phone" verifier sends a 4-digit code to the end-user. The code is embedded into a text message based on the string field `verifyMsg` provided in the schema model. The `verifyMsg` must include the string value `$CODE` somewhere in the message. The API will replace this string value with the 4-digit code that gets created in the verifier function. The instance model spec must include a `phoneCode` field as well as a `phoneVerified` field.

The front-end must support the verification logic by displaying an `input` field for the user to submit the 4-digit verification code that gets texted to them. If the user submits the correct code, then the front-end must send a `patch` request to the API with the model instance ID and the phone field passed into the request body. The API will then update this model instance by setting the `phoneVerified` field to `true`.

_Note: the `verifyMsg` is required in the schema model if the `verify` attribute is set to `true` on the `phone` field._

##### email

Most web apps will require an email field to be verified when submitting a `user` model instance to the API. This verifier uses AWS SES to send an email to the user. 

_Note: the `verifyMsg` is required in the schema model if the `verify` attribute is set to `true` on the `email` field._

##### inviteCodeUsed

The `inviteCodeUsed` field is used when an end-user invites another end-user to join the web app. They provide their generated invite code to a friend who can then submit their invite code when they sign up. This field is unique in that it will throw an error `Invite code not found` if the invite code could not be found. If an invite code isn't found, it means that the invite code was typed incorrectly or made-up. If the error occurs, we prevent the object from being stored in the database in order to ensure that the end-user has a chance to properly input the invite code.