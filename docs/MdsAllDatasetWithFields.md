# MdsAllDatasetWithFields

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**DatasetMachineName** | **string** |  | 
**DatasetName** | **string** |  | 
**Status** | **string** |  | 
**PdsFileType** | **NullableString** |  | 
**Environment** | **string** | Environment value derived by the endpoint from the dataset deployment flags. | 
**Fields** | [**map[string]MdsAllField**](MdsAllField.md) | Object keyed dynamically by field machine name, containing extended MDS field information. | 

## Methods

### NewMdsAllDatasetWithFields

`func NewMdsAllDatasetWithFields(datasetMachineName string, datasetName string, status string, pdsFileType NullableString, environment string, fields map[string]MdsAllField, ) *MdsAllDatasetWithFields`

NewMdsAllDatasetWithFields instantiates a new MdsAllDatasetWithFields object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMdsAllDatasetWithFieldsWithDefaults

`func NewMdsAllDatasetWithFieldsWithDefaults() *MdsAllDatasetWithFields`

NewMdsAllDatasetWithFieldsWithDefaults instantiates a new MdsAllDatasetWithFields object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDatasetMachineName

`func (o *MdsAllDatasetWithFields) GetDatasetMachineName() string`

GetDatasetMachineName returns the DatasetMachineName field if non-nil, zero value otherwise.

### GetDatasetMachineNameOk

`func (o *MdsAllDatasetWithFields) GetDatasetMachineNameOk() (*string, bool)`

GetDatasetMachineNameOk returns a tuple with the DatasetMachineName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatasetMachineName

`func (o *MdsAllDatasetWithFields) SetDatasetMachineName(v string)`

SetDatasetMachineName sets DatasetMachineName field to given value.


### GetDatasetName

`func (o *MdsAllDatasetWithFields) GetDatasetName() string`

GetDatasetName returns the DatasetName field if non-nil, zero value otherwise.

### GetDatasetNameOk

`func (o *MdsAllDatasetWithFields) GetDatasetNameOk() (*string, bool)`

GetDatasetNameOk returns a tuple with the DatasetName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDatasetName

`func (o *MdsAllDatasetWithFields) SetDatasetName(v string)`

SetDatasetName sets DatasetName field to given value.


### GetStatus

`func (o *MdsAllDatasetWithFields) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *MdsAllDatasetWithFields) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *MdsAllDatasetWithFields) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetPdsFileType

`func (o *MdsAllDatasetWithFields) GetPdsFileType() string`

GetPdsFileType returns the PdsFileType field if non-nil, zero value otherwise.

### GetPdsFileTypeOk

`func (o *MdsAllDatasetWithFields) GetPdsFileTypeOk() (*string, bool)`

GetPdsFileTypeOk returns a tuple with the PdsFileType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPdsFileType

`func (o *MdsAllDatasetWithFields) SetPdsFileType(v string)`

SetPdsFileType sets PdsFileType field to given value.


### SetPdsFileTypeNil

`func (o *MdsAllDatasetWithFields) SetPdsFileTypeNil(b bool)`

 SetPdsFileTypeNil sets the value for PdsFileType to be an explicit nil

### UnsetPdsFileType
`func (o *MdsAllDatasetWithFields) UnsetPdsFileType()`

UnsetPdsFileType ensures that no value is present for PdsFileType, not even an explicit nil
### GetEnvironment

`func (o *MdsAllDatasetWithFields) GetEnvironment() string`

GetEnvironment returns the Environment field if non-nil, zero value otherwise.

### GetEnvironmentOk

`func (o *MdsAllDatasetWithFields) GetEnvironmentOk() (*string, bool)`

GetEnvironmentOk returns a tuple with the Environment field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnvironment

`func (o *MdsAllDatasetWithFields) SetEnvironment(v string)`

SetEnvironment sets Environment field to given value.


### GetFields

`func (o *MdsAllDatasetWithFields) GetFields() map[string]MdsAllField`

GetFields returns the Fields field if non-nil, zero value otherwise.

### GetFieldsOk

`func (o *MdsAllDatasetWithFields) GetFieldsOk() (*map[string]MdsAllField, bool)`

GetFieldsOk returns a tuple with the Fields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFields

`func (o *MdsAllDatasetWithFields) SetFields(v map[string]MdsAllField)`

SetFields sets Fields field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


