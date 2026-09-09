# PregnancyExpanderItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Heading** | Pointer to **NullableString** |  | [optional] 
**Content** | Pointer to **NullableString** | Expander content when supplied by the source. | [optional] 
**Links** | Pointer to [**[]PregnancyAnswerLinksInner**](PregnancyAnswerLinksInner.md) |  | [optional] 

## Methods

### NewPregnancyExpanderItem

`func NewPregnancyExpanderItem() *PregnancyExpanderItem`

NewPregnancyExpanderItem instantiates a new PregnancyExpanderItem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPregnancyExpanderItemWithDefaults

`func NewPregnancyExpanderItemWithDefaults() *PregnancyExpanderItem`

NewPregnancyExpanderItemWithDefaults instantiates a new PregnancyExpanderItem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHeading

`func (o *PregnancyExpanderItem) GetHeading() string`

GetHeading returns the Heading field if non-nil, zero value otherwise.

### GetHeadingOk

`func (o *PregnancyExpanderItem) GetHeadingOk() (*string, bool)`

GetHeadingOk returns a tuple with the Heading field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeading

`func (o *PregnancyExpanderItem) SetHeading(v string)`

SetHeading sets Heading field to given value.

### HasHeading

`func (o *PregnancyExpanderItem) HasHeading() bool`

HasHeading returns a boolean if a field has been set.

### SetHeadingNil

`func (o *PregnancyExpanderItem) SetHeadingNil(b bool)`

 SetHeadingNil sets the value for Heading to be an explicit nil

### UnsetHeading
`func (o *PregnancyExpanderItem) UnsetHeading()`

UnsetHeading ensures that no value is present for Heading, not even an explicit nil
### GetContent

`func (o *PregnancyExpanderItem) GetContent() string`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *PregnancyExpanderItem) GetContentOk() (*string, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *PregnancyExpanderItem) SetContent(v string)`

SetContent sets Content field to given value.

### HasContent

`func (o *PregnancyExpanderItem) HasContent() bool`

HasContent returns a boolean if a field has been set.

### SetContentNil

`func (o *PregnancyExpanderItem) SetContentNil(b bool)`

 SetContentNil sets the value for Content to be an explicit nil

### UnsetContent
`func (o *PregnancyExpanderItem) UnsetContent()`

UnsetContent ensures that no value is present for Content, not even an explicit nil
### GetLinks

`func (o *PregnancyExpanderItem) GetLinks() []PregnancyAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *PregnancyExpanderItem) GetLinksOk() (*[]PregnancyAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *PregnancyExpanderItem) SetLinks(v []PregnancyAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *PregnancyExpanderItem) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### SetLinksNil

`func (o *PregnancyExpanderItem) SetLinksNil(b bool)`

 SetLinksNil sets the value for Links to be an explicit nil

### UnsetLinks
`func (o *PregnancyExpanderItem) UnsetLinks()`

UnsetLinks ensures that no value is present for Links, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


