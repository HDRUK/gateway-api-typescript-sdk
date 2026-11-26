# CancerTypeFilterApi

All URIs are relative to *http://localhost*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createCancerTypeFilter**](#createcancertypefilter) | **POST** /api/v1/cancer_type_filters | Create a cancer type filter|
|[**deleteCancerTypeFilter**](#deletecancertypefilter) | **DELETE** /api/v1/cancer_type_filters/{filter_id} | Delete a cancer type filter|
|[**getCancerTypeFilter**](#getcancertypefilter) | **GET** /api/v1/cancer_type_filters/{filter_id} | Get a single cancer type filter|
|[**getCancerTypeFilters**](#getcancertypefilters) | **GET** /api/v1/cancer_type_filters | Get all cancer type filters|
|[**updateCancerTypeFilter**](#updatecancertypefilter) | **PUT** /api/v1/cancer_type_filters/{filter_id} | Replace a cancer type filter|

# **createCancerTypeFilter**
> CreateCancerTypeFilter201Response createCancerTypeFilter(createCancerTypeFilterRequest)

Creates a cancer type filter. The level is derived from the parent.

### Example

```typescript
import {
    CancerTypeFilterApi,
    Configuration,
    CreateCancerTypeFilterRequest
} from '@hdruk/gateway-api-sdk';

const configuration = new Configuration();
const apiInstance = new CancerTypeFilterApi(configuration);

let createCancerTypeFilterRequest: CreateCancerTypeFilterRequest; //

const { status, data } = await apiInstance.createCancerTypeFilter(
    createCancerTypeFilterRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **createCancerTypeFilterRequest** | **CreateCancerTypeFilterRequest**|  | |


### Return type

**CreateCancerTypeFilter201Response**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created |  -  |
|**400** | Invalid argument(s) |  -  |
|**401** | Unauthorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteCancerTypeFilter**
> DeleteApplications200Response deleteCancerTypeFilter()

Deletes the filter and all of its descendants.

### Example

```typescript
import {
    CancerTypeFilterApi,
    Configuration
} from '@hdruk/gateway-api-sdk';

const configuration = new Configuration();
const apiInstance = new CancerTypeFilterApi(configuration);

let filterId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteCancerTypeFilter(
    filterId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **filterId** | [**string**] |  | defaults to undefined|


### Return type

**DeleteApplications200Response**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**401** | Unauthorized |  -  |
|**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCancerTypeFilter**
> GetCancerTypeFilter200Response getCancerTypeFilter()

Returns a single cancer type filter with its children by filter_id

### Example

```typescript
import {
    CancerTypeFilterApi,
    Configuration
} from '@hdruk/gateway-api-sdk';

const configuration = new Configuration();
const apiInstance = new CancerTypeFilterApi(configuration);

let filterId: string; //Filter ID (e.g., 0_0, 0_0_2_59) (default to undefined)

const { status, data } = await apiInstance.getCancerTypeFilter(
    filterId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **filterId** | [**string**] | Filter ID (e.g., 0_0, 0_0_2_59) | defaults to undefined|


### Return type

**GetCancerTypeFilter200Response**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCancerTypeFilters**
> GetCancerTypeFilters200Response getCancerTypeFilters()

Returns a hierarchical tree of cancer type filters

### Example

```typescript
import {
    CancerTypeFilterApi,
    Configuration
} from '@hdruk/gateway-api-sdk';

const configuration = new Configuration();
const apiInstance = new CancerTypeFilterApi(configuration);

let parentId: number; //Filter by parent ID (optional) (default to undefined)
let level: number; //Filter by hierarchy level (optional) (default to undefined)

const { status, data } = await apiInstance.getCancerTypeFilters(
    parentId,
    level
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **parentId** | [**number**] | Filter by parent ID | (optional) defaults to undefined|
| **level** | [**number**] | Filter by hierarchy level | (optional) defaults to undefined|


### Return type

**GetCancerTypeFilters200Response**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateCancerTypeFilter**
> CreateCancerTypeFilter201Response updateCancerTypeFilter(updateCancerTypeFilterRequest)

Replaces all editable fields. Changing parent_id re-derives the level of the filter and its descendants.

### Example

```typescript
import {
    CancerTypeFilterApi,
    Configuration,
    UpdateCancerTypeFilterRequest
} from '@hdruk/gateway-api-sdk';

const configuration = new Configuration();
const apiInstance = new CancerTypeFilterApi(configuration);

let filterId: string; // (default to undefined)
let updateCancerTypeFilterRequest: UpdateCancerTypeFilterRequest; //

const { status, data } = await apiInstance.updateCancerTypeFilter(
    filterId,
    updateCancerTypeFilterRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **updateCancerTypeFilterRequest** | **UpdateCancerTypeFilterRequest**|  | |
| **filterId** | [**string**] |  | defaults to undefined|


### Return type

**CreateCancerTypeFilter201Response**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**400** | Invalid argument(s) or parent cycle |  -  |
|**401** | Unauthorized |  -  |
|**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

