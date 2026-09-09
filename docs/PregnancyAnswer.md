# PregnancyAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **NullableString** |  | [optional] 
**Text** | Pointer to **NullableString** | Answer text. HTML is retained by default and removed when no_html is enabled. | [optional] 
**Links** | Pointer to [**[]PregnancyAnswerLinksInner**](PregnancyAnswerLinksInner.md) | Links extracted while formatting the answer text. | [optional] 
**MainEntity** | Pointer to [**[]PregnancyContentElement**](PregnancyContentElement.md) | Nested answer content when supplied by the source. | [optional] 

## Methods

### NewPregnancyAnswer

`func NewPregnancyAnswer() *PregnancyAnswer`

NewPregnancyAnswer instantiates a new PregnancyAnswer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPregnancyAnswerWithDefaults

`func NewPregnancyAnswerWithDefaults() *PregnancyAnswer`

NewPregnancyAnswerWithDefaults instantiates a new PregnancyAnswer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *PregnancyAnswer) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *PregnancyAnswer) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *PregnancyAnswer) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *PregnancyAnswer) HasType() bool`

HasType returns a boolean if a field has been set.

### SetTypeNil

`func (o *PregnancyAnswer) SetTypeNil(b bool)`

 SetTypeNil sets the value for Type to be an explicit nil

### UnsetType
`func (o *PregnancyAnswer) UnsetType()`

UnsetType ensures that no value is present for Type, not even an explicit nil
### GetText

`func (o *PregnancyAnswer) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *PregnancyAnswer) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *PregnancyAnswer) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *PregnancyAnswer) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *PregnancyAnswer) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *PregnancyAnswer) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetLinks

`func (o *PregnancyAnswer) GetLinks() []PregnancyAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *PregnancyAnswer) GetLinksOk() (*[]PregnancyAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *PregnancyAnswer) SetLinks(v []PregnancyAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *PregnancyAnswer) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### SetLinksNil

`func (o *PregnancyAnswer) SetLinksNil(b bool)`

 SetLinksNil sets the value for Links to be an explicit nil

### UnsetLinks
`func (o *PregnancyAnswer) UnsetLinks()`

UnsetLinks ensures that no value is present for Links, not even an explicit nil
### GetMainEntity

`func (o *PregnancyAnswer) GetMainEntity() []PregnancyContentElement`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *PregnancyAnswer) GetMainEntityOk() (*[]PregnancyContentElement, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *PregnancyAnswer) SetMainEntity(v []PregnancyContentElement)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *PregnancyAnswer) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### SetMainEntityNil

`func (o *PregnancyAnswer) SetMainEntityNil(b bool)`

 SetMainEntityNil sets the value for MainEntity to be an explicit nil

### UnsetMainEntity
`func (o *PregnancyAnswer) UnsetMainEntity()`

UnsetMainEntity ensures that no value is present for MainEntity, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


