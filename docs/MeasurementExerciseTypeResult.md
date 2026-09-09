# MeasurementExerciseTypeResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**ExerciseTypeName** | **string** |  | 
**Description** | **string** |  | 
**Error** | [**MeasurementsErrorDetails**](MeasurementsErrorDetails.md) |  | 

## Methods

### NewMeasurementExerciseTypeResult

`func NewMeasurementExerciseTypeResult(id string, exerciseTypeName string, description string, error_ MeasurementsErrorDetails, ) *MeasurementExerciseTypeResult`

NewMeasurementExerciseTypeResult instantiates a new MeasurementExerciseTypeResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMeasurementExerciseTypeResultWithDefaults

`func NewMeasurementExerciseTypeResultWithDefaults() *MeasurementExerciseTypeResult`

NewMeasurementExerciseTypeResultWithDefaults instantiates a new MeasurementExerciseTypeResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *MeasurementExerciseTypeResult) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MeasurementExerciseTypeResult) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MeasurementExerciseTypeResult) SetId(v string)`

SetId sets Id field to given value.


### GetExerciseTypeName

`func (o *MeasurementExerciseTypeResult) GetExerciseTypeName() string`

GetExerciseTypeName returns the ExerciseTypeName field if non-nil, zero value otherwise.

### GetExerciseTypeNameOk

`func (o *MeasurementExerciseTypeResult) GetExerciseTypeNameOk() (*string, bool)`

GetExerciseTypeNameOk returns a tuple with the ExerciseTypeName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExerciseTypeName

`func (o *MeasurementExerciseTypeResult) SetExerciseTypeName(v string)`

SetExerciseTypeName sets ExerciseTypeName field to given value.


### GetDescription

`func (o *MeasurementExerciseTypeResult) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *MeasurementExerciseTypeResult) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *MeasurementExerciseTypeResult) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetError

`func (o *MeasurementExerciseTypeResult) GetError() MeasurementsErrorDetails`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *MeasurementExerciseTypeResult) GetErrorOk() (*MeasurementsErrorDetails, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *MeasurementExerciseTypeResult) SetError(v MeasurementsErrorDetails)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


