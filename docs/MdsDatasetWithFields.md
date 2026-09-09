# MdsDatasetWithFields

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DatasetMachineName** | **string** |  | 
**DatasetName** | **string** |  | 
**Status** | **string** |  | 
**PdsFileType** | **NullableString** | Backing PDS file type for the dataset. | 
**Fields** | [**map[string]MdsFieldType**](MdsFieldType.md) | Object keyed dynamically by field machine name. Each property contains basic information about that field. | 

## Methods

### NewMdsDatasetWithFields

`func NewMdsDatasetWithFields(datasetMachineName string, datasetName string, status string, pdsFileType NullableString, fields map[string]MdsFieldType, ) *MdsDatasetWithFields`

NewMdsDatasetWithFields instantiates a new MdsDatasetWithFields object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMdsDatasetWithFieldsWithDefaults

`func NewMdsDatasetWithFieldsWithDefaults() *MdsDatasetWithFields`

NewMdsDatasetWithFieldsWithDefaults instantiates a new MdsDatasetWithFields object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDatasetMachineName

`func (o *MdsDatasetWithFields) GetDatasetMachineName() string`

GetDatasetMachineName returns the DatasetMachineName field if non-nil, zero value otherwise.

### GetDatasetMachineNameOk

`func (o *MdsDatasetWithFields) GetDatasetMachineNameOk() (*string, bool)`

GetDatasetMachineNameOk returns a tuple with the DatasetMachineName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatasetMachineName

`func (o *MdsDatasetWithFields) SetDatasetMachineName(v string)`

SetDatasetMachineName sets DatasetMachineName field to given value.


### GetDatasetName

`func (o *MdsDatasetWithFields) GetDatasetName() string`

GetDatasetName returns the DatasetName field if non-nil, zero value otherwise.

### GetDatasetNameOk

`func (o *MdsDatasetWithFields) GetDatasetNameOk() (*string, bool)`

GetDatasetNameOk returns a tuple with the DatasetName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatasetName

`func (o *MdsDatasetWithFields) SetDatasetName(v string)`

SetDatasetName sets DatasetName field to given value.


### GetStatus

`func (o *MdsDatasetWithFields) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *MdsDatasetWithFields) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *MdsDatasetWithFields) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetPdsFileType

`func (o *MdsDatasetWithFields) GetPdsFileType() string`

GetPdsFileType returns the PdsFileType field if non-nil, zero value otherwise.

### GetPdsFileTypeOk

`func (o *MdsDatasetWithFields) GetPdsFileTypeOk() (*string, bool)`

GetPdsFileTypeOk returns a tuple with the PdsFileType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPdsFileType

`func (o *MdsDatasetWithFields) SetPdsFileType(v string)`

SetPdsFileType sets PdsFileType field to given value.


### SetPdsFileTypeNil

`func (o *MdsDatasetWithFields) SetPdsFileTypeNil(b bool)`

 SetPdsFileTypeNil sets the value for PdsFileType to be an explicit nil

### UnsetPdsFileType
`func (o *MdsDatasetWithFields) UnsetPdsFileType()`

UnsetPdsFileType ensures that no value is present for PdsFileType, not even an explicit nil
### GetFields

`func (o *MdsDatasetWithFields) GetFields() map[string]MdsFieldType`

GetFields returns the Fields field if non-nil, zero value otherwise.

### GetFieldsOk

`func (o *MdsDatasetWithFields) GetFieldsOk() (*map[string]MdsFieldType, bool)`

GetFieldsOk returns a tuple with the Fields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFields

`func (o *MdsDatasetWithFields) SetFields(v map[string]MdsFieldType)`

SetFields sets Fields field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


