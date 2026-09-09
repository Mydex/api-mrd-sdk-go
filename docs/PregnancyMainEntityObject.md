# PregnancyMainEntityObject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MainEntity** | Pointer to **NullableString** | Nested mainEntity text when supplied by the source. | [optional] 
**Text** | Pointer to **NullableString** |  | [optional] 
**Links** | Pointer to [**[]PregnancyAnswerLinksInner**](PregnancyAnswerLinksInner.md) |  | [optional] 

## Methods

### NewPregnancyMainEntityObject

`func NewPregnancyMainEntityObject() *PregnancyMainEntityObject`

NewPregnancyMainEntityObject instantiates a new PregnancyMainEntityObject object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPregnancyMainEntityObjectWithDefaults

`func NewPregnancyMainEntityObjectWithDefaults() *PregnancyMainEntityObject`

NewPregnancyMainEntityObjectWithDefaults instantiates a new PregnancyMainEntityObject object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMainEntity

`func (o *PregnancyMainEntityObject) GetMainEntity() string`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *PregnancyMainEntityObject) GetMainEntityOk() (*string, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *PregnancyMainEntityObject) SetMainEntity(v string)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *PregnancyMainEntityObject) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### SetMainEntityNil

`func (o *PregnancyMainEntityObject) SetMainEntityNil(b bool)`

 SetMainEntityNil sets the value for MainEntity to be an explicit nil

### UnsetMainEntity
`func (o *PregnancyMainEntityObject) UnsetMainEntity()`

UnsetMainEntity ensures that no value is present for MainEntity, not even an explicit nil
### GetText

`func (o *PregnancyMainEntityObject) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *PregnancyMainEntityObject) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *PregnancyMainEntityObject) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *PregnancyMainEntityObject) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *PregnancyMainEntityObject) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *PregnancyMainEntityObject) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetLinks

`func (o *PregnancyMainEntityObject) GetLinks() []PregnancyAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *PregnancyMainEntityObject) GetLinksOk() (*[]PregnancyAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *PregnancyMainEntityObject) SetLinks(v []PregnancyAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *PregnancyMainEntityObject) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### SetLinksNil

`func (o *PregnancyMainEntityObject) SetLinksNil(b bool)`

 SetLinksNil sets the value for Links to be an explicit nil

### UnsetLinks
`func (o *PregnancyMainEntityObject) UnsetLinks()`

UnsetLinks ensures that no value is present for Links, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


