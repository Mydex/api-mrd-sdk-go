# MedicineAbout

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**AlternateName** | Pointer to [**NullableLivewellAboutAlternateName**](LivewellAboutAlternateName.md) |  | [optional] 

## Methods

### NewMedicineAbout

`func NewMedicineAbout() *MedicineAbout`

NewMedicineAbout instantiates a new MedicineAbout object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMedicineAboutWithDefaults

`func NewMedicineAboutWithDefaults() *MedicineAbout`

NewMedicineAboutWithDefaults instantiates a new MedicineAbout object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *MedicineAbout) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MedicineAbout) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MedicineAbout) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *MedicineAbout) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *MedicineAbout) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MedicineAbout) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MedicineAbout) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *MedicineAbout) HasName() bool`

HasName returns a boolean if a field has been set.

### GetAlternateName

`func (o *MedicineAbout) GetAlternateName() LivewellAboutAlternateName`

GetAlternateName returns the AlternateName field if non-nil, zero value otherwise.

### GetAlternateNameOk

`func (o *MedicineAbout) GetAlternateNameOk() (*LivewellAboutAlternateName, bool)`

GetAlternateNameOk returns a tuple with the AlternateName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlternateName

`func (o *MedicineAbout) SetAlternateName(v LivewellAboutAlternateName)`

SetAlternateName sets AlternateName field to given value.

### HasAlternateName

`func (o *MedicineAbout) HasAlternateName() bool`

HasAlternateName returns a boolean if a field has been set.

### SetAlternateNameNil

`func (o *MedicineAbout) SetAlternateNameNil(b bool)`

 SetAlternateNameNil sets the value for AlternateName to be an explicit nil

### UnsetAlternateName
`func (o *MedicineAbout) UnsetAlternateName()`

UnsetAlternateName ensures that no value is present for AlternateName, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


