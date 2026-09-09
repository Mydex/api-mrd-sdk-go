# \SearchAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**SearchMrd**](SearchAPI.md#SearchMrd) | **Get** /search | Search MRD content



## SearchMrd

> SearchMrd200Response SearchMrd(ctx).XMrdScopes(xMrdScopes).Filters(filters).Page(page).All(all).Limit(limit).Execute()

Search MRD content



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
	xMrdScopes := "aliss,conditions" // string | MRD service scope or scopes to include in global search. Supply one or more OAuth-authorised MRD service scopes, comma-delimited or space-delimited. (default to "aliss")
	filters := []openapiclient.SearchFilter{[]openapiclient.SearchFilter{*openapiclient.NewSearchFilter("LIKE", "Condition_example")}} // []SearchFilter | Structured Search filters supplied using indexed bracket notation. Filter 0 must contain keyword, operator and condition. Additional filters must contain operator and condition and may contain keyword, description or both. For example: filters[0][operator]=LIKE&filters[0][keyword]=smoking&filters[0][condition]=AND&filters[1][operator]=LIKE&filters[1][description]=electronic cigarette&filters[1][condition]=. The final filter should normally use an empty condition.
	page := int32(1) // int32 | Page number used when pagination is enabled. The value is cast to an integer by the current implementation. If the resulting value is below 1, page 1 is used. The default is 1. (optional) (default to 1)
	all := "true" // string | Disables pagination when this query parameter is present. The current implementation checks only whether the parameter exists; its value is ignored. all=true, all=false and an empty all parameter all enable unpaginated results. Omit the parameter to use pagination. (optional)
	limit := int32(50) // int32 | Requested number of results per page when pagination is enabled. The value is cast to an integer. Values above 100 are reduced to 100. The default is 50. (optional) (default to 50)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.SearchAPI.SearchMrd(context.Background()).XMrdScopes(xMrdScopes).Filters(filters).Page(page).All(all).Limit(limit).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `SearchAPI.SearchMrd``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SearchMrd`: SearchMrd200Response
	fmt.Fprintf(os.Stdout, "Response from `SearchAPI.SearchMrd`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSearchMrdRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope or scopes to include in global search. Supply one or more OAuth-authorised MRD service scopes, comma-delimited or space-delimited. | [default to &quot;aliss&quot;]
 **filters** | [**[][]SearchFilter**](array.md) | Structured Search filters supplied using indexed bracket notation. Filter 0 must contain keyword, operator and condition. Additional filters must contain operator and condition and may contain keyword, description or both. For example: filters[0][operator]&#x3D;LIKE&amp;filters[0][keyword]&#x3D;smoking&amp;filters[0][condition]&#x3D;AND&amp;filters[1][operator]&#x3D;LIKE&amp;filters[1][description]&#x3D;electronic cigarette&amp;filters[1][condition]&#x3D;. The final filter should normally use an empty condition. | 
 **page** | **int32** | Page number used when pagination is enabled. The value is cast to an integer by the current implementation. If the resulting value is below 1, page 1 is used. The default is 1. | [default to 1]
 **all** | **string** | Disables pagination when this query parameter is present. The current implementation checks only whether the parameter exists; its value is ignored. all&#x3D;true, all&#x3D;false and an empty all parameter all enable unpaginated results. Omit the parameter to use pagination. | 
 **limit** | **int32** | Requested number of results per page when pagination is enabled. The value is cast to an integer. Values above 100 are reduced to 100. The default is 50. | [default to 50]

### Return type

[**SearchMrd200Response**](SearchMrd200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

