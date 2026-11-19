# ExperimentResponseInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**answers** | **object** | Answers keyed by question block id; unknown ids are dropped | [default to undefined]
**path** | **string** |  | [default to undefined]
**variant** | **string** |  | [optional] [default to undefined]
**contact** | **boolean** |  | [optional] [default to undefined]
**email** | **string** | Required when contact is true and not signed in | [optional] [default to undefined]
**recaptcha** | **string** | reCAPTCHA v3 token for the experiment_response action | [default to undefined]

## Example

```typescript
import { ExperimentResponseInput } from '@hdruk/gateway-api-sdk';

const instance: ExperimentResponseInput = {
    answers,
    path,
    variant,
    contact,
    email,
    recaptcha,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
