# MeasurementTypeResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MeasurementId** | **string** | Measurement types. | 
**MeasurementName** | **string** |  | 
**MeasurementGroup** | **string** |  | 
**MeasurementUnit** | **string** |  | 
**Error** | [**MeasurementsErrorDetails**](MeasurementsErrorDetails.md) |  | 

## Methods

### NewMeasurementTypeResult

`func NewMeasurementTypeResult(measurementId string, measurementName string, measurementGroup string, measurementUnit string, error_ MeasurementsErrorDetails, ) *MeasurementTypeResult`

NewMeasurementTypeResult instantiates a new MeasurementTypeResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMeasurementTypeResultWithDefaults

`func NewMeasurementTypeResultWithDefaults() *MeasurementTypeResult`

NewMeasurementTypeResultWithDefaults instantiates a new MeasurementTypeResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMeasurementId

`func (o *MeasurementTypeResult) GetMeasurementId() string`

GetMeasurementId returns the MeasurementId field if non-nil, zero value otherwise.

### GetMeasurementIdOk

`func (o *MeasurementTypeResult) GetMeasurementIdOk() (*string, bool)`

GetMeasurementIdOk returns a tuple with the MeasurementId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeasurementId

`func (o *MeasurementTypeResult) SetMeasurementId(v string)`

SetMeasurementId sets MeasurementId field to given value.


### GetMeasurementName

`func (o *MeasurementTypeResult) GetMeasurementName() string`

GetMeasurementName returns the MeasurementName field if non-nil, zero value otherwise.

### GetMeasurementNameOk

`func (o *MeasurementTypeResult) GetMeasurementNameOk() (*string, bool)`

GetMeasurementNameOk returns a tuple with the MeasurementName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeasurementName

`func (o *MeasurementTypeResult) SetMeasurementName(v string)`

SetMeasurementName sets MeasurementName field to given value.


### GetMeasurementGroup

`func (o *MeasurementTypeResult) GetMeasurementGroup() string`

GetMeasurementGroup returns the MeasurementGroup field if non-nil, zero value otherwise.

### GetMeasurementGroupOk

`func (o *MeasurementTypeResult) GetMeasurementGroupOk() (*string, bool)`

GetMeasurementGroupOk returns a tuple with the MeasurementGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeasurementGroup

`func (o *MeasurementTypeResult) SetMeasurementGroup(v string)`

SetMeasurementGroup sets MeasurementGroup field to given value.


### GetMeasurementUnit

`func (o *MeasurementTypeResult) GetMeasurementUnit() string`

GetMeasurementUnit returns the MeasurementUnit field if non-nil, zero value otherwise.

### GetMeasurementUnitOk

`func (o *MeasurementTypeResult) GetMeasurementUnitOk() (*string, bool)`

GetMeasurementUnitOk returns a tuple with the MeasurementUnit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeasurementUnit

`func (o *MeasurementTypeResult) SetMeasurementUnit(v string)`

SetMeasurementUnit sets MeasurementUnit field to given value.


### GetError

`func (o *MeasurementTypeResult) GetError() MeasurementsErrorDetails`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *MeasurementTypeResult) GetErrorOk() (*MeasurementsErrorDetails, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *MeasurementTypeResult) SetError(v MeasurementsErrorDetails)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


