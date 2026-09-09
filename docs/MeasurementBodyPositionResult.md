# MeasurementBodyPositionResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**BodyPositionId** | **string** |  | 
**Description** | **string** |  | 
**Error** | [**MeasurementsErrorDetails**](MeasurementsErrorDetails.md) |  | 

## Methods

### NewMeasurementBodyPositionResult

`func NewMeasurementBodyPositionResult(id string, bodyPositionId string, description string, error_ MeasurementsErrorDetails, ) *MeasurementBodyPositionResult`

NewMeasurementBodyPositionResult instantiates a new MeasurementBodyPositionResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMeasurementBodyPositionResultWithDefaults

`func NewMeasurementBodyPositionResultWithDefaults() *MeasurementBodyPositionResult`

NewMeasurementBodyPositionResultWithDefaults instantiates a new MeasurementBodyPositionResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MeasurementBodyPositionResult) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MeasurementBodyPositionResult) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MeasurementBodyPositionResult) SetId(v string)`

SetId sets Id field to given value.


### GetBodyPositionId

`func (o *MeasurementBodyPositionResult) GetBodyPositionId() string`

GetBodyPositionId returns the BodyPositionId field if non-nil, zero value otherwise.

### GetBodyPositionIdOk

`func (o *MeasurementBodyPositionResult) GetBodyPositionIdOk() (*string, bool)`

GetBodyPositionIdOk returns a tuple with the BodyPositionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBodyPositionId

`func (o *MeasurementBodyPositionResult) SetBodyPositionId(v string)`

SetBodyPositionId sets BodyPositionId field to given value.


### GetDescription

`func (o *MeasurementBodyPositionResult) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *MeasurementBodyPositionResult) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *MeasurementBodyPositionResult) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetError

`func (o *MeasurementBodyPositionResult) GetError() MeasurementsErrorDetails`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *MeasurementBodyPositionResult) GetErrorOk() (*MeasurementsErrorDetails, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *MeasurementBodyPositionResult) SetError(v MeasurementsErrorDetails)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


