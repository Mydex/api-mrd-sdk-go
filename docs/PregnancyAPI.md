# \PregnancyAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetPregnancyLevelOne**](PregnancyAPI.md#GetPregnancyLevelOne) | **Get** /pregnancy/{param1} | Retrieve a Pregnancy page
[**GetPregnancyLevelThree**](PregnancyAPI.md#GetPregnancyLevelThree) | **Get** /pregnancy/{param1}/{param2}/{param3} | Retrieve deeply nested Pregnancy content
[**GetPregnancyLevelTwo**](PregnancyAPI.md#GetPregnancyLevelTwo) | **Get** /pregnancy/{param1}/{param2} | Retrieve a Pregnancy subpage
[**GetPregnancyRoutes**](PregnancyAPI.md#GetPregnancyRoutes) | **Get** /pregnancy | Retrieve available Pregnancy routes
[**SearchPregnancy**](PregnancyAPI.md#SearchPregnancy) | **Get** /pregnancy/search | Search Pregnancy content



## GetPregnancyLevelOne

> GetPregnancyLevelOne200Response GetPregnancyLevelOne(ctx, param1).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a Pregnancy page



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
	xMrdScopes := "pregnancy" // string | MRD service scope required for Pregnancy endpoints. (default to "pregnancy")
	param1 := "keeping-well" // string | First Pregnancy route segment, normally identifying a Pregnancy topic, category or section.
	noHtml := "true" // string | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PregnancyAPI.GetPregnancyLevelOne(context.Background(), param1).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PregnancyAPI.GetPregnancyLevelOne``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPregnancyLevelOne`: GetPregnancyLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `PregnancyAPI.GetPregnancyLevelOne`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Pregnancy route segment, normally identifying a Pregnancy topic, category or section. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPregnancyLevelOneRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Pregnancy endpoints. | [default to &quot;pregnancy&quot;]

 **noHtml** | **string** | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 

### Return type

[**GetPregnancyLevelOne200Response**](GetPregnancyLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPregnancyLevelThree

> GetPregnancyLevelOne200Response GetPregnancyLevelThree(ctx, param1, param2, param3).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve deeply nested Pregnancy content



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
	xMrdScopes := "pregnancy" // string | MRD service scope required for Pregnancy endpoints. (default to "pregnancy")
	param1 := "keeping-well" // string | First Pregnancy route segment, normally identifying a Pregnancy topic, category or section.
	param2 := "pregnancy-and-covid-19" // string | Second Pregnancy route segment, normally identifying a page within a Pregnancy topic.
	param3 := "4-weeks" // string | Third Pregnancy route segment identifying a deeply nested Pregnancy page, such as a specific pregnancy week or page within a nested category.
	noHtml := "true" // string | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PregnancyAPI.GetPregnancyLevelThree(context.Background(), param1, param2, param3).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PregnancyAPI.GetPregnancyLevelThree``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPregnancyLevelThree`: GetPregnancyLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `PregnancyAPI.GetPregnancyLevelThree`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Pregnancy route segment, normally identifying a Pregnancy topic, category or section. | 
**param2** | **string** | Second Pregnancy route segment, normally identifying a page within a Pregnancy topic. | 
**param3** | **string** | Third Pregnancy route segment identifying a deeply nested Pregnancy page, such as a specific pregnancy week or page within a nested category. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPregnancyLevelThreeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Pregnancy endpoints. | [default to &quot;pregnancy&quot;]



 **noHtml** | **string** | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 

### Return type

[**GetPregnancyLevelOne200Response**](GetPregnancyLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPregnancyLevelTwo

> GetPregnancyLevelOne200Response GetPregnancyLevelTwo(ctx, param1, param2).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a Pregnancy subpage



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
	xMrdScopes := "pregnancy" // string | MRD service scope required for Pregnancy endpoints. (default to "pregnancy")
	param1 := "keeping-well" // string | First Pregnancy route segment, normally identifying a Pregnancy topic, category or section.
	param2 := "pregnancy-and-covid-19" // string | Second Pregnancy route segment, normally identifying a page within a Pregnancy topic.
	noHtml := "true" // string | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PregnancyAPI.GetPregnancyLevelTwo(context.Background(), param1, param2).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PregnancyAPI.GetPregnancyLevelTwo``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPregnancyLevelTwo`: GetPregnancyLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `PregnancyAPI.GetPregnancyLevelTwo`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Pregnancy route segment, normally identifying a Pregnancy topic, category or section. | 
**param2** | **string** | Second Pregnancy route segment, normally identifying a page within a Pregnancy topic. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetPregnancyLevelTwoRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Pregnancy endpoints. | [default to &quot;pregnancy&quot;]


 **noHtml** | **string** | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 

### Return type

[**GetPregnancyLevelOne200Response**](GetPregnancyLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetPregnancyRoutes

> PregnancyRoutesResponse GetPregnancyRoutes(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve available Pregnancy routes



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
	xMrdScopes := "pregnancy" // string | MRD service scope required for Pregnancy endpoints. (default to "pregnancy")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PregnancyAPI.GetPregnancyRoutes(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PregnancyAPI.GetPregnancyRoutes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetPregnancyRoutes`: PregnancyRoutesResponse
	fmt.Fprintf(os.Stdout, "Response from `PregnancyAPI.GetPregnancyRoutes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetPregnancyRoutesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Pregnancy endpoints. | [default to &quot;pregnancy&quot;]

### Return type

[**PregnancyRoutesResponse**](PregnancyRoutesResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SearchPregnancy

> []PregnancyData SearchPregnancy(ctx).XMrdScopes(xMrdScopes).Filters(filters).NoHtml(noHtml).NhsLinks(nhsLinks).SearchAll(searchAll).Execute()

Search Pregnancy content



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
	xMrdScopes := "pregnancy" // string | MRD service scope required for Pregnancy endpoints. (default to "pregnancy")
	filters := []openapiclient.PregnancySearchFilter{*openapiclient.NewPregnancySearchFilter("antenatal appointments", "LIKE", "Condition_example")} // []PregnancySearchFilter | Structured Pregnancy search filters supplied using indexed bracket notation, for example filters[0][value]=antenatal appointments&filters[0][operator]=LIKE&filters[0][condition]=. Each filter must contain exactly value, operator and condition.
	noHtml := "true" // string | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)
	searchAll := "true" // string | When supplied, the search also checks Pregnancy page-content text and expander-group content in addition to the page description. The only accepted value is 'true'. This parameter is only valid on the search endpoint. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.PregnancyAPI.SearchPregnancy(context.Background()).XMrdScopes(xMrdScopes).Filters(filters).NoHtml(noHtml).NhsLinks(nhsLinks).SearchAll(searchAll).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `PregnancyAPI.SearchPregnancy``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SearchPregnancy`: []PregnancyData
	fmt.Fprintf(os.Stdout, "Response from `PregnancyAPI.SearchPregnancy`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSearchPregnancyRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Pregnancy endpoints. | [default to &quot;pregnancy&quot;]
 **filters** | [**[]PregnancySearchFilter**](PregnancySearchFilter.md) | Structured Pregnancy search filters supplied using indexed bracket notation, for example filters[0][value]&#x3D;antenatal appointments&amp;filters[0][operator]&#x3D;LIKE&amp;filters[0][condition]&#x3D;. Each filter must contain exactly value, operator and condition. | 
 **noHtml** | **string** | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 
 **searchAll** | **string** | When supplied, the search also checks Pregnancy page-content text and expander-group content in addition to the page description. The only accepted value is &#39;true&#39;. This parameter is only valid on the search endpoint. | 

### Return type

[**[]PregnancyData**](PregnancyData.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

