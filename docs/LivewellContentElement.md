# LivewellContentElement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **NullableString** |  | [optional] 
**Name** | Pointer to **NullableString** |  | [optional] 
**Identifier** | Pointer to [**NullableConditionVideoObjectIdentifier**](ConditionVideoObjectIdentifier.md) |  | [optional] 
**Position** | Pointer to **NullableInt32** |  | [optional] 
**Headline** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Url** | Pointer to **NullableString** |  | [optional] 
**Text** | Pointer to **NullableString** | Element content. HTML is retained by default and removed when no_html is enabled. | [optional] 
**Links** | Pointer to [**[]LivewellAnswerLinksInner**](LivewellAnswerLinksInner.md) |  | [optional] 
**AcceptedAnswer** | Pointer to [**NullableLivewellAnswer**](LivewellAnswer.md) |  | [optional] 
**MainEntity** | Pointer to [**[]LivewellContentElementMainEntityInner**](LivewellContentElementMainEntityInner.md) |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]LivewellContentElementMainEntityInner**](LivewellContentElementMainEntityInner.md) |  | [optional] 
**HasPart** | Pointer to [**[]LivewellContentElementMainEntityInner**](LivewellContentElementMainEntityInner.md) |  | [optional] 

## Methods

### NewLivewellContentElement

`func NewLivewellContentElement() *LivewellContentElement`

NewLivewellContentElement instantiates a new LivewellContentElement object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLivewellContentElementWithDefaults

`func NewLivewellContentElementWithDefaults() *LivewellContentElement`

NewLivewellContentElementWithDefaults instantiates a new LivewellContentElement object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *LivewellContentElement) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *LivewellContentElement) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *LivewellContentElement) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *LivewellContentElement) HasType() bool`

HasType returns a boolean if a field has been set.

### SetTypeNil

`func (o *LivewellContentElement) SetTypeNil(b bool)`

 SetTypeNil sets the value for Type to be an explicit nil

### UnsetType
`func (o *LivewellContentElement) UnsetType()`

UnsetType ensures that no value is present for Type, not even an explicit nil
### GetName

`func (o *LivewellContentElement) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *LivewellContentElement) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *LivewellContentElement) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *LivewellContentElement) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *LivewellContentElement) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *LivewellContentElement) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetIdentifier

`func (o *LivewellContentElement) GetIdentifier() ConditionVideoObjectIdentifier`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *LivewellContentElement) GetIdentifierOk() (*ConditionVideoObjectIdentifier, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *LivewellContentElement) SetIdentifier(v ConditionVideoObjectIdentifier)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *LivewellContentElement) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *LivewellContentElement) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *LivewellContentElement) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetPosition

`func (o *LivewellContentElement) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *LivewellContentElement) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *LivewellContentElement) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *LivewellContentElement) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *LivewellContentElement) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *LivewellContentElement) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetHeadline

`func (o *LivewellContentElement) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *LivewellContentElement) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *LivewellContentElement) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *LivewellContentElement) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *LivewellContentElement) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *LivewellContentElement) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetDescription

`func (o *LivewellContentElement) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *LivewellContentElement) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *LivewellContentElement) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *LivewellContentElement) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *LivewellContentElement) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *LivewellContentElement) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *LivewellContentElement) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *LivewellContentElement) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *LivewellContentElement) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *LivewellContentElement) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *LivewellContentElement) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *LivewellContentElement) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetText

`func (o *LivewellContentElement) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *LivewellContentElement) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *LivewellContentElement) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *LivewellContentElement) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *LivewellContentElement) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *LivewellContentElement) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetLinks

`func (o *LivewellContentElement) GetLinks() []LivewellAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *LivewellContentElement) GetLinksOk() (*[]LivewellAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *LivewellContentElement) SetLinks(v []LivewellAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *LivewellContentElement) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetAcceptedAnswer

`func (o *LivewellContentElement) GetAcceptedAnswer() LivewellAnswer`

GetAcceptedAnswer returns the AcceptedAnswer field if non-nil, zero value otherwise.

### GetAcceptedAnswerOk

`func (o *LivewellContentElement) GetAcceptedAnswerOk() (*LivewellAnswer, bool)`

GetAcceptedAnswerOk returns a tuple with the AcceptedAnswer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptedAnswer

`func (o *LivewellContentElement) SetAcceptedAnswer(v LivewellAnswer)`

SetAcceptedAnswer sets AcceptedAnswer field to given value.

### HasAcceptedAnswer

`func (o *LivewellContentElement) HasAcceptedAnswer() bool`

HasAcceptedAnswer returns a boolean if a field has been set.

### SetAcceptedAnswerNil

`func (o *LivewellContentElement) SetAcceptedAnswerNil(b bool)`

 SetAcceptedAnswerNil sets the value for AcceptedAnswer to be an explicit nil

### UnsetAcceptedAnswer
`func (o *LivewellContentElement) UnsetAcceptedAnswer()`

UnsetAcceptedAnswer ensures that no value is present for AcceptedAnswer, not even an explicit nil
### GetMainEntity

`func (o *LivewellContentElement) GetMainEntity() []LivewellContentElementMainEntityInner`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *LivewellContentElement) GetMainEntityOk() (*[]LivewellContentElementMainEntityInner, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *LivewellContentElement) SetMainEntity(v []LivewellContentElementMainEntityInner)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *LivewellContentElement) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### GetMainEntityOfPage

`func (o *LivewellContentElement) GetMainEntityOfPage() []LivewellContentElementMainEntityInner`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *LivewellContentElement) GetMainEntityOfPageOk() (*[]LivewellContentElementMainEntityInner, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *LivewellContentElement) SetMainEntityOfPage(v []LivewellContentElementMainEntityInner)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *LivewellContentElement) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetHasPart

`func (o *LivewellContentElement) GetHasPart() []LivewellContentElementMainEntityInner`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *LivewellContentElement) GetHasPartOk() (*[]LivewellContentElementMainEntityInner, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *LivewellContentElement) SetHasPart(v []LivewellContentElementMainEntityInner)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *LivewellContentElement) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


