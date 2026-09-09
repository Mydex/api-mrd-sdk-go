# MedicineAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **NullableString** |  | [optional] 
**Text** | Pointer to **NullableString** | Answer text when supplied directly by the source. HTML is retained by default and removed when no_html is enabled. | [optional] 
**Links** | Pointer to [**[]MedicineAnswerLinksInner**](MedicineAnswerLinksInner.md) |  | [optional] 
**MainEntity** | Pointer to [**[]MedicineContentElement**](MedicineContentElement.md) | Nested answer content. | [optional] 

## Methods

### NewMedicineAnswer

`func NewMedicineAnswer() *MedicineAnswer`

NewMedicineAnswer instantiates a new MedicineAnswer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMedicineAnswerWithDefaults

`func NewMedicineAnswerWithDefaults() *MedicineAnswer`

NewMedicineAnswerWithDefaults instantiates a new MedicineAnswer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *MedicineAnswer) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MedicineAnswer) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MedicineAnswer) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *MedicineAnswer) HasType() bool`

HasType returns a boolean if a field has been set.

### SetTypeNil

`func (o *MedicineAnswer) SetTypeNil(b bool)`

 SetTypeNil sets the value for Type to be an explicit nil

### UnsetType
`func (o *MedicineAnswer) UnsetType()`

UnsetType ensures that no value is present for Type, not even an explicit nil
### GetText

`func (o *MedicineAnswer) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *MedicineAnswer) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *MedicineAnswer) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *MedicineAnswer) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *MedicineAnswer) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *MedicineAnswer) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetLinks

`func (o *MedicineAnswer) GetLinks() []MedicineAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *MedicineAnswer) GetLinksOk() (*[]MedicineAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *MedicineAnswer) SetLinks(v []MedicineAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *MedicineAnswer) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetMainEntity

`func (o *MedicineAnswer) GetMainEntity() []MedicineContentElement`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *MedicineAnswer) GetMainEntityOk() (*[]MedicineContentElement, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *MedicineAnswer) SetMainEntity(v []MedicineContentElement)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *MedicineAnswer) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


