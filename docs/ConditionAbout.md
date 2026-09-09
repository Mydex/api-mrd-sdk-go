# ConditionAbout

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **NullableString** |  | [optional] 
**AlternateName** | Pointer to [**ConditionAlternateName**](ConditionAlternateName.md) |  | [optional] 

## Methods

### NewConditionAbout

`func NewConditionAbout() *ConditionAbout`

NewConditionAbout instantiates a new ConditionAbout object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConditionAboutWithDefaults

`func NewConditionAboutWithDefaults() *ConditionAbout`

NewConditionAboutWithDefaults instantiates a new ConditionAbout object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ConditionAbout) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ConditionAbout) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ConditionAbout) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *ConditionAbout) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *ConditionAbout) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ConditionAbout) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ConditionAbout) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ConditionAbout) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *ConditionAbout) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *ConditionAbout) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetAlternateName

`func (o *ConditionAbout) GetAlternateName() ConditionAlternateName`

GetAlternateName returns the AlternateName field if non-nil, zero value otherwise.

### GetAlternateNameOk

`func (o *ConditionAbout) GetAlternateNameOk() (*ConditionAlternateName, bool)`

GetAlternateNameOk returns a tuple with the AlternateName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlternateName

`func (o *ConditionAbout) SetAlternateName(v ConditionAlternateName)`

SetAlternateName sets AlternateName field to given value.

### HasAlternateName

`func (o *ConditionAbout) HasAlternateName() bool`

HasAlternateName returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


