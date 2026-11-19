# ActiveExperiment

An experiment as served to a visitor, without its targeting rules

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** |  | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**paths** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**trigger** | **object** | See Experiment.trigger | [optional] [default to undefined]
**definition** | **object** | See Experiment.definition | [optional] [default to undefined]
**variant** | **string** |  | [optional] [default to undefined]
**endsAt** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ActiveExperiment } from '@hdruk/gateway-api-sdk';

const instance: ActiveExperiment = {
    id,
    name,
    paths,
    trigger,
    definition,
    variant,
    endsAt,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
