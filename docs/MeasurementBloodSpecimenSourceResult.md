# MeasurementBloodSpecimenSourceResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**BloodSpecimenSourceId** | **string** |  | 
**Description** | **string** |  | 
**Error** | [**MeasurementsErrorDetails**](MeasurementsErrorDetails.md) |  | 

## Methods

### NewMeasurementBloodSpecimenSourceResult

`func NewMeasurementBloodSpecimenSourceResult(id string, bloodSpecimenSourceId string, description string, error_ MeasurementsErrorDetails, ) *MeasurementBloodSpecimenSourceResult`

NewMeasurementBloodSpecimenSourceResult instantiates a new MeasurementBloodSpecimenSourceResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMeasurementBloodSpecimenSourceResultWithDefaults

`func NewMeasurementBloodSpecimenSourceResultWithDefaults() *MeasurementBloodSpecimenSourceResult`

NewMeasurementBloodSpecimenSourceResultWithDefaults instantiates a new MeasurementBloodSpecimenSourceResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MeasurementBloodSpecimenSourceResult) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MeasurementBloodSpecimenSourceResult) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MeasurementBloodSpecimenSourceResult) SetId(v string)`

SetId sets Id field to given value.


### GetBloodSpecimenSourceId

`func (o *MeasurementBloodSpecimenSourceResult) GetBloodSpecimenSourceId() string`

GetBloodSpecimenSourceId returns the BloodSpecimenSourceId field if non-nil, zero value otherwise.

### GetBloodSpecimenSourceIdOk

`func (o *MeasurementBloodSpecimenSourceResult) GetBloodSpecimenSourceIdOk() (*string, bool)`

GetBloodSpecimenSourceIdOk returns a tuple with the BloodSpecimenSourceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBloodSpecimenSourceId

`func (o *MeasurementBloodSpecimenSourceResult) SetBloodSpecimenSourceId(v string)`

SetBloodSpecimenSourceId sets BloodSpecimenSourceId field to given value.


### GetDescription

`func (o *MeasurementBloodSpecimenSourceResult) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *MeasurementBloodSpecimenSourceResult) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *MeasurementBloodSpecimenSourceResult) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetError

`func (o *MeasurementBloodSpecimenSourceResult) GetError() MeasurementsErrorDetails`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *MeasurementBloodSpecimenSourceResult) GetErrorOk() (*MeasurementsErrorDetails, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *MeasurementBloodSpecimenSourceResult) SetError(v MeasurementsErrorDetails)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


