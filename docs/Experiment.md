# Experiment

A feedback prompt or design review shown to targeted visitors

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** |  | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**definition** | [**ExperimentDefinition**](ExperimentDefinition.md) |  | [optional] [default to undefined]
**targeting** | [**ExperimentTargeting**](ExperimentTargeting.md) |  | [optional] [default to undefined]
**trigger** | [**ExperimentTrigger**](ExperimentTrigger.md) |  | [optional] [default to undefined]
**starts_at** | **string** |  | [optional] [default to undefined]
**ends_at** | **string** |  | [optional] [default to undefined]
**created_by** | **number** |  | [optional] [default to undefined]
**responses_count** | **number** |  | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]
**updated_at** | **string** |  | [optional] [default to undefined]
**deleted_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { Experiment } from '@hdruk/gateway-api-sdk';

const instance: Experiment = {
    id,
    name,
    status,
    definition,
    targeting,
    trigger,
    starts_at,
    ends_at,
    created_by,
    responses_count,
    created_at,
    updated_at,
    deleted_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
