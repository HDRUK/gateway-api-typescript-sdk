# SearchSimilarDatasetsApi

All URIs are relative to *http://localhost*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**searchSimilarDatasets**](#searchsimilardatasets) | **POST** /api/v1/search/similar/datasets | Search for similar datasets (deprecated)|
|[**searchSimilarDatasetsV2**](#searchsimilardatasetsv2) | **POST** /api/v2/search/similar/datasets | Search for similar datasets|

# **searchSimilarDatasets**
> searchSimilarDatasets(searchSimilarDatasetsV2Request)

Deprecated: use /api/v2/search/similar/datasets, which this endpoint now serves. Responses carry Deprecation, Sunset and Link headers; it stops working after the Sunset date (17 May 2027).

### Example

```typescript
import {
    SearchSimilarDatasetsApi,
    Configuration,
    SearchSimilarDatasetsV2Request
} from '@hdruk/gateway-api-sdk';

const configuration = new Configuration();
const apiInstance = new SearchSimilarDatasetsApi(configuration);

let searchSimilarDatasetsV2Request: SearchSimilarDatasetsV2Request; //

const { status, data } = await apiInstance.searchSimilarDatasets(
    searchSimilarDatasetsV2Request
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **searchSimilarDatasetsV2Request** | **SearchSimilarDatasetsV2Request**|  | |


### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Same as /api/v2/search/similar/datasets |  -  |
|**400** | Missing or invalid dataset id |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchSimilarDatasetsV2**
> SearchSimilarDatasetsV2200Response searchSimilarDatasetsV2(searchSimilarDatasetsV2Request)

Returns up to three gateway datasets sharing the most terms with the provided dataset\'s keywords and title. The provided dataset is never included.

### Example

```typescript
import {
    SearchSimilarDatasetsApi,
    Configuration,
    SearchSimilarDatasetsV2Request
} from '@hdruk/gateway-api-sdk';

const configuration = new Configuration();
const apiInstance = new SearchSimilarDatasetsApi(configuration);

let searchSimilarDatasetsV2Request: SearchSimilarDatasetsV2Request; //

const { status, data } = await apiInstance.searchSimilarDatasetsV2(
    searchSimilarDatasetsV2Request
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **searchSimilarDatasetsV2Request** | **SearchSimilarDatasetsV2Request**|  | |


### Return type

**SearchSimilarDatasetsV2200Response**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success; empty data when the dataset is not indexed |  -  |
|**400** | Missing or invalid dataset id |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

