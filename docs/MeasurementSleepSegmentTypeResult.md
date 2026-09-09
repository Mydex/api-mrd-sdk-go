# MeasurementSleepSegmentTypeResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**SleepSegmentTypeId** | **string** |  | 
**Description** | **string** |  | 
**Error** | [**MeasurementsErrorDetails**](MeasurementsErrorDetails.md) |  | 

## Methods

### NewMeasurementSleepSegmentTypeResult

`func NewMeasurementSleepSegmentTypeResult(id string, sleepSegmentTypeId string, description string, error_ MeasurementsErrorDetails, ) *MeasurementSleepSegmentTypeResult`

NewMeasurementSleepSegmentTypeResult instantiates a new MeasurementSleepSegmentTypeResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMeasurementSleepSegmentTypeResultWithDefaults

`func NewMeasurementSleepSegmentTypeResultWithDefaults() *MeasurementSleepSegmentTypeResult`

NewMeasurementSleepSegmentTypeResultWithDefaults instantiates a new MeasurementSleepSegmentTypeResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MeasurementSleepSegmentTypeResult) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MeasurementSleepSegmentTypeResult) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MeasurementSleepSegmentTypeResult) SetId(v string)`

SetId sets Id field to given value.


### GetSleepSegmentTypeId

`func (o *MeasurementSleepSegmentTypeResult) GetSleepSegmentTypeId() string`

GetSleepSegmentTypeId returns the SleepSegmentTypeId field if non-nil, zero value otherwise.

### GetSleepSegmentTypeIdOk

`func (o *MeasurementSleepSegmentTypeResult) GetSleepSegmentTypeIdOk() (*string, bool)`

GetSleepSegmentTypeIdOk returns a tuple with the SleepSegmentTypeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSleepSegmentTypeId

`func (o *MeasurementSleepSegmentTypeResult) SetSleepSegmentTypeId(v string)`

SetSleepSegmentTypeId sets SleepSegmentTypeId field to given value.


### GetDescription

`func (o *MeasurementSleepSegmentTypeResult) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *MeasurementSleepSegmentTypeResult) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *MeasurementSleepSegmentTypeResult) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetError

`func (o *MeasurementSleepSegmentTypeResult) GetError() MeasurementsErrorDetails`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *MeasurementSleepSegmentTypeResult) GetErrorOk() (*MeasurementsErrorDetails, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *MeasurementSleepSegmentTypeResult) SetError(v MeasurementsErrorDetails)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


