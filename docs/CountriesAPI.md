# \CountriesAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetAllCountries**](CountriesAPI.md#GetAllCountries) | **Get** /countries | Retrieve all countries
[**GetCountryByCca2**](CountriesAPI.md#GetCountryByCca2) | **Get** /countries/{cca2} | Retrieve a country by CCA2 code



## GetAllCountries

> GetAllCountries200Response GetAllCountries(ctx).XMrdScopes(xMrdScopes).Filters(filters).Execute()

Retrieve all countries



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
	xMrdScopes := "countries" // string | MRD service scope required for Countries endpoints. (default to "countries")
	filters := []string{"Filters_example"} // []string | Country fields to include in the response. The API accepts comma-separated values such as filters=region,subregion,idd and PHP-style array values such as filters[]=capital&filters[]=maps. Duplicate filters are removed. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CountriesAPI.GetAllCountries(context.Background()).XMrdScopes(xMrdScopes).Filters(filters).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CountriesAPI.GetAllCountries``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAllCountries`: GetAllCountries200Response
	fmt.Fprintf(os.Stdout, "Response from `CountriesAPI.GetAllCountries`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetAllCountriesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Countries endpoints. | [default to &quot;countries&quot;]
 **filters** | **[]string** | Country fields to include in the response. The API accepts comma-separated values such as filters&#x3D;region,subregion,idd and PHP-style array values such as filters[]&#x3D;capital&amp;filters[]&#x3D;maps. Duplicate filters are removed. | 

### Return type

[**GetAllCountries200Response**](GetAllCountries200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCountryByCca2

> GetCountryByCca2200Response GetCountryByCca2(ctx, cca2).XMrdScopes(xMrdScopes).Filters(filters).Execute()

Retrieve a country by CCA2 code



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
	xMrdScopes := "countries" // string | MRD service scope required for Countries endpoints. (default to "countries")
	cca2 := "ad" // string | Country CCA2 lookup value. The supplied value is converted to uppercase before the database lookup. For example, ad is looked up as AD.
	filters := []string{"Filters_example"} // []string | Country fields to include in the response. The API accepts comma-separated values such as filters=region,subregion,idd and PHP-style array values such as filters[]=capital&filters[]=maps. Duplicate filters are removed. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.CountriesAPI.GetCountryByCca2(context.Background(), cca2).XMrdScopes(xMrdScopes).Filters(filters).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `CountriesAPI.GetCountryByCca2``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCountryByCca2`: GetCountryByCca2200Response
	fmt.Fprintf(os.Stdout, "Response from `CountriesAPI.GetCountryByCca2`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**cca2** | **string** | Country CCA2 lookup value. The supplied value is converted to uppercase before the database lookup. For example, ad is looked up as AD. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCountryByCca2Request struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Countries endpoints. | [default to &quot;countries&quot;]

 **filters** | **[]string** | Country fields to include in the response. The API accepts comma-separated values such as filters&#x3D;region,subregion,idd and PHP-style array values such as filters[]&#x3D;capital&amp;filters[]&#x3D;maps. Duplicate filters are removed. | 

### Return type

[**GetCountryByCca2200Response**](GetCountryByCca2200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

