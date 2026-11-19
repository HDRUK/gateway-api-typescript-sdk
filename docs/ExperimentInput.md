# ExperimentInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**definition** | **object** | See Experiment.definition | [default to undefined]
**targeting** | **object** | See Experiment.targeting | [default to undefined]
**trigger** | **object** | See Experiment.trigger | [default to undefined]
**starts_at** | **string** |  | [optional] [default to undefined]
**ends_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ExperimentInput } from '@hdruk/gateway-api-sdk';

const instance: ExperimentInput = {
    name,
    status,
    definition,
    targeting,
    trigger,
    starts_at,
    ends_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
