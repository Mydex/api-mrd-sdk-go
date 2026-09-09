# MeasurementActivityTypeResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**ActivityTypeId** | **string** |  | 
**Description** | **string** |  | 
**Error** | [**MeasurementsErrorDetails**](MeasurementsErrorDetails.md) |  | 

## Methods

### NewMeasurementActivityTypeResult

`func NewMeasurementActivityTypeResult(id string, activityTypeId string, description string, error_ MeasurementsErrorDetails, ) *MeasurementActivityTypeResult`

NewMeasurementActivityTypeResult instantiates a new MeasurementActivityTypeResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMeasurementActivityTypeResultWithDefaults

`func NewMeasurementActivityTypeResultWithDefaults() *MeasurementActivityTypeResult`

NewMeasurementActivityTypeResultWithDefaults instantiates a new MeasurementActivityTypeResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MeasurementActivityTypeResult) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MeasurementActivityTypeResult) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MeasurementActivityTypeResult) SetId(v string)`

SetId sets Id field to given value.


### GetActivityTypeId

`func (o *MeasurementActivityTypeResult) GetActivityTypeId() string`

GetActivityTypeId returns the ActivityTypeId field if non-nil, zero value otherwise.

### GetActivityTypeIdOk

`func (o *MeasurementActivityTypeResult) GetActivityTypeIdOk() (*string, bool)`

GetActivityTypeIdOk returns a tuple with the ActivityTypeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetActivityTypeId

`func (o *MeasurementActivityTypeResult) SetActivityTypeId(v string)`

SetActivityTypeId sets ActivityTypeId field to given value.


### GetDescription

`func (o *MeasurementActivityTypeResult) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *MeasurementActivityTypeResult) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *MeasurementActivityTypeResult) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetError

`func (o *MeasurementActivityTypeResult) GetError() MeasurementsErrorDetails`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *MeasurementActivityTypeResult) GetErrorOk() (*MeasurementsErrorDetails, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *MeasurementActivityTypeResult) SetError(v MeasurementsErrorDetails)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


