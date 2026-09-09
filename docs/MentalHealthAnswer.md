# MentalHealthAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **NullableString** |  | [optional] 
**Text** | Pointer to **NullableString** | Answer text. HTML is retained by default and removed when no_html is enabled. | [optional] 
**Links** | Pointer to [**[]MentalHealthAnswerLinksInner**](MentalHealthAnswerLinksInner.md) |  | [optional] 
**MainEntity** | Pointer to [**[]MentalHealthContentElement**](MentalHealthContentElement.md) | Nested answer content when supplied by the source. | [optional] 

## Methods

### NewMentalHealthAnswer

`func NewMentalHealthAnswer() *MentalHealthAnswer`

NewMentalHealthAnswer instantiates a new MentalHealthAnswer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMentalHealthAnswerWithDefaults

`func NewMentalHealthAnswerWithDefaults() *MentalHealthAnswer`

NewMentalHealthAnswerWithDefaults instantiates a new MentalHealthAnswer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *MentalHealthAnswer) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MentalHealthAnswer) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MentalHealthAnswer) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *MentalHealthAnswer) HasType() bool`

HasType returns a boolean if a field has been set.

### SetTypeNil

`func (o *MentalHealthAnswer) SetTypeNil(b bool)`

 SetTypeNil sets the value for Type to be an explicit nil

### UnsetType
`func (o *MentalHealthAnswer) UnsetType()`

UnsetType ensures that no value is present for Type, not even an explicit nil
### GetText

`func (o *MentalHealthAnswer) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *MentalHealthAnswer) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *MentalHealthAnswer) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *MentalHealthAnswer) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *MentalHealthAnswer) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *MentalHealthAnswer) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetLinks

`func (o *MentalHealthAnswer) GetLinks() []MentalHealthAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *MentalHealthAnswer) GetLinksOk() (*[]MentalHealthAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *MentalHealthAnswer) SetLinks(v []MentalHealthAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *MentalHealthAnswer) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### SetLinksNil

`func (o *MentalHealthAnswer) SetLinksNil(b bool)`

 SetLinksNil sets the value for Links to be an explicit nil

### UnsetLinks
`func (o *MentalHealthAnswer) UnsetLinks()`

UnsetLinks ensures that no value is present for Links, not even an explicit nil
### GetMainEntity

`func (o *MentalHealthAnswer) GetMainEntity() []MentalHealthContentElement`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *MentalHealthAnswer) GetMainEntityOk() (*[]MentalHealthContentElement, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *MentalHealthAnswer) SetMainEntity(v []MentalHealthContentElement)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *MentalHealthAnswer) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### SetMainEntityNil

`func (o *MentalHealthAnswer) SetMainEntityNil(b bool)`

 SetMainEntityNil sets the value for MainEntity to be an explicit nil

### UnsetMainEntity
`func (o *MentalHealthAnswer) UnsetMainEntity()`

UnsetMainEntity ensures that no value is present for MainEntity, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


