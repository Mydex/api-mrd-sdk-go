# \ALISSAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CountAlissServices**](ALISSAPI.md#CountAlissServices) | **Get** /aliss/get-services/search/count | Count matching ALISS services
[**GetAlissAccessibilityFeatures**](ALISSAPI.md#GetAlissAccessibilityFeatures) | **Get** /aliss/accessibility-features | Retrieve ALISS accessibility features
[**GetAlissCategories**](ALISSAPI.md#GetAlissCategories) | **Get** /aliss/categories | Retrieve ALISS categories
[**GetAlissCommunityGroups**](ALISSAPI.md#GetAlissCommunityGroups) | **Get** /aliss/community-groups | Retrieve ALISS community groups
[**GetAlissOrganisations**](ALISSAPI.md#GetAlissOrganisations) | **Get** /aliss/organisations | Retrieve ALISS organisations
[**GetAlissServiceAreas**](ALISSAPI.md#GetAlissServiceAreas) | **Get** /aliss/service-areas | Retrieve ALISS service areas
[**GetAlissServicesByIds**](ALISSAPI.md#GetAlissServicesByIds) | **Get** /aliss/get-services/{service-ids} | Retrieve ALISS services by ID
[**SearchAlissServices**](ALISSAPI.md#SearchAlissServices) | **Get** /aliss/get-services/search | Search ALISS services



## CountAlissServices

> []AlissServiceCount CountAlissServices(ctx).XMrdScopes(xMrdScopes).Filters(filters).Execute()

Count matching ALISS services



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
	xMrdScopes := "aliss" // string | MRD service scope required for ALISS endpoints. (default to "aliss")
	filters := *openapiclient.NewSearchAlissServicesFiltersParameter() // SearchAlissServicesFiltersParameter | Structured filters used to search ALISS services. Supported datasets are services, organisations, categories, service_areas, locations, accessibility_features and community_groups. Each filter requires field, value and operator. Every filter except the final filter must also contain condition. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ALISSAPI.CountAlissServices(context.Background()).XMrdScopes(xMrdScopes).Filters(filters).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ALISSAPI.CountAlissServices``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CountAlissServices`: []AlissServiceCount
	fmt.Fprintf(os.Stdout, "Response from `ALISSAPI.CountAlissServices`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCountAlissServicesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for ALISS endpoints. | [default to &quot;aliss&quot;]
 **filters** | [**SearchAlissServicesFiltersParameter**](SearchAlissServicesFiltersParameter.md) | Structured filters used to search ALISS services. Supported datasets are services, organisations, categories, service_areas, locations, accessibility_features and community_groups. Each filter requires field, value and operator. Every filter except the final filter must also contain condition. | 

### Return type

[**[]AlissServiceCount**](AlissServiceCount.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAlissAccessibilityFeatures

> []AlissNamedSlugItem GetAlissAccessibilityFeatures(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve ALISS accessibility features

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
	xMrdScopes := "aliss" // string | MRD service scope required for ALISS endpoints. (default to "aliss")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ALISSAPI.GetAlissAccessibilityFeatures(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ALISSAPI.GetAlissAccessibilityFeatures``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAlissAccessibilityFeatures`: []AlissNamedSlugItem
	fmt.Fprintf(os.Stdout, "Response from `ALISSAPI.GetAlissAccessibilityFeatures`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetAlissAccessibilityFeaturesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for ALISS endpoints. | [default to &quot;aliss&quot;]

### Return type

[**[]AlissNamedSlugItem**](AlissNamedSlugItem.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAlissCategories

> []AlissNamedSlugItem GetAlissCategories(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve ALISS categories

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
	xMrdScopes := "aliss" // string | MRD service scope required for ALISS endpoints. (default to "aliss")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ALISSAPI.GetAlissCategories(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ALISSAPI.GetAlissCategories``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAlissCategories`: []AlissNamedSlugItem
	fmt.Fprintf(os.Stdout, "Response from `ALISSAPI.GetAlissCategories`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetAlissCategoriesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for ALISS endpoints. | [default to &quot;aliss&quot;]

### Return type

[**[]AlissNamedSlugItem**](AlissNamedSlugItem.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAlissCommunityGroups

> []AlissNamedSlugItem GetAlissCommunityGroups(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve ALISS community groups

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
	xMrdScopes := "aliss" // string | MRD service scope required for ALISS endpoints. (default to "aliss")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ALISSAPI.GetAlissCommunityGroups(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ALISSAPI.GetAlissCommunityGroups``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAlissCommunityGroups`: []AlissNamedSlugItem
	fmt.Fprintf(os.Stdout, "Response from `ALISSAPI.GetAlissCommunityGroups`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetAlissCommunityGroupsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for ALISS endpoints. | [default to &quot;aliss&quot;]

### Return type

[**[]AlissNamedSlugItem**](AlissNamedSlugItem.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAlissOrganisations

> []AlissNamedSlugItem GetAlissOrganisations(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve ALISS organisations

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
	xMrdScopes := "aliss" // string | MRD service scope required for ALISS endpoints. (default to "aliss")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ALISSAPI.GetAlissOrganisations(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ALISSAPI.GetAlissOrganisations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAlissOrganisations`: []AlissNamedSlugItem
	fmt.Fprintf(os.Stdout, "Response from `ALISSAPI.GetAlissOrganisations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetAlissOrganisationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for ALISS endpoints. | [default to &quot;aliss&quot;]

### Return type

[**[]AlissNamedSlugItem**](AlissNamedSlugItem.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAlissServiceAreas

> []AlissServiceAreaReference GetAlissServiceAreas(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve ALISS service areas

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
	xMrdScopes := "aliss" // string | MRD service scope required for ALISS endpoints. (default to "aliss")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ALISSAPI.GetAlissServiceAreas(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ALISSAPI.GetAlissServiceAreas``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAlissServiceAreas`: []AlissServiceAreaReference
	fmt.Fprintf(os.Stdout, "Response from `ALISSAPI.GetAlissServiceAreas`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetAlissServiceAreasRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for ALISS endpoints. | [default to &quot;aliss&quot;]

### Return type

[**[]AlissServiceAreaReference**](AlissServiceAreaReference.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetAlissServicesByIds

> []AlissService GetAlissServicesByIds(ctx, serviceIds).XMrdScopes(xMrdScopes).OrderBy(orderBy).Order(order).Geojson(geojson).Format(format).Execute()

Retrieve ALISS services by ID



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
	xMrdScopes := "aliss" // string | MRD service scope required for ALISS endpoints. (default to "aliss")
	serviceIds := "123,456" // string | One or more comma-separated ALISS service IDs.
	orderBy := "services.name" // string | Field used to order matching services. (optional) (default to "services.id")
	order := "ASC" // string | Direction used to order matching services. (optional) (default to "ASC")
	geojson := false // bool | Controls whether GeoJSON is included with service-area data. The API accepts true or false case-insensitively. (optional) (default to false)
	format := "JSON" // string | Response format. (optional) (default to "JSON")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ALISSAPI.GetAlissServicesByIds(context.Background(), serviceIds).XMrdScopes(xMrdScopes).OrderBy(orderBy).Order(order).Geojson(geojson).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ALISSAPI.GetAlissServicesByIds``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetAlissServicesByIds`: []AlissService
	fmt.Fprintf(os.Stdout, "Response from `ALISSAPI.GetAlissServicesByIds`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**serviceIds** | **string** | One or more comma-separated ALISS service IDs. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetAlissServicesByIdsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for ALISS endpoints. | [default to &quot;aliss&quot;]

 **orderBy** | **string** | Field used to order matching services. | [default to &quot;services.id&quot;]
 **order** | **string** | Direction used to order matching services. | [default to &quot;ASC&quot;]
 **geojson** | **bool** | Controls whether GeoJSON is included with service-area data. The API accepts true or false case-insensitively. | [default to false]
 **format** | **string** | Response format. | [default to &quot;JSON&quot;]

### Return type

[**[]AlissService**](AlissService.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/xml, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SearchAlissServices

> []AlissService SearchAlissServices(ctx).XMrdScopes(xMrdScopes).Filters(filters).OrderBy(orderBy).Order(order).Limit(limit).After(after).Before(before).Geojson(geojson).Format(format).Execute()

Search ALISS services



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
	xMrdScopes := "aliss" // string | MRD service scope required for ALISS endpoints. (default to "aliss")
	filters := *openapiclient.NewSearchAlissServicesFiltersParameter() // SearchAlissServicesFiltersParameter | Structured filters used to search ALISS services. Supported datasets are services, organisations, categories, service_areas, locations, accessibility_features and community_groups. Each filter requires field, value and operator. Every filter except the final filter must also contain condition. (optional)
	orderBy := "services.name" // string | Field used to order matching services. (optional) (default to "services.id")
	order := "ASC" // string | Direction used to order matching services. (optional) (default to "ASC")
	limit := int32(20) // int32 | Maximum number of services to return. The API defaults to 20 and rejects values greater than 100. (optional) (default to 20)
	after := "123" // string | Keyset pagination value used to retrieve records after the supplied position. Only alphanumeric characters, commas, hyphens, underscores and spaces are accepted. (optional)
	before := "456" // string | Keyset pagination value used to retrieve records before the supplied position. Only alphanumeric characters, commas, hyphens, underscores and spaces are accepted. (optional)
	geojson := false // bool | Controls whether GeoJSON is included with service-area data. The API accepts true or false case-insensitively. (optional) (default to false)
	format := "JSON" // string | Response format. (optional) (default to "JSON")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ALISSAPI.SearchAlissServices(context.Background()).XMrdScopes(xMrdScopes).Filters(filters).OrderBy(orderBy).Order(order).Limit(limit).After(after).Before(before).Geojson(geojson).Format(format).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ALISSAPI.SearchAlissServices``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SearchAlissServices`: []AlissService
	fmt.Fprintf(os.Stdout, "Response from `ALISSAPI.SearchAlissServices`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiSearchAlissServicesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for ALISS endpoints. | [default to &quot;aliss&quot;]
 **filters** | [**SearchAlissServicesFiltersParameter**](SearchAlissServicesFiltersParameter.md) | Structured filters used to search ALISS services. Supported datasets are services, organisations, categories, service_areas, locations, accessibility_features and community_groups. Each filter requires field, value and operator. Every filter except the final filter must also contain condition. | 
 **orderBy** | **string** | Field used to order matching services. | [default to &quot;services.id&quot;]
 **order** | **string** | Direction used to order matching services. | [default to &quot;ASC&quot;]
 **limit** | **int32** | Maximum number of services to return. The API defaults to 20 and rejects values greater than 100. | [default to 20]
 **after** | **string** | Keyset pagination value used to retrieve records after the supplied position. Only alphanumeric characters, commas, hyphens, underscores and spaces are accepted. | 
 **before** | **string** | Keyset pagination value used to retrieve records before the supplied position. Only alphanumeric characters, commas, hyphens, underscores and spaces are accepted. | 
 **geojson** | **bool** | Controls whether GeoJSON is included with service-area data. The API accepts true or false case-insensitively. | [default to false]
 **format** | **string** | Response format. | [default to &quot;JSON&quot;]

### Return type

[**[]AlissService**](AlissService.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/xml, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

