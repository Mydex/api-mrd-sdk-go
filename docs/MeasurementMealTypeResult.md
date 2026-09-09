# MeasurementMealTypeResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**MealTypeId** | **string** |  | 
**Description** | **string** |  | 
**Error** | [**MeasurementsErrorDetails**](MeasurementsErrorDetails.md) |  | 

## Methods

### NewMeasurementMealTypeResult

`func NewMeasurementMealTypeResult(id string, mealTypeId string, description string, error_ MeasurementsErrorDetails, ) *MeasurementMealTypeResult`

NewMeasurementMealTypeResult instantiates a new MeasurementMealTypeResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMeasurementMealTypeResultWithDefaults

`func NewMeasurementMealTypeResultWithDefaults() *MeasurementMealTypeResult`

NewMeasurementMealTypeResultWithDefaults instantiates a new MeasurementMealTypeResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MeasurementMealTypeResult) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MeasurementMealTypeResult) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MeasurementMealTypeResult) SetId(v string)`

SetId sets Id field to given value.


### GetMealTypeId

`func (o *MeasurementMealTypeResult) GetMealTypeId() string`

GetMealTypeId returns the MealTypeId field if non-nil, zero value otherwise.

### GetMealTypeIdOk

`func (o *MeasurementMealTypeResult) GetMealTypeIdOk() (*string, bool)`

GetMealTypeIdOk returns a tuple with the MealTypeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMealTypeId

`func (o *MeasurementMealTypeResult) SetMealTypeId(v string)`

SetMealTypeId sets MealTypeId field to given value.


### GetDescription

`func (o *MeasurementMealTypeResult) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *MeasurementMealTypeResult) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *MeasurementMealTypeResult) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetError

`func (o *MeasurementMealTypeResult) GetError() MeasurementsErrorDetails`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *MeasurementMealTypeResult) GetErrorOk() (*MeasurementsErrorDetails, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *MeasurementMealTypeResult) SetError(v MeasurementsErrorDetails)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


