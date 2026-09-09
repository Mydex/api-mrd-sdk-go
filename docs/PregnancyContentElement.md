# PregnancyContentElement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **NullableString** |  | [optional] 
**Name** | Pointer to **NullableString** |  | [optional] 
**Identifier** | Pointer to [**NullableConditionVideoObjectIdentifier**](ConditionVideoObjectIdentifier.md) |  | [optional] 
**Position** | Pointer to **NullableInt32** |  | [optional] 
**Headline** | Pointer to **NullableString** | Element heading. Empty strings are valid. | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Url** | Pointer to **NullableString** | Element URL. MRD API URLs are normally returned by default and NHS URLs are returned when nhs_links is enabled. | [optional] 
**Text** | Pointer to **NullableString** | Element content. HTML is retained by default. When no_html is enabled, markup is removed and extracted links may be moved into links. | [optional] 
**Caption** | Pointer to **NullableString** | Caption content when supplied by the source. This content is processed using the selected content formatter. | [optional] 
**Credit** | Pointer to **NullableString** | Credit content when supplied by the source. This content is processed using the selected content formatter. | [optional] 
**Links** | Pointer to [**[]PregnancyAnswerLinksInner**](PregnancyAnswerLinksInner.md) | Links extracted while formatting text, caption, credit or nested content. | [optional] 
**AcceptedAnswer** | Pointer to [**NullablePregnancyAnswer**](PregnancyAnswer.md) |  | [optional] 
**MainEntity** | Pointer to [**NullablePregnancyContentElementMainEntity**](PregnancyContentElementMainEntity.md) |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]PregnancyContentElementMainEntityOfPageInner**](PregnancyContentElementMainEntityOfPageInner.md) | Nested Pregnancy page content. | [optional] 
**HasPart** | Pointer to [**[]PregnancyContentElement**](PregnancyContentElement.md) | Nested Pregnancy content. | [optional] 

## Methods

### NewPregnancyContentElement

`func NewPregnancyContentElement() *PregnancyContentElement`

NewPregnancyContentElement instantiates a new PregnancyContentElement object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPregnancyContentElementWithDefaults

`func NewPregnancyContentElementWithDefaults() *PregnancyContentElement`

NewPregnancyContentElementWithDefaults instantiates a new PregnancyContentElement object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *PregnancyContentElement) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *PregnancyContentElement) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *PregnancyContentElement) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *PregnancyContentElement) HasType() bool`

HasType returns a boolean if a field has been set.

### SetTypeNil

`func (o *PregnancyContentElement) SetTypeNil(b bool)`

 SetTypeNil sets the value for Type to be an explicit nil

### UnsetType
`func (o *PregnancyContentElement) UnsetType()`

UnsetType ensures that no value is present for Type, not even an explicit nil
### GetName

`func (o *PregnancyContentElement) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PregnancyContentElement) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PregnancyContentElement) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PregnancyContentElement) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *PregnancyContentElement) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *PregnancyContentElement) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetIdentifier

`func (o *PregnancyContentElement) GetIdentifier() ConditionVideoObjectIdentifier`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *PregnancyContentElement) GetIdentifierOk() (*ConditionVideoObjectIdentifier, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *PregnancyContentElement) SetIdentifier(v ConditionVideoObjectIdentifier)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *PregnancyContentElement) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *PregnancyContentElement) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *PregnancyContentElement) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetPosition

`func (o *PregnancyContentElement) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *PregnancyContentElement) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *PregnancyContentElement) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *PregnancyContentElement) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *PregnancyContentElement) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *PregnancyContentElement) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetHeadline

`func (o *PregnancyContentElement) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *PregnancyContentElement) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *PregnancyContentElement) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *PregnancyContentElement) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *PregnancyContentElement) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *PregnancyContentElement) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetDescription

`func (o *PregnancyContentElement) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PregnancyContentElement) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PregnancyContentElement) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PregnancyContentElement) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *PregnancyContentElement) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *PregnancyContentElement) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *PregnancyContentElement) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *PregnancyContentElement) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *PregnancyContentElement) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *PregnancyContentElement) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *PregnancyContentElement) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *PregnancyContentElement) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetText

`func (o *PregnancyContentElement) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *PregnancyContentElement) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *PregnancyContentElement) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *PregnancyContentElement) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *PregnancyContentElement) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *PregnancyContentElement) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetCaption

`func (o *PregnancyContentElement) GetCaption() string`

GetCaption returns the Caption field if non-nil, zero value otherwise.

### GetCaptionOk

`func (o *PregnancyContentElement) GetCaptionOk() (*string, bool)`

GetCaptionOk returns a tuple with the Caption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaption

`func (o *PregnancyContentElement) SetCaption(v string)`

SetCaption sets Caption field to given value.

### HasCaption

`func (o *PregnancyContentElement) HasCaption() bool`

HasCaption returns a boolean if a field has been set.

### SetCaptionNil

`func (o *PregnancyContentElement) SetCaptionNil(b bool)`

 SetCaptionNil sets the value for Caption to be an explicit nil

### UnsetCaption
`func (o *PregnancyContentElement) UnsetCaption()`

UnsetCaption ensures that no value is present for Caption, not even an explicit nil
### GetCredit

`func (o *PregnancyContentElement) GetCredit() string`

GetCredit returns the Credit field if non-nil, zero value otherwise.

### GetCreditOk

`func (o *PregnancyContentElement) GetCreditOk() (*string, bool)`

GetCreditOk returns a tuple with the Credit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredit

`func (o *PregnancyContentElement) SetCredit(v string)`

SetCredit sets Credit field to given value.

### HasCredit

`func (o *PregnancyContentElement) HasCredit() bool`

HasCredit returns a boolean if a field has been set.

### SetCreditNil

`func (o *PregnancyContentElement) SetCreditNil(b bool)`

 SetCreditNil sets the value for Credit to be an explicit nil

### UnsetCredit
`func (o *PregnancyContentElement) UnsetCredit()`

UnsetCredit ensures that no value is present for Credit, not even an explicit nil
### GetLinks

`func (o *PregnancyContentElement) GetLinks() []PregnancyAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *PregnancyContentElement) GetLinksOk() (*[]PregnancyAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *PregnancyContentElement) SetLinks(v []PregnancyAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *PregnancyContentElement) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### SetLinksNil

`func (o *PregnancyContentElement) SetLinksNil(b bool)`

 SetLinksNil sets the value for Links to be an explicit nil

### UnsetLinks
`func (o *PregnancyContentElement) UnsetLinks()`

UnsetLinks ensures that no value is present for Links, not even an explicit nil
### GetAcceptedAnswer

`func (o *PregnancyContentElement) GetAcceptedAnswer() PregnancyAnswer`

GetAcceptedAnswer returns the AcceptedAnswer field if non-nil, zero value otherwise.

### GetAcceptedAnswerOk

`func (o *PregnancyContentElement) GetAcceptedAnswerOk() (*PregnancyAnswer, bool)`

GetAcceptedAnswerOk returns a tuple with the AcceptedAnswer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptedAnswer

`func (o *PregnancyContentElement) SetAcceptedAnswer(v PregnancyAnswer)`

SetAcceptedAnswer sets AcceptedAnswer field to given value.

### HasAcceptedAnswer

`func (o *PregnancyContentElement) HasAcceptedAnswer() bool`

HasAcceptedAnswer returns a boolean if a field has been set.

### SetAcceptedAnswerNil

`func (o *PregnancyContentElement) SetAcceptedAnswerNil(b bool)`

 SetAcceptedAnswerNil sets the value for AcceptedAnswer to be an explicit nil

### UnsetAcceptedAnswer
`func (o *PregnancyContentElement) UnsetAcceptedAnswer()`

UnsetAcceptedAnswer ensures that no value is present for AcceptedAnswer, not even an explicit nil
### GetMainEntity

`func (o *PregnancyContentElement) GetMainEntity() PregnancyContentElementMainEntity`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *PregnancyContentElement) GetMainEntityOk() (*PregnancyContentElementMainEntity, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *PregnancyContentElement) SetMainEntity(v PregnancyContentElementMainEntity)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *PregnancyContentElement) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### SetMainEntityNil

`func (o *PregnancyContentElement) SetMainEntityNil(b bool)`

 SetMainEntityNil sets the value for MainEntity to be an explicit nil

### UnsetMainEntity
`func (o *PregnancyContentElement) UnsetMainEntity()`

UnsetMainEntity ensures that no value is present for MainEntity, not even an explicit nil
### GetMainEntityOfPage

`func (o *PregnancyContentElement) GetMainEntityOfPage() []PregnancyContentElementMainEntityOfPageInner`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *PregnancyContentElement) GetMainEntityOfPageOk() (*[]PregnancyContentElementMainEntityOfPageInner, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *PregnancyContentElement) SetMainEntityOfPage(v []PregnancyContentElementMainEntityOfPageInner)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *PregnancyContentElement) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### SetMainEntityOfPageNil

`func (o *PregnancyContentElement) SetMainEntityOfPageNil(b bool)`

 SetMainEntityOfPageNil sets the value for MainEntityOfPage to be an explicit nil

### UnsetMainEntityOfPage
`func (o *PregnancyContentElement) UnsetMainEntityOfPage()`

UnsetMainEntityOfPage ensures that no value is present for MainEntityOfPage, not even an explicit nil
### GetHasPart

`func (o *PregnancyContentElement) GetHasPart() []PregnancyContentElement`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *PregnancyContentElement) GetHasPartOk() (*[]PregnancyContentElement, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *PregnancyContentElement) SetHasPart(v []PregnancyContentElement)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *PregnancyContentElement) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### SetHasPartNil

`func (o *PregnancyContentElement) SetHasPartNil(b bool)`

 SetHasPartNil sets the value for HasPart to be an explicit nil

### UnsetHasPart
`func (o *PregnancyContentElement) UnsetHasPart()`

UnsetHasPart ensures that no value is present for HasPart, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


