# \ValidationsAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetValidationLookupValues**](ValidationsAPI.md#GetValidationLookupValues) | **Get** /validations/lookup/{field_name} | Retrieve allowed values for a lookup field
[**GetValidationMdsAllDatasetsAndFields**](ValidationsAPI.md#GetValidationMdsAllDatasetsAndFields) | **Get** /validations/mds/all-datasets-and-fields | Retrieve all MDS datasets with extended field information
[**GetValidationMdsDatasetFieldTypes**](ValidationsAPI.md#GetValidationMdsDatasetFieldTypes) | **Get** /validations/mds/dataset/{dataset}/fieldtypes | Retrieve field types for an MDS dataset
[**GetValidationMdsDatasetFields**](ValidationsAPI.md#GetValidationMdsDatasetFields) | **Get** /validations/mds/dataset/{dataset} | Retrieve full field definitions for an MDS dataset
[**GetValidationMdsDatasets**](ValidationsAPI.md#GetValidationMdsDatasets) | **Get** /validations/mds/datasets | Retrieve MDS datasets
[**GetValidationMdsDatasetsAndFields**](ValidationsAPI.md#GetValidationMdsDatasetsAndFields) | **Get** /validations/mds/datasets-and-fields | Retrieve MDS datasets and basic field information
[**GetValidationMdsDatasetsByOneStatus**](ValidationsAPI.md#GetValidationMdsDatasetsByOneStatus) | **Get** /validations/mds/datasets/{status1} | Retrieve MDS datasets by one status
[**GetValidationMdsDatasetsByThreeStatuses**](ValidationsAPI.md#GetValidationMdsDatasetsByThreeStatuses) | **Get** /validations/mds/datasets/{status1}/{status2}/{status3} | Retrieve MDS datasets by three statuses
[**GetValidationMdsDatasetsByTwoStatuses**](ValidationsAPI.md#GetValidationMdsDatasetsByTwoStatuses) | **Get** /validations/mds/datasets/{status1}/{status2} | Retrieve MDS datasets by two statuses
[**GetValidationMdsDatasetsByType**](ValidationsAPI.md#GetValidationMdsDatasetsByType) | **Get** /validations/mds/datasets/type/{type} | Retrieve MDS datasets by type
[**GetValidationMdsFieldType**](ValidationsAPI.md#GetValidationMdsFieldType) | **Get** /validations/mds/field/type/{field} | Retrieve an MDS field&#39;s data type
[**GetValidationMdsSummary**](ValidationsAPI.md#GetValidationMdsSummary) | **Get** /validations/mds/summary | Retrieve an MDS summary
[**GetValidationMtsFeatureByName**](ValidationsAPI.md#GetValidationMtsFeatureByName) | **Get** /validations/mts/features/{feature} | Retrieve an MTS feature by name
[**GetValidationMtsFeatures**](ValidationsAPI.md#GetValidationMtsFeatures) | **Get** /validations/mts/features | Retrieve all MTS features
[**GetValidationMtsFeaturesByGroup**](ValidationsAPI.md#GetValidationMtsFeaturesByGroup) | **Get** /validations/mts/features/group/{group} | Retrieve MTS features by group
[**GetValidationMtsTemplateByModule**](ValidationsAPI.md#GetValidationMtsTemplateByModule) | **Get** /validations/mts/templates/{template}/{module} | Retrieve an MTS template module
[**GetValidationMtsTemplateByName**](ValidationsAPI.md#GetValidationMtsTemplateByName) | **Get** /validations/mts/templates/{template} | Retrieve MTS template records by template name
[**GetValidationMtsTemplateBySubsection**](ValidationsAPI.md#GetValidationMtsTemplateBySubsection) | **Get** /validations/mts/templates/{template}/{module}/{subsection} | Retrieve an MTS template subsection
[**GetValidationMtsTemplates**](ValidationsAPI.md#GetValidationMtsTemplates) | **Get** /validations/mts/templates | Retrieve all MTS template records
[**SearchValidationMdsFields**](ValidationsAPI.md#SearchValidationMdsFields) | **Get** /validations/mds/search/{search} | Search MDS field names
[**ValidateLookupValue**](ValidationsAPI.md#ValidateLookupValue) | **Get** /validations/lookup/{field_name}/{user_input} | Validate a value against a lookup field



## GetValidationLookupValues

> LookupAllowedValuesResponse GetValidationLookupValues(ctx, fieldName).Execute()

Retrieve allowed values for a lookup field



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
	fieldName := "gender" // string | Supported validation lookup field. Only lookup datasets currently intended to provide useful values through the Validations API are exposed here.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationLookupValues(context.Background(), fieldName).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationLookupValues``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationLookupValues`: LookupAllowedValuesResponse
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationLookupValues`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**fieldName** | **string** | Supported validation lookup field. Only lookup datasets currently intended to provide useful values through the Validations API are exposed here. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationLookupValuesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**LookupAllowedValuesResponse**](LookupAllowedValuesResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMdsAllDatasetsAndFields

> map[string][]MdsAllDatasetWithFields GetValidationMdsAllDatasetsAndFields(ctx).Execute()

Retrieve all MDS datasets with extended field information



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMdsAllDatasetsAndFields(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMdsAllDatasetsAndFields``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMdsAllDatasetsAndFields`: map[string][]MdsAllDatasetWithFields
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMdsAllDatasetsAndFields`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMdsAllDatasetsAndFieldsRequest struct via the builder pattern


### Return type

[**map[string][]MdsAllDatasetWithFields**](array.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMdsDatasetFieldTypes

> map[string]MdsFieldType GetValidationMdsDatasetFieldTypes(ctx, dataset).Execute()

Retrieve field types for an MDS dataset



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
	dataset := "ds_employment" // string | MDS dataset machine name.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMdsDatasetFieldTypes(context.Background(), dataset).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMdsDatasetFieldTypes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMdsDatasetFieldTypes`: map[string]MdsFieldType
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMdsDatasetFieldTypes`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**dataset** | **string** | MDS dataset machine name. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMdsDatasetFieldTypesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**map[string]MdsFieldType**](MdsFieldType.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMdsDatasetFields

> map[string]MdsFieldDetails GetValidationMdsDatasetFields(ctx, dataset).Execute()

Retrieve full field definitions for an MDS dataset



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
	dataset := "ds_employment" // string | MDS dataset machine name.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMdsDatasetFields(context.Background(), dataset).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMdsDatasetFields``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMdsDatasetFields`: map[string]MdsFieldDetails
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMdsDatasetFields`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**dataset** | **string** | MDS dataset machine name. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMdsDatasetFieldsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**map[string]MdsFieldDetails**](MdsFieldDetails.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMdsDatasets

> []MdsDatasetSummary GetValidationMdsDatasets(ctx).Execute()

Retrieve MDS datasets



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMdsDatasets(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMdsDatasets``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMdsDatasets`: []MdsDatasetSummary
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMdsDatasets`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMdsDatasetsRequest struct via the builder pattern


### Return type

[**[]MdsDatasetSummary**](MdsDatasetSummary.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMdsDatasetsAndFields

> map[string][]MdsDatasetWithFields GetValidationMdsDatasetsAndFields(ctx).Execute()

Retrieve MDS datasets and basic field information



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMdsDatasetsAndFields(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMdsDatasetsAndFields``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMdsDatasetsAndFields`: map[string][]MdsDatasetWithFields
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMdsDatasetsAndFields`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMdsDatasetsAndFieldsRequest struct via the builder pattern


### Return type

[**map[string][]MdsDatasetWithFields**](array.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMdsDatasetsByOneStatus

> []MdsDatasetSummary GetValidationMdsDatasetsByOneStatus(ctx, status1).Execute()

Retrieve MDS datasets by one status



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
	status1 := "Live" // string | First MDS dataset status to include.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMdsDatasetsByOneStatus(context.Background(), status1).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMdsDatasetsByOneStatus``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMdsDatasetsByOneStatus`: []MdsDatasetSummary
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMdsDatasetsByOneStatus`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**status1** | **string** | First MDS dataset status to include. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMdsDatasetsByOneStatusRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]MdsDatasetSummary**](MdsDatasetSummary.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMdsDatasetsByThreeStatuses

> []MdsDatasetSummary GetValidationMdsDatasetsByThreeStatuses(ctx, status1, status2, status3).Execute()

Retrieve MDS datasets by three statuses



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
	status1 := "Live" // string | First MDS dataset status to include.
	status2 := "Implement" // string | Second MDS dataset status to include.
	status3 := "Hold" // string | Third MDS dataset status to include.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMdsDatasetsByThreeStatuses(context.Background(), status1, status2, status3).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMdsDatasetsByThreeStatuses``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMdsDatasetsByThreeStatuses`: []MdsDatasetSummary
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMdsDatasetsByThreeStatuses`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**status1** | **string** | First MDS dataset status to include. | 
**status2** | **string** | Second MDS dataset status to include. | 
**status3** | **string** | Third MDS dataset status to include. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMdsDatasetsByThreeStatusesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**[]MdsDatasetSummary**](MdsDatasetSummary.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMdsDatasetsByTwoStatuses

> []MdsDatasetSummary GetValidationMdsDatasetsByTwoStatuses(ctx, status1, status2).Execute()

Retrieve MDS datasets by two statuses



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
	status1 := "Live" // string | First MDS dataset status to include.
	status2 := "Implement" // string | Second MDS dataset status to include.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMdsDatasetsByTwoStatuses(context.Background(), status1, status2).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMdsDatasetsByTwoStatuses``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMdsDatasetsByTwoStatuses`: []MdsDatasetSummary
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMdsDatasetsByTwoStatuses`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**status1** | **string** | First MDS dataset status to include. | 
**status2** | **string** | Second MDS dataset status to include. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMdsDatasetsByTwoStatusesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**[]MdsDatasetSummary**](MdsDatasetSummary.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMdsDatasetsByType

> []MdsDatasetSummary GetValidationMdsDatasetsByType(ctx, type_).Execute()

Retrieve MDS datasets by type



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
	type_ := "transactional" // string | Public dataset type. metadata maps to JSON-backed datasets and transactional maps to SQLite-backed datasets.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMdsDatasetsByType(context.Background(), type_).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMdsDatasetsByType``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMdsDatasetsByType`: []MdsDatasetSummary
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMdsDatasetsByType`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**type_** | **string** | Public dataset type. metadata maps to JSON-backed datasets and transactional maps to SQLite-backed datasets. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMdsDatasetsByTypeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]MdsDatasetSummary**](MdsDatasetSummary.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMdsFieldType

> MdsFieldTypeResponse GetValidationMdsFieldType(ctx, field).Execute()

Retrieve an MDS field's data type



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
	field := "field_country" // string | MDS field machine name.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMdsFieldType(context.Background(), field).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMdsFieldType``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMdsFieldType`: MdsFieldTypeResponse
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMdsFieldType`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**field** | **string** | MDS field machine name. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMdsFieldTypeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**MdsFieldTypeResponse**](MdsFieldTypeResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMdsSummary

> MdsSummaryResponse GetValidationMdsSummary(ctx).Execute()

Retrieve an MDS summary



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMdsSummary(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMdsSummary``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMdsSummary`: MdsSummaryResponse
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMdsSummary`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMdsSummaryRequest struct via the builder pattern


### Return type

[**MdsSummaryResponse**](MdsSummaryResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMtsFeatureByName

> []MtsFeatureRecord GetValidationMtsFeatureByName(ctx, feature).Execute()

Retrieve an MTS feature by name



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
	feature := "View Measurements" // string | Mydex Template System feature name. The endpoint matches this value against feature_name.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMtsFeatureByName(context.Background(), feature).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMtsFeatureByName``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMtsFeatureByName`: []MtsFeatureRecord
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMtsFeatureByName`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**feature** | **string** | Mydex Template System feature name. The endpoint matches this value against feature_name. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMtsFeatureByNameRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]MtsFeatureRecord**](MtsFeatureRecord.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMtsFeatures

> []MtsFeatureRecord GetValidationMtsFeatures(ctx).Execute()

Retrieve all MTS features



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMtsFeatures(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMtsFeatures``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMtsFeatures`: []MtsFeatureRecord
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMtsFeatures`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMtsFeaturesRequest struct via the builder pattern


### Return type

[**[]MtsFeatureRecord**](MtsFeatureRecord.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMtsFeaturesByGroup

> []MtsFeatureRecord GetValidationMtsFeaturesByGroup(ctx, group).Execute()

Retrieve MTS features by group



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
	group := "Measurements" // string | Mydex Template System feature group name. The endpoint matches this value against feature_group.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMtsFeaturesByGroup(context.Background(), group).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMtsFeaturesByGroup``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMtsFeaturesByGroup`: []MtsFeatureRecord
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMtsFeaturesByGroup`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**group** | **string** | Mydex Template System feature group name. The endpoint matches this value against feature_group. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMtsFeaturesByGroupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]MtsFeatureRecord**](MtsFeatureRecord.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMtsTemplateByModule

> []MtsTemplateRecord GetValidationMtsTemplateByModule(ctx, template, module).Execute()

Retrieve an MTS template module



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
	template := "About Me" // string | Mydex Template System template name. The endpoint matches this value against template_name.
	module := "This is Me" // string | Mydex Template System module name. The endpoint matches this value against module_name.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMtsTemplateByModule(context.Background(), template, module).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMtsTemplateByModule``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMtsTemplateByModule`: []MtsTemplateRecord
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMtsTemplateByModule`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**template** | **string** | Mydex Template System template name. The endpoint matches this value against template_name. | 
**module** | **string** | Mydex Template System module name. The endpoint matches this value against module_name. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMtsTemplateByModuleRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**[]MtsTemplateRecord**](MtsTemplateRecord.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMtsTemplateByName

> []MtsTemplateRecord GetValidationMtsTemplateByName(ctx, template).Execute()

Retrieve MTS template records by template name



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
	template := "About Me" // string | Mydex Template System template name. The endpoint matches this value against template_name.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMtsTemplateByName(context.Background(), template).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMtsTemplateByName``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMtsTemplateByName`: []MtsTemplateRecord
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMtsTemplateByName`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**template** | **string** | Mydex Template System template name. The endpoint matches this value against template_name. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMtsTemplateByNameRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**[]MtsTemplateRecord**](MtsTemplateRecord.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMtsTemplateBySubsection

> []MtsTemplateRecord GetValidationMtsTemplateBySubsection(ctx, template, module, subsection).Execute()

Retrieve an MTS template subsection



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
	template := "About Me" // string | Mydex Template System template name. The endpoint matches this value against template_name.
	module := "This is Me" // string | Mydex Template System module name. The endpoint matches this value against module_name.
	subsection := "Personal Details" // string | Mydex Template System module subsection name. The endpoint matches this value against module_subsection.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMtsTemplateBySubsection(context.Background(), template, module, subsection).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMtsTemplateBySubsection``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMtsTemplateBySubsection`: []MtsTemplateRecord
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMtsTemplateBySubsection`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**template** | **string** | Mydex Template System template name. The endpoint matches this value against template_name. | 
**module** | **string** | Mydex Template System module name. The endpoint matches this value against module_name. | 
**subsection** | **string** | Mydex Template System module subsection name. The endpoint matches this value against module_subsection. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMtsTemplateBySubsectionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**[]MtsTemplateRecord**](MtsTemplateRecord.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetValidationMtsTemplates

> []MtsTemplateRecord GetValidationMtsTemplates(ctx).Execute()

Retrieve all MTS template records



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.GetValidationMtsTemplates(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.GetValidationMtsTemplates``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetValidationMtsTemplates`: []MtsTemplateRecord
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.GetValidationMtsTemplates`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetValidationMtsTemplatesRequest struct via the builder pattern


### Return type

[**[]MtsTemplateRecord**](MtsTemplateRecord.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## SearchValidationMdsFields

> MdsFieldSearchResponse SearchValidationMdsFields(ctx, search).Execute()

Search MDS field names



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
	search := "birth" // string | Partial field machine name used to search published MDS fields.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.SearchValidationMdsFields(context.Background(), search).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.SearchValidationMdsFields``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `SearchValidationMdsFields`: MdsFieldSearchResponse
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.SearchValidationMdsFields`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**search** | **string** | Partial field machine name used to search published MDS fields. | 

### Other Parameters

Other parameters are passed through a pointer to a apiSearchValidationMdsFieldsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

[**MdsFieldSearchResponse**](MdsFieldSearchResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ValidateLookupValue

> LookupValidationResponse ValidateLookupValue(ctx, fieldName, userInput).Execute()

Validate a value against a lookup field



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
	fieldName := "gender" // string | Supported validation lookup field. Only lookup datasets currently intended to provide useful values through the Validations API are exposed here.
	userInput := "Female" // string | Value to validate against the allowed values associated with the requested lookup.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ValidationsAPI.ValidateLookupValue(context.Background(), fieldName, userInput).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ValidationsAPI.ValidateLookupValue``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ValidateLookupValue`: LookupValidationResponse
	fmt.Fprintf(os.Stdout, "Response from `ValidationsAPI.ValidateLookupValue`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**fieldName** | **string** | Supported validation lookup field. Only lookup datasets currently intended to provide useful values through the Validations API are exposed here. | 
**userInput** | **string** | Value to validate against the allowed values associated with the requested lookup. | 

### Other Parameters

Other parameters are passed through a pointer to a apiValidateLookupValueRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**LookupValidationResponse**](LookupValidationResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

