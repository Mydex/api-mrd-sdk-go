# LivewellAnswer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **NullableString** |  | [optional] 
**Text** | Pointer to **NullableString** | Answer text. HTML is retained by default and removed when no_html is enabled. | [optional] 
**Links** | Pointer to [**[]LivewellAnswerLinksInner**](LivewellAnswerLinksInner.md) |  | [optional] 
**MainEntity** | Pointer to [**[]LivewellContentElement**](LivewellContentElement.md) |  | [optional] 

## Methods

### NewLivewellAnswer

`func NewLivewellAnswer() *LivewellAnswer`

NewLivewellAnswer instantiates a new LivewellAnswer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLivewellAnswerWithDefaults

`func NewLivewellAnswerWithDefaults() *LivewellAnswer`

NewLivewellAnswerWithDefaults instantiates a new LivewellAnswer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *LivewellAnswer) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *LivewellAnswer) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *LivewellAnswer) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *LivewellAnswer) HasType() bool`

HasType returns a boolean if a field has been set.

### SetTypeNil

`func (o *LivewellAnswer) SetTypeNil(b bool)`

 SetTypeNil sets the value for Type to be an explicit nil

### UnsetType
`func (o *LivewellAnswer) UnsetType()`

UnsetType ensures that no value is present for Type, not even an explicit nil
### GetText

`func (o *LivewellAnswer) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *LivewellAnswer) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *LivewellAnswer) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *LivewellAnswer) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *LivewellAnswer) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *LivewellAnswer) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetLinks

`func (o *LivewellAnswer) GetLinks() []LivewellAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *LivewellAnswer) GetLinksOk() (*[]LivewellAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *LivewellAnswer) SetLinks(v []LivewellAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *LivewellAnswer) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetMainEntity

`func (o *LivewellAnswer) GetMainEntity() []LivewellContentElement`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *LivewellAnswer) GetMainEntityOk() (*[]LivewellContentElement, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *LivewellAnswer) SetMainEntity(v []LivewellContentElement)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *LivewellAnswer) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


