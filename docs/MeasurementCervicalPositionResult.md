# MeasurementCervicalPositionResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**CervicalPositionId** | **string** |  | 
**Description** | **string** |  | 
**Error** | [**MeasurementsErrorDetails**](MeasurementsErrorDetails.md) |  | 

## Methods

### NewMeasurementCervicalPositionResult

`func NewMeasurementCervicalPositionResult(id string, cervicalPositionId string, description string, error_ MeasurementsErrorDetails, ) *MeasurementCervicalPositionResult`

NewMeasurementCervicalPositionResult instantiates a new MeasurementCervicalPositionResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMeasurementCervicalPositionResultWithDefaults

`func NewMeasurementCervicalPositionResultWithDefaults() *MeasurementCervicalPositionResult`

NewMeasurementCervicalPositionResultWithDefaults instantiates a new MeasurementCervicalPositionResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MeasurementCervicalPositionResult) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MeasurementCervicalPositionResult) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MeasurementCervicalPositionResult) SetId(v string)`

SetId sets Id field to given value.


### GetCervicalPositionId

`func (o *MeasurementCervicalPositionResult) GetCervicalPositionId() string`

GetCervicalPositionId returns the CervicalPositionId field if non-nil, zero value otherwise.

### GetCervicalPositionIdOk

`func (o *MeasurementCervicalPositionResult) GetCervicalPositionIdOk() (*string, bool)`

GetCervicalPositionIdOk returns a tuple with the CervicalPositionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCervicalPositionId

`func (o *MeasurementCervicalPositionResult) SetCervicalPositionId(v string)`

SetCervicalPositionId sets CervicalPositionId field to given value.


### GetDescription

`func (o *MeasurementCervicalPositionResult) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *MeasurementCervicalPositionResult) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *MeasurementCervicalPositionResult) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetError

`func (o *MeasurementCervicalPositionResult) GetError() MeasurementsErrorDetails`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *MeasurementCervicalPositionResult) GetErrorOk() (*MeasurementsErrorDetails, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *MeasurementCervicalPositionResult) SetError(v MeasurementsErrorDetails)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


