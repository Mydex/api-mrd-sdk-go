# MeasurementGroupResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**MeasurementGroupName** | **string** |  | 
**MeasurementGroupDefinition** | **string** |  | 
**Error** | [**MeasurementsErrorDetails**](MeasurementsErrorDetails.md) |  | 

## Methods

### NewMeasurementGroupResult

`func NewMeasurementGroupResult(id string, measurementGroupName string, measurementGroupDefinition string, error_ MeasurementsErrorDetails, ) *MeasurementGroupResult`

NewMeasurementGroupResult instantiates a new MeasurementGroupResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMeasurementGroupResultWithDefaults

`func NewMeasurementGroupResultWithDefaults() *MeasurementGroupResult`

NewMeasurementGroupResultWithDefaults instantiates a new MeasurementGroupResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MeasurementGroupResult) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MeasurementGroupResult) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MeasurementGroupResult) SetId(v string)`

SetId sets Id field to given value.


### GetMeasurementGroupName

`func (o *MeasurementGroupResult) GetMeasurementGroupName() string`

GetMeasurementGroupName returns the MeasurementGroupName field if non-nil, zero value otherwise.

### GetMeasurementGroupNameOk

`func (o *MeasurementGroupResult) GetMeasurementGroupNameOk() (*string, bool)`

GetMeasurementGroupNameOk returns a tuple with the MeasurementGroupName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeasurementGroupName

`func (o *MeasurementGroupResult) SetMeasurementGroupName(v string)`

SetMeasurementGroupName sets MeasurementGroupName field to given value.


### GetMeasurementGroupDefinition

`func (o *MeasurementGroupResult) GetMeasurementGroupDefinition() string`

GetMeasurementGroupDefinition returns the MeasurementGroupDefinition field if non-nil, zero value otherwise.

### GetMeasurementGroupDefinitionOk

`func (o *MeasurementGroupResult) GetMeasurementGroupDefinitionOk() (*string, bool)`

GetMeasurementGroupDefinitionOk returns a tuple with the MeasurementGroupDefinition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMeasurementGroupDefinition

`func (o *MeasurementGroupResult) SetMeasurementGroupDefinition(v string)`

SetMeasurementGroupDefinition sets MeasurementGroupDefinition field to given value.


### GetError

`func (o *MeasurementGroupResult) GetError() MeasurementsErrorDetails`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *MeasurementGroupResult) GetErrorOk() (*MeasurementsErrorDetails, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *MeasurementGroupResult) SetError(v MeasurementsErrorDetails)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


