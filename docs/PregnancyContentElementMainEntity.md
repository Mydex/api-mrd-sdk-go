# PregnancyContentElementMainEntity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MainEntity** | Pointer to **NullableString** | Nested mainEntity text when supplied by the source. | [optional] 
**Text** | Pointer to **NullableString** |  | [optional] 
**Links** | Pointer to [**[]PregnancyAnswerLinksInner**](PregnancyAnswerLinksInner.md) |  | [optional] 

## Methods

### NewPregnancyContentElementMainEntity

`func NewPregnancyContentElementMainEntity() *PregnancyContentElementMainEntity`

NewPregnancyContentElementMainEntity instantiates a new PregnancyContentElementMainEntity object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPregnancyContentElementMainEntityWithDefaults

`func NewPregnancyContentElementMainEntityWithDefaults() *PregnancyContentElementMainEntity`

NewPregnancyContentElementMainEntityWithDefaults instantiates a new PregnancyContentElementMainEntity object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMainEntity

`func (o *PregnancyContentElementMainEntity) GetMainEntity() string`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *PregnancyContentElementMainEntity) GetMainEntityOk() (*string, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *PregnancyContentElementMainEntity) SetMainEntity(v string)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *PregnancyContentElementMainEntity) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### SetMainEntityNil

`func (o *PregnancyContentElementMainEntity) SetMainEntityNil(b bool)`

 SetMainEntityNil sets the value for MainEntity to be an explicit nil

### UnsetMainEntity
`func (o *PregnancyContentElementMainEntity) UnsetMainEntity()`

UnsetMainEntity ensures that no value is present for MainEntity, not even an explicit nil
### GetText

`func (o *PregnancyContentElementMainEntity) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *PregnancyContentElementMainEntity) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *PregnancyContentElementMainEntity) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *PregnancyContentElementMainEntity) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *PregnancyContentElementMainEntity) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *PregnancyContentElementMainEntity) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetLinks

`func (o *PregnancyContentElementMainEntity) GetLinks() []PregnancyAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *PregnancyContentElementMainEntity) GetLinksOk() (*[]PregnancyAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *PregnancyContentElementMainEntity) SetLinks(v []PregnancyAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *PregnancyContentElementMainEntity) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### SetLinksNil

`func (o *PregnancyContentElementMainEntity) SetLinksNil(b bool)`

 SetLinksNil sets the value for Links to be an explicit nil

### UnsetLinks
`func (o *PregnancyContentElementMainEntity) UnsetLinks()`

UnsetLinks ensures that no value is present for Links, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


