# \MedicinesAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetMedicineLevelOne**](MedicinesAPI.md#GetMedicineLevelOne) | **Get** /medicines/{param1} | Retrieve a Medicine page
[**GetMedicineLevelThree**](MedicinesAPI.md#GetMedicineLevelThree) | **Get** /medicines/{param1}/{param2}/{param3} | Retrieve a page within a nested Medicine
[**GetMedicineLevelTwo**](MedicinesAPI.md#GetMedicineLevelTwo) | **Get** /medicines/{param1}/{param2} | Retrieve a Medicine subpage or nested medicine
[**GetMedicinesRoutes**](MedicinesAPI.md#GetMedicinesRoutes) | **Get** /medicines | Retrieve available Medicines routes
[**SearchMedicines**](MedicinesAPI.md#SearchMedicines) | **Get** /medicines/search | Search Medicines content



## GetMedicineLevelOne

> GetMedicineLevelOne200Response GetMedicineLevelOne(ctx, param1).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a Medicine page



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
	xMrdScopes := "medicines" // string | MRD service scope required for Medicines endpoints. (default to "medicines")
	param1 := "insulin" // string | First Medicines route segment, normally identifying a medicine, medicine category or medicine family.
	noHtml := "true" // string | When supplied, removes HTML markup from content text. The only accepted value is 'true'. Omit the parameter to leave HTML unchanged. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MedicinesAPI.GetMedicineLevelOne(context.Background(), param1).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MedicinesAPI.GetMedicineLevelOne``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMedicineLevelOne`: GetMedicineLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `MedicinesAPI.GetMedicineLevelOne`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Medicines route segment, normally identifying a medicine, medicine category or medicine family. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMedicineLevelOneRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Medicines endpoints. | [default to &quot;medicines&quot;]

 **noHtml** | **string** | When supplied, removes HTML markup from content text. The only accepted value is &#39;true&#39;. Omit the parameter to leave HTML unchanged. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 

### Return type

[**GetMedicineLevelOne200Response**](GetMedicineLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMedicineLevelThree

> GetMedicineLevelOne200Response GetMedicineLevelThree(ctx, param1, param2, param3).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a page within a nested Medicine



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
	xMrdScopes := "medicines" // string | MRD service scope required for Medicines endpoints. (default to "medicines")
	param1 := "insulin" // string | First Medicines route segment, normally identifying a medicine, medicine category or medicine family.
	param2 := "rapid-acting-insulin" // string | Second Medicines route segment, normally identifying a medicine page or a medicine within a broader medicine family.
	param3 := "common-questions-about-rapid-acting-insulin" // string | Third Medicines route segment identifying a page within a nested medicine, such as common questions, dosage, side effects or interactions.
	noHtml := "true" // string | When supplied, removes HTML markup from content text. The only accepted value is 'true'. Omit the parameter to leave HTML unchanged. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MedicinesAPI.GetMedicineLevelThree(context.Background(), param1, param2, param3).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MedicinesAPI.GetMedicineLevelThree``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMedicineLevelThree`: GetMedicineLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `MedicinesAPI.GetMedicineLevelThree`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Medicines route segment, normally identifying a medicine, medicine category or medicine family. | 
**param2** | **string** | Second Medicines route segment, normally identifying a medicine page or a medicine within a broader medicine family. | 
**param3** | **string** | Third Medicines route segment identifying a page within a nested medicine, such as common questions, dosage, side effects or interactions. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMedicineLevelThreeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Medicines endpoints. | [default to &quot;medicines&quot;]



 **noHtml** | **string** | When supplied, removes HTML markup from content text. The only accepted value is &#39;true&#39;. Omit the parameter to leave HTML unchanged. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 

### Return type

[**GetMedicineLevelOne200Response**](GetMedicineLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMedicineLevelTwo

> GetMedicineLevelOne200Response GetMedicineLevelTwo(ctx, param1, param2).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()

Retrieve a Medicine subpage or nested medicine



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
	xMrdScopes := "medicines" // string | MRD service scope required for Medicines endpoints. (default to "medicines")
	param1 := "insulin" // string | First Medicines route segment, normally identifying a medicine, medicine category or medicine family.
	param2 := "rapid-acting-insulin" // string | Second Medicines route segment, normally identifying a medicine page or a medicine within a broader medicine family.
	noHtml := "true" // string | When supplied, removes HTML markup from content text. The only accepted value is 'true'. Omit the parameter to leave HTML unchanged. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MedicinesAPI.GetMedicineLevelTwo(context.Background(), param1, param2).XMrdScopes(xMrdScopes).NoHtml(noHtml).NhsLinks(nhsLinks).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MedicinesAPI.GetMedicineLevelTwo``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMedicineLevelTwo`: GetMedicineLevelOne200Response
	fmt.Fprintf(os.Stdout, "Response from `MedicinesAPI.GetMedicineLevelTwo`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**param1** | **string** | First Medicines route segment, normally identifying a medicine, medicine category or medicine family. | 
**param2** | **string** | Second Medicines route segment, normally identifying a medicine page or a medicine within a broader medicine family. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMedicineLevelTwoRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Medicines endpoints. | [default to &quot;medicines&quot;]


 **noHtml** | **string** | When supplied, removes HTML markup from content text. The only accepted value is &#39;true&#39;. Omit the parameter to leave HTML unchanged. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 

### Return type

[**GetMedicineLevelOne200Response**](GetMedicineLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMedicinesRoutes

> MedicinesRoutesResponse GetMedicinesRoutes(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve available Medicines routes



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
	xMrdScopes := "medicines" // string | MRD service scope required for Medicines endpoints. (default to "medicines")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MedicinesAPI.GetMedicinesRoutes(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MedicinesAPI.GetMedicinesRoutes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMedicinesRoutes`: MedicinesRoutesResponse
	fmt.Fprintf(os.Stdout, "Response from `MedicinesAPI.GetMedicinesRoutes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetMedicinesRoutesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Medicines endpoints. | [default to &quot;medicines&quot;]

### Return type

[**MedicinesRoutesResponse**](MedicinesRoutesResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SearchMedicines

> []MedicineData SearchMedicines(ctx).XMrdScopes(xMrdScopes).Filters(filters).NoHtml(noHtml).NhsLinks(nhsLinks).SearchAll(searchAll).Execute()

Search Medicines content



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
	xMrdScopes := "medicines" // string | MRD service scope required for Medicines endpoints. (default to "medicines")
	filters := []openapiclient.MedicinesSearchFilter{*openapiclient.NewMedicinesSearchFilter("rapid acting insulin", "LIKE", "Condition_example")} // []MedicinesSearchFilter | Structured Medicines search filters supplied using indexed bracket notation, for example filters[0][operator]=LIKE&filters[0][value]=rapid acting insulin&filters[0][condition]=AND&filters[1][operator]=LIKE&filters[1][value]=diabetes&filters[1][condition]=. Each filter must contain exactly value, operator and condition.
	noHtml := "true" // string | When supplied, removes HTML markup from content text. The only accepted value is 'true'. Omit the parameter to leave HTML unchanged. (optional)
	nhsLinks := "true" // string | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)
	searchAll := "true" // string | When supplied, the search also checks additional Medicines page content in addition to medicine descriptions. The only accepted value is 'true'. This parameter is only valid on the search endpoint. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MedicinesAPI.SearchMedicines(context.Background()).XMrdScopes(xMrdScopes).Filters(filters).NoHtml(noHtml).NhsLinks(nhsLinks).SearchAll(searchAll).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MedicinesAPI.SearchMedicines``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SearchMedicines`: []MedicineData
	fmt.Fprintf(os.Stdout, "Response from `MedicinesAPI.SearchMedicines`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSearchMedicinesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Medicines endpoints. | [default to &quot;medicines&quot;]
 **filters** | [**[]MedicinesSearchFilter**](MedicinesSearchFilter.md) | Structured Medicines search filters supplied using indexed bracket notation, for example filters[0][operator]&#x3D;LIKE&amp;filters[0][value]&#x3D;rapid acting insulin&amp;filters[0][condition]&#x3D;AND&amp;filters[1][operator]&#x3D;LIKE&amp;filters[1][value]&#x3D;diabetes&amp;filters[1][condition]&#x3D;. Each filter must contain exactly value, operator and condition. | 
 **noHtml** | **string** | When supplied, removes HTML markup from content text. The only accepted value is &#39;true&#39;. Omit the parameter to leave HTML unchanged. | 
 **nhsLinks** | **string** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | 
 **searchAll** | **string** | When supplied, the search also checks additional Medicines page content in addition to medicine descriptions. The only accepted value is &#39;true&#39;. This parameter is only valid on the search endpoint. | 

### Return type

[**[]MedicineData**](MedicineData.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

