# OnboardingForm

The data the metadata onboarding form is generated from

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schemas** | [**Array&lt;OnboardingFormSchemasInner&gt;**](OnboardingFormSchemasInner.md) |  | [optional] [default to undefined]
**model** | **string** |  | [optional] [default to undefined]
**version** | **string** |  | [optional] [default to undefined]
**schema** | **object** | JSON Schema of the selected input schema | [optional] [default to undefined]
**defaultValues** | **object** | Team defaults in the selected schema | [optional] [default to undefined]
**metadata** | **object** | Only with dataset_id | [optional] [default to undefined]

## Example

```typescript
import { OnboardingForm } from '@hdruk/gateway-api-sdk';

const instance: OnboardingForm = {
    schemas,
    model,
    version,
    schema,
    defaultValues,
    metadata,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
