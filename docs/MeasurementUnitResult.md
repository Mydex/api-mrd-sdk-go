# MeasurementUnitResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Unit** | **string** |  | 
**Definition** | **string** |  | 
**Error** | [**MeasurementsErrorDetails**](MeasurementsErrorDetails.md) |  | 

## Methods

### NewMeasurementUnitResult

`func NewMeasurementUnitResult(id string, unit string, definition string, error_ MeasurementsErrorDetails, ) *MeasurementUnitResult`

NewMeasurementUnitResult instantiates a new MeasurementUnitResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMeasurementUnitResultWithDefaults

`func NewMeasurementUnitResultWithDefaults() *MeasurementUnitResult`

NewMeasurementUnitResultWithDefaults instantiates a new MeasurementUnitResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MeasurementUnitResult) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MeasurementUnitResult) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MeasurementUnitResult) SetId(v string)`

SetId sets Id field to given value.


### GetUnit

`func (o *MeasurementUnitResult) GetUnit() string`

GetUnit returns the Unit field if non-nil, zero value otherwise.

### GetUnitOk

`func (o *MeasurementUnitResult) GetUnitOk() (*string, bool)`

GetUnitOk returns a tuple with the Unit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnit

`func (o *MeasurementUnitResult) SetUnit(v string)`

SetUnit sets Unit field to given value.


### GetDefinition

`func (o *MeasurementUnitResult) GetDefinition() string`

GetDefinition returns the Definition field if non-nil, zero value otherwise.

### GetDefinitionOk

`func (o *MeasurementUnitResult) GetDefinitionOk() (*string, bool)`

GetDefinitionOk returns a tuple with the Definition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefinition

`func (o *MeasurementUnitResult) SetDefinition(v string)`

SetDefinition sets Definition field to given value.


### GetError

`func (o *MeasurementUnitResult) GetError() MeasurementsErrorDetails`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *MeasurementUnitResult) GetErrorOk() (*MeasurementsErrorDetails, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *MeasurementUnitResult) SetError(v MeasurementsErrorDetails)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


