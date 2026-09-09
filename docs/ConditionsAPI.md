# \ConditionsAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetConditionLevelOne**](ConditionsAPI.md#GetConditionLevelOne) | **Get** /conditions/{param1} | Retrieve a first-level Conditions page
[**GetConditionLevelThree**](ConditionsAPI.md#GetConditionLevelThree) | **Get** /conditions/{param1}/{param2}/{param3} | Retrieve a third-level Conditions page
[**GetConditionLevelTwo**](ConditionsAPI.md#GetConditionLevelTwo) | **Get** /conditions/{param1}/{param2} | Retrieve a second-level Conditions page
[**GetConditionRoutes**](ConditionsAPI.md#GetConditionRoutes) | **Get** /conditions | Retrieve available Conditions routes
[**SearchConditions**](ConditionsAPI.md#SearchConditions) | **Get** /conditions/search | Search Conditions content



## GetConditionLevelOne

> ConditionResponse GetConditionLevelOne(ctx, param1).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a first-level Conditions page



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
	xMrdScopes := "conditions" // string | MRD service scope required for Conditions endpoints. (default to "conditions")
	param1 := "adhd-adults" // string | First Conditions route segment.
	noHtml := "true" // string | Removes HTML markup from returned content. When supplied, this parameter must be set to 'true'. (optional)
	nhsLinks := "true" // string | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConditionsAPI.GetConditionLevelOne(context.Background(), param1).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConditionsAPI.GetConditionLevelOne``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetConditionLevelOne`: ConditionResponse
	fmt.Fprintf(os.Stdout, "Response from `ConditionsAPI.GetConditionLevelOne`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Conditions route segment. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetConditionLevelOneRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Conditions endpoints. | [default to &quot;conditions&quot;]

 **noHtml** | **string** | Removes HTML markup from returned content. When supplied, this parameter must be set to &#39;true&#39;. | 
 **nhsLinks** | **string** | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | 

### Return type

[**ConditionResponse**](ConditionResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetConditionLevelThree

> ConditionResponse GetConditionLevelThree(ctx, param1, param2, param3).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a third-level Conditions page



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
	xMrdScopes := "conditions" // string | MRD service scope required for Conditions endpoints. (default to "conditions")
	param1 := "adhd-adults" // string | First Conditions route segment.
	param2 := "help-and-support" // string | Second Conditions route segment.
	param3 := "help-for-families" // string | Third Conditions route segment.
	noHtml := "true" // string | Removes HTML markup from returned content. When supplied, this parameter must be set to 'true'. (optional)
	nhsLinks := "true" // string | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConditionsAPI.GetConditionLevelThree(context.Background(), param1, param2, param3).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConditionsAPI.GetConditionLevelThree``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetConditionLevelThree`: ConditionResponse
	fmt.Fprintf(os.Stdout, "Response from `ConditionsAPI.GetConditionLevelThree`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Conditions route segment. | 
**param2** | **string** | Second Conditions route segment. | 
**param3** | **string** | Third Conditions route segment. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetConditionLevelThreeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Conditions endpoints. | [default to &quot;conditions&quot;]



 **noHtml** | **string** | Removes HTML markup from returned content. When supplied, this parameter must be set to &#39;true&#39;. | 
 **nhsLinks** | **string** | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | 

### Return type

[**ConditionResponse**](ConditionResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetConditionLevelTwo

> ConditionResponse GetConditionLevelTwo(ctx, param1, param2).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a second-level Conditions page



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
	xMrdScopes := "conditions" // string | MRD service scope required for Conditions endpoints. (default to "conditions")
	param1 := "adhd-adults" // string | First Conditions route segment.
	param2 := "help-and-support" // string | Second Conditions route segment.
	noHtml := "true" // string | Removes HTML markup from returned content. When supplied, this parameter must be set to 'true'. (optional)
	nhsLinks := "true" // string | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConditionsAPI.GetConditionLevelTwo(context.Background(), param1, param2).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConditionsAPI.GetConditionLevelTwo``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetConditionLevelTwo`: ConditionResponse
	fmt.Fprintf(os.Stdout, "Response from `ConditionsAPI.GetConditionLevelTwo`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Conditions route segment. | 
**param2** | **string** | Second Conditions route segment. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetConditionLevelTwoRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Conditions endpoints. | [default to &quot;conditions&quot;]


 **noHtml** | **string** | Removes HTML markup from returned content. When supplied, this parameter must be set to &#39;true&#39;. | 
 **nhsLinks** | **string** | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | 

### Return type

[**ConditionResponse**](ConditionResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetConditionRoutes

> ConditionsRouteListResponse GetConditionRoutes(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve available Conditions routes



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
	xMrdScopes := "conditions" // string | MRD service scope required for Conditions endpoints. (default to "conditions")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConditionsAPI.GetConditionRoutes(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConditionsAPI.GetConditionRoutes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetConditionRoutes`: ConditionsRouteListResponse
	fmt.Fprintf(os.Stdout, "Response from `ConditionsAPI.GetConditionRoutes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetConditionRoutesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Conditions endpoints. | [default to &quot;conditions&quot;]

### Return type

[**ConditionsRouteListResponse**](ConditionsRouteListResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SearchConditions

> ConditionsSearchResponse SearchConditions(ctx).XMrdScopes(xMrdScopes).Filters(filters).NoHtml(noHtml).NhsLinks(nhsLinks).SearchAll(searchAll).Execute()

Search Conditions content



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
	xMrdScopes := "conditions" // string | MRD service scope required for Conditions endpoints. (default to "conditions")
	filters := []openapiclient.ConditionSearchFilter{*openapiclient.NewConditionSearchFilter("cancer", "LIKE", "AND")} // []ConditionSearchFilter | Structured Conditions search filters supplied using indexed bracket notation, for example filters[0][operator]=LIKE&filters[0][value]=cancer&filters[0][condition]=AND&filters[1][operator]=LIKE&filters[1][value]=treatment&filters[1][condition]=. Each filter must contain exactly value, operator and condition.
	noHtml := "true" // string | Removes HTML markup from returned content. When supplied, this parameter must be set to 'true'. (optional)
	nhsLinks := "true" // string | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)
	searchAll := "true" // string | Extends Conditions search to page-content text and expander content in addition to the default page description. When supplied, this parameter must be set to 'true'. This parameter is only valid on the search endpoint. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ConditionsAPI.SearchConditions(context.Background()).XMrdScopes(xMrdScopes).Filters(filters).NoHtml(noHtml).NhsLinks(nhsLinks).SearchAll(searchAll).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ConditionsAPI.SearchConditions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SearchConditions`: ConditionsSearchResponse
	fmt.Fprintf(os.Stdout, "Response from `ConditionsAPI.SearchConditions`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSearchConditionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Conditions endpoints. | [default to &quot;conditions&quot;]
 **filters** | [**[]ConditionSearchFilter**](ConditionSearchFilter.md) | Structured Conditions search filters supplied using indexed bracket notation, for example filters[0][operator]&#x3D;LIKE&amp;filters[0][value]&#x3D;cancer&amp;filters[0][condition]&#x3D;AND&amp;filters[1][operator]&#x3D;LIKE&amp;filters[1][value]&#x3D;treatment&amp;filters[1][condition]&#x3D;. Each filter must contain exactly value, operator and condition. | 
 **noHtml** | **string** | Removes HTML markup from returned content. When supplied, this parameter must be set to &#39;true&#39;. | 
 **nhsLinks** | **string** | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | 
 **searchAll** | **string** | Extends Conditions search to page-content text and expander content in addition to the default page description. When supplied, this parameter must be set to &#39;true&#39;. This parameter is only valid on the search endpoint. | 

### Return type

[**ConditionsSearchResponse**](ConditionsSearchResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

