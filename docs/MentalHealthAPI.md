# \MentalHealthAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetMentalHealthLevelFour**](MentalHealthAPI.md#GetMentalHealthLevelFour) | **Get** /mental-health/{param1}/{param2}/{param3}/{param4} | Retrieve deeply nested Mental Health content
[**GetMentalHealthLevelOne**](MentalHealthAPI.md#GetMentalHealthLevelOne) | **Get** /mental-health/{param1} | Retrieve a Mental Health page
[**GetMentalHealthLevelThree**](MentalHealthAPI.md#GetMentalHealthLevelThree) | **Get** /mental-health/{param1}/{param2}/{param3} | Retrieve nested Mental Health content
[**GetMentalHealthLevelTwo**](MentalHealthAPI.md#GetMentalHealthLevelTwo) | **Get** /mental-health/{param1}/{param2} | Retrieve a Mental Health subcategory
[**GetMentalHealthRoutes**](MentalHealthAPI.md#GetMentalHealthRoutes) | **Get** /mental-health | Retrieve available Mental Health routes
[**SearchMentalHealth**](MentalHealthAPI.md#SearchMentalHealth) | **Get** /mental-health/search | Search Mental Health content



## GetMentalHealthLevelFour

> GetMentalHealthLevelOne200Response GetMentalHealthLevelFour(ctx, param1, param2, param3, param4).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve deeply nested Mental Health content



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
	xMrdScopes := "mental-health" // string | MRD service scope required for Mental Health endpoints. (default to "mental-health")
	param1 := "feelings-symptoms-behaviours" // string | First Mental Health route segment, normally identifying a Mental Health topic, category or section.
	param2 := "feelings-and-symptoms" // string | Second Mental Health route segment, normally identifying a category or page within a Mental Health topic.
	param3 := "stress" // string | Third Mental Health route segment identifying a nested Mental Health page.
	param4 := "getting-help" // string | Fourth Mental Health route segment identifying deeply nested Mental Health content.
	noHtml := "true" // string | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MentalHealthAPI.GetMentalHealthLevelFour(context.Background(), param1, param2, param3, param4).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MentalHealthAPI.GetMentalHealthLevelFour``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMentalHealthLevelFour`: GetMentalHealthLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `MentalHealthAPI.GetMentalHealthLevelFour`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Mental Health route segment, normally identifying a Mental Health topic, category or section. | 
**param2** | **string** | Second Mental Health route segment, normally identifying a category or page within a Mental Health topic. | 
**param3** | **string** | Third Mental Health route segment identifying a nested Mental Health page. | 
**param4** | **string** | Fourth Mental Health route segment identifying deeply nested Mental Health content. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMentalHealthLevelFourRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Mental Health endpoints. | [default to &quot;mental-health&quot;]




 **noHtml** | **string** | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 

### Return type

[**GetMentalHealthLevelOne200Response**](GetMentalHealthLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMentalHealthLevelOne

> GetMentalHealthLevelOne200Response GetMentalHealthLevelOne(ctx, param1).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a Mental Health page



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
	xMrdScopes := "mental-health" // string | MRD service scope required for Mental Health endpoints. (default to "mental-health")
	param1 := "feelings-symptoms-behaviours" // string | First Mental Health route segment, normally identifying a Mental Health topic, category or section.
	noHtml := "true" // string | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MentalHealthAPI.GetMentalHealthLevelOne(context.Background(), param1).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MentalHealthAPI.GetMentalHealthLevelOne``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMentalHealthLevelOne`: GetMentalHealthLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `MentalHealthAPI.GetMentalHealthLevelOne`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Mental Health route segment, normally identifying a Mental Health topic, category or section. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMentalHealthLevelOneRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Mental Health endpoints. | [default to &quot;mental-health&quot;]

 **noHtml** | **string** | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 

### Return type

[**GetMentalHealthLevelOne200Response**](GetMentalHealthLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMentalHealthLevelThree

> GetMentalHealthLevelOne200Response GetMentalHealthLevelThree(ctx, param1, param2, param3).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve nested Mental Health content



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
	xMrdScopes := "mental-health" // string | MRD service scope required for Mental Health endpoints. (default to "mental-health")
	param1 := "feelings-symptoms-behaviours" // string | First Mental Health route segment, normally identifying a Mental Health topic, category or section.
	param2 := "feelings-and-symptoms" // string | Second Mental Health route segment, normally identifying a category or page within a Mental Health topic.
	param3 := "stress" // string | Third Mental Health route segment identifying a nested Mental Health page.
	noHtml := "true" // string | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MentalHealthAPI.GetMentalHealthLevelThree(context.Background(), param1, param2, param3).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MentalHealthAPI.GetMentalHealthLevelThree``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMentalHealthLevelThree`: GetMentalHealthLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `MentalHealthAPI.GetMentalHealthLevelThree`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Mental Health route segment, normally identifying a Mental Health topic, category or section. | 
**param2** | **string** | Second Mental Health route segment, normally identifying a category or page within a Mental Health topic. | 
**param3** | **string** | Third Mental Health route segment identifying a nested Mental Health page. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMentalHealthLevelThreeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Mental Health endpoints. | [default to &quot;mental-health&quot;]



 **noHtml** | **string** | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 

### Return type

[**GetMentalHealthLevelOne200Response**](GetMentalHealthLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMentalHealthLevelTwo

> GetMentalHealthLevelOne200Response GetMentalHealthLevelTwo(ctx, param1, param2).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a Mental Health subcategory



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
	xMrdScopes := "mental-health" // string | MRD service scope required for Mental Health endpoints. (default to "mental-health")
	param1 := "feelings-symptoms-behaviours" // string | First Mental Health route segment, normally identifying a Mental Health topic, category or section.
	param2 := "feelings-and-symptoms" // string | Second Mental Health route segment, normally identifying a category or page within a Mental Health topic.
	noHtml := "true" // string | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MentalHealthAPI.GetMentalHealthLevelTwo(context.Background(), param1, param2).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MentalHealthAPI.GetMentalHealthLevelTwo``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMentalHealthLevelTwo`: GetMentalHealthLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `MentalHealthAPI.GetMentalHealthLevelTwo`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Mental Health route segment, normally identifying a Mental Health topic, category or section. | 
**param2** | **string** | Second Mental Health route segment, normally identifying a category or page within a Mental Health topic. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMentalHealthLevelTwoRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Mental Health endpoints. | [default to &quot;mental-health&quot;]


 **noHtml** | **string** | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 

### Return type

[**GetMentalHealthLevelOne200Response**](GetMentalHealthLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMentalHealthRoutes

> MentalHealthRoutesResponse GetMentalHealthRoutes(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve available Mental Health routes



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
	xMrdScopes := "mental-health" // string | MRD service scope required for Mental Health endpoints. (default to "mental-health")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MentalHealthAPI.GetMentalHealthRoutes(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MentalHealthAPI.GetMentalHealthRoutes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMentalHealthRoutes`: MentalHealthRoutesResponse
	fmt.Fprintf(os.Stdout, "Response from `MentalHealthAPI.GetMentalHealthRoutes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetMentalHealthRoutesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Mental Health endpoints. | [default to &quot;mental-health&quot;]

### Return type

[**MentalHealthRoutesResponse**](MentalHealthRoutesResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SearchMentalHealth

> []MentalHealthData SearchMentalHealth(ctx).XMrdScopes(xMrdScopes).Filters(filters).NoHtml(noHtml).NhsLinks(nhsLinks).SearchAll(searchAll).Execute()

Search Mental Health content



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
	xMrdScopes := "mental-health" // string | MRD service scope required for Mental Health endpoints. (default to "mental-health")
	filters := []openapiclient.MentalHealthSearchFilter{*openapiclient.NewMentalHealthSearchFilter("depression", "LIKE", "Condition_example")} // []MentalHealthSearchFilter | Structured Mental Health search filters supplied using indexed bracket notation, for example filters[0][value]=depression&filters[0][operator]=LIKE&filters[0][condition]=. Each filter must contain value, operator and condition. By default the search checks the page description. search_all=true additionally searches page-content text and expander-group content.
	noHtml := "true" // string | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)
	searchAll := "true" // string | When supplied, the search also checks page-content text and expander-group content in addition to the page description. The only accepted value is 'true'. This parameter is only valid on the search endpoint. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MentalHealthAPI.SearchMentalHealth(context.Background()).XMrdScopes(xMrdScopes).Filters(filters).NoHtml(noHtml).NhsLinks(nhsLinks).SearchAll(searchAll).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MentalHealthAPI.SearchMentalHealth``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SearchMentalHealth`: []MentalHealthData
	fmt.Fprintf(os.Stdout, "Response from `MentalHealthAPI.SearchMentalHealth`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSearchMentalHealthRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Mental Health endpoints. | [default to &quot;mental-health&quot;]
 **filters** | [**[]MentalHealthSearchFilter**](MentalHealthSearchFilter.md) | Structured Mental Health search filters supplied using indexed bracket notation, for example filters[0][value]&#x3D;depression&amp;filters[0][operator]&#x3D;LIKE&amp;filters[0][condition]&#x3D;. Each filter must contain value, operator and condition. By default the search checks the page description. search_all&#x3D;true additionally searches page-content text and expander-group content. | 
 **noHtml** | **string** | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 
 **searchAll** | **string** | When supplied, the search also checks page-content text and expander-group content in addition to the page description. The only accepted value is &#39;true&#39;. This parameter is only valid on the search endpoint. | 

### Return type

[**[]MentalHealthData**](MentalHealthData.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

