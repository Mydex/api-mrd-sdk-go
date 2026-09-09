# \MeasurementsAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetActivityType**](MeasurementsAPI.md#GetActivityType) | **Get** /measurements/activity-type/{id} | Retrieve an activity type by ID
[**GetActivityTypes**](MeasurementsAPI.md#GetActivityTypes) | **Get** /measurements/activity-type | Retrieve all activity types
[**GetBloodPressureMeasurement**](MeasurementsAPI.md#GetBloodPressureMeasurement) | **Get** /measurements/blood-pressure-measurement/{id} | Retrieve a blood pressure measurement type by ID
[**GetBloodPressureMeasurements**](MeasurementsAPI.md#GetBloodPressureMeasurements) | **Get** /measurements/blood-pressure-measurement | Retrieve all blood pressure measurement types
[**GetBloodSpecimenSource**](MeasurementsAPI.md#GetBloodSpecimenSource) | **Get** /measurements/blood-specimen-source/{id} | Retrieve a blood specimen source by ID
[**GetBloodSpecimenSources**](MeasurementsAPI.md#GetBloodSpecimenSources) | **Get** /measurements/blood-specimen-source | Retrieve all blood specimen sources
[**GetBodyPosition**](MeasurementsAPI.md#GetBodyPosition) | **Get** /measurements/body-position/{id} | Retrieve a body position by ID
[**GetBodyPositions**](MeasurementsAPI.md#GetBodyPositions) | **Get** /measurements/body-position | Retrieve all body positions
[**GetBodyTemperatureLocation**](MeasurementsAPI.md#GetBodyTemperatureLocation) | **Get** /measurements/body-temperature-location/{id} | Retrieve a body temperature location by ID
[**GetBodyTemperatureLocations**](MeasurementsAPI.md#GetBodyTemperatureLocations) | **Get** /measurements/body-temperature-location | Retrieve all body temperature locations
[**GetCervicalDilation**](MeasurementsAPI.md#GetCervicalDilation) | **Get** /measurements/cervical-dilation/{id} | Retrieve a cervical dilation by ID
[**GetCervicalDilations**](MeasurementsAPI.md#GetCervicalDilations) | **Get** /measurements/cervical-dilation | Retrieve all cervical dilations
[**GetCervicalFirmness**](MeasurementsAPI.md#GetCervicalFirmness) | **Get** /measurements/cervical-firmness/{id} | Retrieve a cervical firmness value by ID
[**GetCervicalFirmnessValues**](MeasurementsAPI.md#GetCervicalFirmnessValues) | **Get** /measurements/cervical-firmness | Retrieve all cervical firmness values
[**GetCervicalMucusAmount**](MeasurementsAPI.md#GetCervicalMucusAmount) | **Get** /measurements/cervical-mucus-amount/{id} | Retrieve a cervical mucus amount by ID
[**GetCervicalMucusAmounts**](MeasurementsAPI.md#GetCervicalMucusAmounts) | **Get** /measurements/cervical-mucus-amount | Retrieve all cervical mucus amounts
[**GetCervicalMucusTexture**](MeasurementsAPI.md#GetCervicalMucusTexture) | **Get** /measurements/cervical-mucus-texture/{id} | Retrieve a cervical mucus texture by ID
[**GetCervicalMucusTextures**](MeasurementsAPI.md#GetCervicalMucusTextures) | **Get** /measurements/cervical-mucus-texture | Retrieve all cervical mucus textures
[**GetCervicalPosition**](MeasurementsAPI.md#GetCervicalPosition) | **Get** /measurements/cervical-position/{id} | Retrieve a cervical position by ID
[**GetCervicalPositions**](MeasurementsAPI.md#GetCervicalPositions) | **Get** /measurements/cervical-position | Retrieve all cervical positions
[**GetExerciseTypeByName**](MeasurementsAPI.md#GetExerciseTypeByName) | **Get** /measurements/exercise-type/{exercise_type_name} | Retrieve an exercise type by name
[**GetExerciseTypes**](MeasurementsAPI.md#GetExerciseTypes) | **Get** /measurements/exercise-type | Retrieve all exercise types
[**GetMealType**](MeasurementsAPI.md#GetMealType) | **Get** /measurements/meal-type/{id} | Retrieve a meal type by ID
[**GetMealTypes**](MeasurementsAPI.md#GetMealTypes) | **Get** /measurements/meal-type | Retrieve all meal types
[**GetMeasurementGroup**](MeasurementsAPI.md#GetMeasurementGroup) | **Get** /measurements/groups/{id} | Retrieve a measurement group by ID
[**GetMeasurementGroups**](MeasurementsAPI.md#GetMeasurementGroups) | **Get** /measurements/groups | Retrieve all measurement groups
[**GetMeasurementType**](MeasurementsAPI.md#GetMeasurementType) | **Get** /measurements/types/{id} | Retrieve a measurement type by ID
[**GetMeasurementTypes**](MeasurementsAPI.md#GetMeasurementTypes) | **Get** /measurements/types | Retrieve all measurement types
[**GetMeasurementUnit**](MeasurementsAPI.md#GetMeasurementUnit) | **Get** /measurements/units/{id} | Retrieve a unit of measure by ID
[**GetMeasurementUnits**](MeasurementsAPI.md#GetMeasurementUnits) | **Get** /measurements/units | Retrieve all units of measure
[**GetResistanceType**](MeasurementsAPI.md#GetResistanceType) | **Get** /measurements/resistance-type/{id} | Retrieve a resistance type by ID
[**GetResistanceTypes**](MeasurementsAPI.md#GetResistanceTypes) | **Get** /measurements/resistance-type | Retrieve all resistance types
[**GetSleepSegmentType**](MeasurementsAPI.md#GetSleepSegmentType) | **Get** /measurements/sleep-segment-type/{id} | Retrieve a sleep segment type by ID
[**GetSleepSegmentTypes**](MeasurementsAPI.md#GetSleepSegmentTypes) | **Get** /measurements/sleep-segment-type | Retrieve all sleep segment types
[**GetTemporalRelationToMeal**](MeasurementsAPI.md#GetTemporalRelationToMeal) | **Get** /measurements/temporal-relation-to-meal/{id} | Retrieve a temporal relation to meals by ID
[**GetTemporalRelationToSleep**](MeasurementsAPI.md#GetTemporalRelationToSleep) | **Get** /measurements/temporal-relation-to-sleep/{id} | Retrieve a temporal relation to sleep by ID
[**GetTemporalRelationsToMeal**](MeasurementsAPI.md#GetTemporalRelationsToMeal) | **Get** /measurements/temporal-relation-to-meal | Retrieve all temporal relations to meals
[**GetTemporalRelationsToSleep**](MeasurementsAPI.md#GetTemporalRelationsToSleep) | **Get** /measurements/temporal-relation-to-sleep | Retrieve all temporal relations to sleep



## GetActivityType

> MeasurementActivityTypeResult GetActivityType(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve an activity type by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetActivityType(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetActivityType``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetActivityType`: MeasurementActivityTypeResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetActivityType`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetActivityTypeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementActivityTypeResult**](MeasurementActivityTypeResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetActivityTypes

> MeasurementActivityTypesResult GetActivityTypes(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all activity types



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetActivityTypes(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetActivityTypes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetActivityTypes`: MeasurementActivityTypesResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetActivityTypes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetActivityTypesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementActivityTypesResult**](MeasurementActivityTypesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBloodPressureMeasurement

> MeasurementBloodPressureMeasurementResult GetBloodPressureMeasurement(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a blood pressure measurement type by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetBloodPressureMeasurement(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetBloodPressureMeasurement``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBloodPressureMeasurement`: MeasurementBloodPressureMeasurementResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetBloodPressureMeasurement`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBloodPressureMeasurementRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementBloodPressureMeasurementResult**](MeasurementBloodPressureMeasurementResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBloodPressureMeasurements

> MeasurementBloodPressureMeasurementsResult GetBloodPressureMeasurements(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all blood pressure measurement types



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetBloodPressureMeasurements(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetBloodPressureMeasurements``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBloodPressureMeasurements`: MeasurementBloodPressureMeasurementsResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetBloodPressureMeasurements`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetBloodPressureMeasurementsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementBloodPressureMeasurementsResult**](MeasurementBloodPressureMeasurementsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBloodSpecimenSource

> MeasurementBloodSpecimenSourceResult GetBloodSpecimenSource(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a blood specimen source by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetBloodSpecimenSource(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetBloodSpecimenSource``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBloodSpecimenSource`: MeasurementBloodSpecimenSourceResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetBloodSpecimenSource`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBloodSpecimenSourceRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementBloodSpecimenSourceResult**](MeasurementBloodSpecimenSourceResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBloodSpecimenSources

> MeasurementBloodSpecimenSourcesResult GetBloodSpecimenSources(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all blood specimen sources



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetBloodSpecimenSources(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetBloodSpecimenSources``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBloodSpecimenSources`: MeasurementBloodSpecimenSourcesResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetBloodSpecimenSources`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetBloodSpecimenSourcesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementBloodSpecimenSourcesResult**](MeasurementBloodSpecimenSourcesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBodyPosition

> MeasurementBodyPositionResult GetBodyPosition(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a body position by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetBodyPosition(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetBodyPosition``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBodyPosition`: MeasurementBodyPositionResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetBodyPosition`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBodyPositionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementBodyPositionResult**](MeasurementBodyPositionResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBodyPositions

> MeasurementBodyPositionsResult GetBodyPositions(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all body positions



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetBodyPositions(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetBodyPositions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBodyPositions`: MeasurementBodyPositionsResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetBodyPositions`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetBodyPositionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementBodyPositionsResult**](MeasurementBodyPositionsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBodyTemperatureLocation

> MeasurementBodyTemperatureLocationResult GetBodyTemperatureLocation(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a body temperature location by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetBodyTemperatureLocation(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetBodyTemperatureLocation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBodyTemperatureLocation`: MeasurementBodyTemperatureLocationResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetBodyTemperatureLocation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetBodyTemperatureLocationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementBodyTemperatureLocationResult**](MeasurementBodyTemperatureLocationResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetBodyTemperatureLocations

> MeasurementBodyTemperatureLocationsResult GetBodyTemperatureLocations(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all body temperature locations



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetBodyTemperatureLocations(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetBodyTemperatureLocations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetBodyTemperatureLocations`: MeasurementBodyTemperatureLocationsResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetBodyTemperatureLocations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetBodyTemperatureLocationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementBodyTemperatureLocationsResult**](MeasurementBodyTemperatureLocationsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCervicalDilation

> MeasurementCervicalDilationResult GetCervicalDilation(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a cervical dilation by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetCervicalDilation(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetCervicalDilation``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCervicalDilation`: MeasurementCervicalDilationResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetCervicalDilation`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCervicalDilationRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementCervicalDilationResult**](MeasurementCervicalDilationResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCervicalDilations

> MeasurementCervicalDilationsResult GetCervicalDilations(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all cervical dilations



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetCervicalDilations(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetCervicalDilations``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCervicalDilations`: MeasurementCervicalDilationsResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetCervicalDilations`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetCervicalDilationsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementCervicalDilationsResult**](MeasurementCervicalDilationsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCervicalFirmness

> MeasurementCervicalFirmnessResult GetCervicalFirmness(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a cervical firmness value by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetCervicalFirmness(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetCervicalFirmness``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCervicalFirmness`: MeasurementCervicalFirmnessResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetCervicalFirmness`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCervicalFirmnessRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementCervicalFirmnessResult**](MeasurementCervicalFirmnessResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCervicalFirmnessValues

> MeasurementCervicalFirmnessValuesResult GetCervicalFirmnessValues(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all cervical firmness values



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetCervicalFirmnessValues(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetCervicalFirmnessValues``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCervicalFirmnessValues`: MeasurementCervicalFirmnessValuesResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetCervicalFirmnessValues`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetCervicalFirmnessValuesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementCervicalFirmnessValuesResult**](MeasurementCervicalFirmnessValuesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCervicalMucusAmount

> MeasurementCervicalMucusAmountResult GetCervicalMucusAmount(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a cervical mucus amount by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetCervicalMucusAmount(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetCervicalMucusAmount``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCervicalMucusAmount`: MeasurementCervicalMucusAmountResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetCervicalMucusAmount`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCervicalMucusAmountRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementCervicalMucusAmountResult**](MeasurementCervicalMucusAmountResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCervicalMucusAmounts

> MeasurementCervicalMucusAmountsResult GetCervicalMucusAmounts(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all cervical mucus amounts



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetCervicalMucusAmounts(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetCervicalMucusAmounts``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCervicalMucusAmounts`: MeasurementCervicalMucusAmountsResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetCervicalMucusAmounts`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetCervicalMucusAmountsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementCervicalMucusAmountsResult**](MeasurementCervicalMucusAmountsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCervicalMucusTexture

> MeasurementCervicalMucusTextureResult GetCervicalMucusTexture(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a cervical mucus texture by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetCervicalMucusTexture(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetCervicalMucusTexture``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCervicalMucusTexture`: MeasurementCervicalMucusTextureResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetCervicalMucusTexture`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCervicalMucusTextureRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementCervicalMucusTextureResult**](MeasurementCervicalMucusTextureResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCervicalMucusTextures

> MeasurementCervicalMucusTexturesResult GetCervicalMucusTextures(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all cervical mucus textures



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetCervicalMucusTextures(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetCervicalMucusTextures``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCervicalMucusTextures`: MeasurementCervicalMucusTexturesResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetCervicalMucusTextures`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetCervicalMucusTexturesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementCervicalMucusTexturesResult**](MeasurementCervicalMucusTexturesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCervicalPosition

> MeasurementCervicalPositionResult GetCervicalPosition(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a cervical position by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetCervicalPosition(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetCervicalPosition``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCervicalPosition`: MeasurementCervicalPositionResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetCervicalPosition`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetCervicalPositionRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementCervicalPositionResult**](MeasurementCervicalPositionResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetCervicalPositions

> MeasurementCervicalPositionsResult GetCervicalPositions(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all cervical positions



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetCervicalPositions(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetCervicalPositions``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetCervicalPositions`: MeasurementCervicalPositionsResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetCervicalPositions`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetCervicalPositionsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementCervicalPositionsResult**](MeasurementCervicalPositionsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetExerciseTypeByName

> MeasurementExerciseTypeResult GetExerciseTypeByName(ctx, exerciseTypeName).XMrdScopes(xMrdScopes).Execute()

Retrieve an exercise type by name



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	exerciseTypeName := "Running" // string | Exercise type name used to retrieve a specific exercise-type record.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetExerciseTypeByName(context.Background(), exerciseTypeName).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetExerciseTypeByName``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetExerciseTypeByName`: MeasurementExerciseTypeResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetExerciseTypeByName`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**exerciseTypeName** | **string** | Exercise type name used to retrieve a specific exercise-type record. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetExerciseTypeByNameRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementExerciseTypeResult**](MeasurementExerciseTypeResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetExerciseTypes

> MeasurementExerciseTypesResult GetExerciseTypes(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all exercise types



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetExerciseTypes(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetExerciseTypes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetExerciseTypes`: MeasurementExerciseTypesResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetExerciseTypes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetExerciseTypesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementExerciseTypesResult**](MeasurementExerciseTypesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMealType

> MeasurementMealTypeResult GetMealType(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a meal type by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetMealType(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetMealType``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMealType`: MeasurementMealTypeResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetMealType`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMealTypeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementMealTypeResult**](MeasurementMealTypeResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMealTypes

> MeasurementMealTypesResult GetMealTypes(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all meal types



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetMealTypes(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetMealTypes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMealTypes`: MeasurementMealTypesResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetMealTypes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetMealTypesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementMealTypesResult**](MeasurementMealTypesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMeasurementGroup

> MeasurementGroupResult GetMeasurementGroup(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a measurement group by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetMeasurementGroup(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetMeasurementGroup``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMeasurementGroup`: MeasurementGroupResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetMeasurementGroup`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMeasurementGroupRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementGroupResult**](MeasurementGroupResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMeasurementGroups

> MeasurementGroupsResult GetMeasurementGroups(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all measurement groups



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetMeasurementGroups(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetMeasurementGroups``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMeasurementGroups`: MeasurementGroupsResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetMeasurementGroups`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetMeasurementGroupsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementGroupsResult**](MeasurementGroupsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMeasurementType

> MeasurementTypeResult GetMeasurementType(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a measurement type by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetMeasurementType(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetMeasurementType``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMeasurementType`: MeasurementTypeResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetMeasurementType`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMeasurementTypeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementTypeResult**](MeasurementTypeResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMeasurementTypes

> MeasurementTypesResult GetMeasurementTypes(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all measurement types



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetMeasurementTypes(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetMeasurementTypes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMeasurementTypes`: MeasurementTypesResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetMeasurementTypes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetMeasurementTypesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementTypesResult**](MeasurementTypesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMeasurementUnit

> MeasurementUnitResult GetMeasurementUnit(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a unit of measure by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetMeasurementUnit(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetMeasurementUnit``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMeasurementUnit`: MeasurementUnitResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetMeasurementUnit`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetMeasurementUnitRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementUnitResult**](MeasurementUnitResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetMeasurementUnits

> MeasurementUnitsResult GetMeasurementUnits(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all units of measure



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetMeasurementUnits(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetMeasurementUnits``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetMeasurementUnits`: MeasurementUnitsResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetMeasurementUnits`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetMeasurementUnitsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementUnitsResult**](MeasurementUnitsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetResistanceType

> MeasurementResistanceTypeResult GetResistanceType(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a resistance type by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetResistanceType(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetResistanceType``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetResistanceType`: MeasurementResistanceTypeResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetResistanceType`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetResistanceTypeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementResistanceTypeResult**](MeasurementResistanceTypeResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetResistanceTypes

> MeasurementResistanceTypesResult GetResistanceTypes(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all resistance types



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetResistanceTypes(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetResistanceTypes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetResistanceTypes`: MeasurementResistanceTypesResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetResistanceTypes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetResistanceTypesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementResistanceTypesResult**](MeasurementResistanceTypesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSleepSegmentType

> MeasurementSleepSegmentTypeResult GetSleepSegmentType(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a sleep segment type by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetSleepSegmentType(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetSleepSegmentType``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSleepSegmentType`: MeasurementSleepSegmentTypeResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetSleepSegmentType`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetSleepSegmentTypeRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementSleepSegmentTypeResult**](MeasurementSleepSegmentTypeResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetSleepSegmentTypes

> MeasurementSleepSegmentTypesResult GetSleepSegmentTypes(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all sleep segment types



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetSleepSegmentTypes(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetSleepSegmentTypes``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetSleepSegmentTypes`: MeasurementSleepSegmentTypesResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetSleepSegmentTypes`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetSleepSegmentTypesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementSleepSegmentTypesResult**](MeasurementSleepSegmentTypesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetTemporalRelationToMeal

> MeasurementTemporalRelationToMealResult GetTemporalRelationToMeal(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a temporal relation to meals by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetTemporalRelationToMeal(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetTemporalRelationToMeal``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetTemporalRelationToMeal`: MeasurementTemporalRelationToMealResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetTemporalRelationToMeal`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetTemporalRelationToMealRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementTemporalRelationToMealResult**](MeasurementTemporalRelationToMealResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetTemporalRelationToSleep

> MeasurementTemporalRelationToSleepResult GetTemporalRelationToSleep(ctx, id).XMrdScopes(xMrdScopes).Execute()

Retrieve a temporal relation to sleep by ID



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")
	id := int32(1) // int32 | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetTemporalRelationToSleep(context.Background(), id).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetTemporalRelationToSleep``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetTemporalRelationToSleep`: MeasurementTemporalRelationToSleepResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetTemporalRelationToSleep`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **int32** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetTemporalRelationToSleepRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]


### Return type

[**MeasurementTemporalRelationToSleepResult**](MeasurementTemporalRelationToSleepResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetTemporalRelationsToMeal

> MeasurementTemporalRelationsToMealResult GetTemporalRelationsToMeal(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all temporal relations to meals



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetTemporalRelationsToMeal(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetTemporalRelationsToMeal``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetTemporalRelationsToMeal`: MeasurementTemporalRelationsToMealResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetTemporalRelationsToMeal`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetTemporalRelationsToMealRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementTemporalRelationsToMealResult**](MeasurementTemporalRelationsToMealResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetTemporalRelationsToSleep

> MeasurementTemporalRelationsToSleepResult GetTemporalRelationsToSleep(ctx).XMrdScopes(xMrdScopes).Execute()

Retrieve all temporal relations to sleep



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
	xMrdScopes := "measurements" // string | MRD service scope required for Measurements endpoints. (default to "measurements")

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.MeasurementsAPI.GetTemporalRelationsToSleep(context.Background()).XMrdScopes(xMrdScopes).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `MeasurementsAPI.GetTemporalRelationsToSleep``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetTemporalRelationsToSleep`: MeasurementTemporalRelationsToSleepResult
	fmt.Fprintf(os.Stdout, "Response from `MeasurementsAPI.GetTemporalRelationsToSleep`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetTemporalRelationsToSleepRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **string** | MRD service scope required for Measurements endpoints. | [default to &quot;measurements&quot;]

### Return type

[**MeasurementTemporalRelationsToSleepResult**](MeasurementTemporalRelationsToSleepResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)

