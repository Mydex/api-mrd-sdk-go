# MedicineNestedEntity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MainEntity** | Pointer to **NullableString** |  | [optional] 
**Text** | Pointer to **NullableString** |  | [optional] 
**Links** | Pointer to [**[]MedicineAnswerLinksInner**](MedicineAnswerLinksInner.md) |  | [optional] 

## Methods

### NewMedicineNestedEntity

`func NewMedicineNestedEntity() *MedicineNestedEntity`

NewMedicineNestedEntity instantiates a new MedicineNestedEntity object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMedicineNestedEntityWithDefaults

`func NewMedicineNestedEntityWithDefaults() *MedicineNestedEntity`

NewMedicineNestedEntityWithDefaults instantiates a new MedicineNestedEntity object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMainEntity

`func (o *MedicineNestedEntity) GetMainEntity() string`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *MedicineNestedEntity) GetMainEntityOk() (*string, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *MedicineNestedEntity) SetMainEntity(v string)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *MedicineNestedEntity) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### SetMainEntityNil

`func (o *MedicineNestedEntity) SetMainEntityNil(b bool)`

 SetMainEntityNil sets the value for MainEntity to be an explicit nil

### UnsetMainEntity
`func (o *MedicineNestedEntity) UnsetMainEntity()`

UnsetMainEntity ensures that no value is present for MainEntity, not even an explicit nil
### GetText

`func (o *MedicineNestedEntity) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *MedicineNestedEntity) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *MedicineNestedEntity) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *MedicineNestedEntity) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *MedicineNestedEntity) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *MedicineNestedEntity) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetLinks

`func (o *MedicineNestedEntity) GetLinks() []MedicineAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *MedicineNestedEntity) GetLinksOk() (*[]MedicineAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *MedicineNestedEntity) SetLinks(v []MedicineAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *MedicineNestedEntity) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### SetLinksNil

`func (o *MedicineNestedEntity) SetLinksNil(b bool)`

 SetLinksNil sets the value for Links to be an explicit nil

### UnsetLinks
`func (o *MedicineNestedEntity) UnsetLinks()`

UnsetLinks ensures that no value is present for Links, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


