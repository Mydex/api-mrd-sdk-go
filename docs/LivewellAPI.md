# \LivewellAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetLivewellLevelOne**](LivewellAPI.md#GetLivewellLevelOne) | **Get** /live-well/{param-1} | Retrieve a first-level Live Well page
[**GetLivewellLevelThree**](LivewellAPI.md#GetLivewellLevelThree) | **Get** /live-well/{param-1}/{param-2}/{param-3} | Retrieve a third-level Live Well page
[**GetLivewellLevelTwo**](LivewellAPI.md#GetLivewellLevelTwo) | **Get** /live-well/{param-1}/{param-2} | Retrieve a second-level Live Well page
[**GetLivewellRoutes**](LivewellAPI.md#GetLivewellRoutes) | **Get** /live-well | Retrieve available Live Well routes
[**SearchLivewell**](LivewellAPI.md#SearchLivewell) | **Get** /live-well/search | Search Live Well content



## GetLivewellLevelOne

> GetLivewellLevelOne200Response GetLivewellLevelOne(ctx, param1).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a first-level Live Well page



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	xMrdScopes := "live-well" // string | MRD service scope required for Live Well endpoints. (default to "live-well")
	param1 := "eat-well" // string | First Live Well route segment, normally identifying a top-level topic or category.
	noHtml := "true" // string | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to 'true'. (optional)
	nhsLinks := "true" // string | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LivewellAPI.GetLivewellLevelOne(context.Background(), param1).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LivewellAPI.GetLivewellLevelOne``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetLivewellLevelOne`: GetLivewellLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `LivewellAPI.GetLivewellLevelOne`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Live Well route segment, normally identifying a top-level topic or category. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLivewellLevelOneRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Live Well endpoints. | [default to &quot;live-well&quot;]

 **noHtml** | **string** | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to &#39;true&#39;. | 
 **nhsLinks** | **string** | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | 

### Return type

[**GetLivewellLevelOne200Response**](GetLivewellLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetLivewellLevelThree

> GetLivewellLevelOne200Response GetLivewellLevelThree(ctx, param1, param2, param3).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a third-level Live Well page



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	xMrdScopes := "live-well" // string | MRD service scope required for Live Well endpoints. (default to "live-well")
	param1 := "eat-well" // string | First Live Well route segment, normally identifying a top-level topic or category.
	param2 := "food-types" // string | Second Live Well route segment, normally identifying a category or page within a top-level topic.
	param3 := "milk-and-dairy-nutrition" // string | Third Live Well route segment, normally identifying a deeply nested page within a Live Well category.
	noHtml := "true" // string | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to 'true'. (optional)
	nhsLinks := "true" // string | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LivewellAPI.GetLivewellLevelThree(context.Background(), param1, param2, param3).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LivewellAPI.GetLivewellLevelThree``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetLivewellLevelThree`: GetLivewellLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `LivewellAPI.GetLivewellLevelThree`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Live Well route segment, normally identifying a top-level topic or category. | 
**param2** | **string** | Second Live Well route segment, normally identifying a category or page within a top-level topic. | 
**param3** | **string** | Third Live Well route segment, normally identifying a deeply nested page within a Live Well category. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLivewellLevelThreeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Live Well endpoints. | [default to &quot;live-well&quot;]



 **noHtml** | **string** | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to &#39;true&#39;. | 
 **nhsLinks** | **string** | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | 

### Return type

[**GetLivewellLevelOne200Response**](GetLivewellLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetLivewellLevelTwo

> GetLivewellLevelOne200Response GetLivewellLevelTwo(ctx, param1, param2).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a second-level Live Well page



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	xMrdScopes := "live-well" // string | MRD service scope required for Live Well endpoints. (default to "live-well")
	param1 := "eat-well" // string | First Live Well route segment, normally identifying a top-level topic or category.
	param2 := "food-types" // string | Second Live Well route segment, normally identifying a category or page within a top-level topic.
	noHtml := "true" // string | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to 'true'. (optional)
	nhsLinks := "true" // string | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LivewellAPI.GetLivewellLevelTwo(context.Background(), param1, param2).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LivewellAPI.GetLivewellLevelTwo``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetLivewellLevelTwo`: GetLivewellLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `LivewellAPI.GetLivewellLevelTwo`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Live Well route segment, normally identifying a top-level topic or category. | 
**param2** | **string** | Second Live Well route segment, normally identifying a category or page within a top-level topic. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetLivewellLevelTwoRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Live Well endpoints. | [default to &quot;live-well&quot;]


 **noHtml** | **string** | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to &#39;true&#39;. | 
 **nhsLinks** | **string** | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | 

### Return type

[**GetLivewellLevelOne200Response**](GetLivewellLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetLivewellRoutes

> LivewellRoutesResponse GetLivewellRoutes(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve available Live Well routes



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	xMrdScopes := "live-well" // string | MRD service scope required for Live Well endpoints. (default to "live-well")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LivewellAPI.GetLivewellRoutes(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LivewellAPI.GetLivewellRoutes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetLivewellRoutes`: LivewellRoutesResponse
	fmt.Fprintf(os.Stdout, "Response from `LivewellAPI.GetLivewellRoutes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetLivewellRoutesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Live Well endpoints. | [default to &quot;live-well&quot;]

### Return type

[**LivewellRoutesResponse**](LivewellRoutesResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SearchLivewell

> []LivewellData SearchLivewell(ctx).XMrdScopes(xMrdScopes).Filters(filters).NoHtml(noHtml).NhsLinks(nhsLinks).SearchAll(searchAll).Execute()

Search Live Well content



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/GIT_USER_ID/GIT_REPO_ID"
)

func main() {
	xMrdScopes := "live-well" // string | MRD service scope required for Live Well endpoints. (default to "live-well")
	filters := []openapiclient.LivewellSearchFilter{*openapiclient.NewLivewellSearchFilter("healthy eating", "LIKE", "Condition_example")} // []LivewellSearchFilter | Structured Live Well search filters supplied using indexed bracket notation, for example filters[0][operator]=LIKE&filters[0][value]=healthy eating&filters[0][condition]=AND&filters[1][operator]=LIKE&filters[1][value]=diet&filters[1][condition]=. Each filter must contain exactly value, operator and condition.
	noHtml := "true" // string | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to 'true'. (optional)
	nhsLinks := "true" // string | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)
	searchAll := "true" // string | Extends Live Well search to page-content text in addition to the default page description. When supplied, this parameter must be set to 'true'. This parameter is only valid on the search endpoint. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.LivewellAPI.SearchLivewell(context.Background()).XMrdScopes(xMrdScopes).Filters(filters).NoHtml(noHtml).NhsLinks(nhsLinks).SearchAll(searchAll).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `LivewellAPI.SearchLivewell``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SearchLivewell`: []LivewellData
	fmt.Fprintf(os.Stdout, "Response from `LivewellAPI.SearchLivewell`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSearchLivewellRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Live Well endpoints. | [default to &quot;live-well&quot;]
 **filters** | [**[]LivewellSearchFilter**](LivewellSearchFilter.md) | Structured Live Well search filters supplied using indexed bracket notation, for example filters[0][operator]&#x3D;LIKE&amp;filters[0][value]&#x3D;healthy eating&amp;filters[0][condition]&#x3D;AND&amp;filters[1][operator]&#x3D;LIKE&amp;filters[1][value]&#x3D;diet&amp;filters[1][condition]&#x3D;. Each filter must contain exactly value, operator and condition. | 
 **noHtml** | **string** | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to &#39;true&#39;. | 
 **nhsLinks** | **string** | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | 
 **searchAll** | **string** | Extends Live Well search to page-content text in addition to the default page description. When supplied, this parameter must be set to &#39;true&#39;. This parameter is only valid on the search endpoint. | 

### Return type

[**[]LivewellData**](LivewellData.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

