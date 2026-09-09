# MentalHealthContentElement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **NullableString** | Schema.org element type. | [optional] 
**Name** | Pointer to **NullableString** |  | [optional] 
**Identifier** | Pointer to [**NullableConditionVideoObjectIdentifier**](ConditionVideoObjectIdentifier.md) |  | [optional] 
**Position** | Pointer to **NullableInt32** |  | [optional] 
**Headline** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Url** | Pointer to **NullableString** |  | [optional] 
**Text** | Pointer to **NullableString** | Element content. HTML is retained by default and removed when no_html is enabled. | [optional] 
**Caption** | Pointer to **NullableString** | Caption content when supplied by the source. This is processed by the content formatter. | [optional] 
**Credit** | Pointer to **NullableString** | Credit content when supplied by the source. This is processed by the content formatter. | [optional] 
**Links** | Pointer to [**[]MentalHealthAnswerLinksInner**](MentalHealthAnswerLinksInner.md) |  | [optional] 
**AcceptedAnswer** | Pointer to [**NullableMentalHealthAnswer**](MentalHealthAnswer.md) |  | [optional] 
**MainEntity** | Pointer to [**NullableMentalHealthContentElementMainEntity**](MentalHealthContentElementMainEntity.md) |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]MentalHealthContentElementMainEntityOfPageInner**](MentalHealthContentElementMainEntityOfPageInner.md) |  | [optional] 
**HasPart** | Pointer to [**[]MentalHealthContentElementMainEntityOfPageInner**](MentalHealthContentElementMainEntityOfPageInner.md) |  | [optional] 

## Methods

### NewMentalHealthContentElement

`func NewMentalHealthContentElement() *MentalHealthContentElement`

NewMentalHealthContentElement instantiates a new MentalHealthContentElement object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMentalHealthContentElementWithDefaults

`func NewMentalHealthContentElementWithDefaults() *MentalHealthContentElement`

NewMentalHealthContentElementWithDefaults instantiates a new MentalHealthContentElement object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *MentalHealthContentElement) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MentalHealthContentElement) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MentalHealthContentElement) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *MentalHealthContentElement) HasType() bool`

HasType returns a boolean if a field has been set.

### SetTypeNil

`func (o *MentalHealthContentElement) SetTypeNil(b bool)`

 SetTypeNil sets the value for Type to be an explicit nil

### UnsetType
`func (o *MentalHealthContentElement) UnsetType()`

UnsetType ensures that no value is present for Type, not even an explicit nil
### GetName

`func (o *MentalHealthContentElement) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MentalHealthContentElement) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MentalHealthContentElement) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *MentalHealthContentElement) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *MentalHealthContentElement) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *MentalHealthContentElement) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetIdentifier

`func (o *MentalHealthContentElement) GetIdentifier() ConditionVideoObjectIdentifier`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *MentalHealthContentElement) GetIdentifierOk() (*ConditionVideoObjectIdentifier, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *MentalHealthContentElement) SetIdentifier(v ConditionVideoObjectIdentifier)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *MentalHealthContentElement) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *MentalHealthContentElement) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *MentalHealthContentElement) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetPosition

`func (o *MentalHealthContentElement) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *MentalHealthContentElement) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *MentalHealthContentElement) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *MentalHealthContentElement) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *MentalHealthContentElement) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *MentalHealthContentElement) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetHeadline

`func (o *MentalHealthContentElement) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *MentalHealthContentElement) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *MentalHealthContentElement) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *MentalHealthContentElement) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *MentalHealthContentElement) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *MentalHealthContentElement) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetDescription

`func (o *MentalHealthContentElement) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *MentalHealthContentElement) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *MentalHealthContentElement) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *MentalHealthContentElement) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *MentalHealthContentElement) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *MentalHealthContentElement) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *MentalHealthContentElement) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *MentalHealthContentElement) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *MentalHealthContentElement) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *MentalHealthContentElement) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *MentalHealthContentElement) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *MentalHealthContentElement) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetText

`func (o *MentalHealthContentElement) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *MentalHealthContentElement) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *MentalHealthContentElement) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *MentalHealthContentElement) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *MentalHealthContentElement) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *MentalHealthContentElement) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetCaption

`func (o *MentalHealthContentElement) GetCaption() string`

GetCaption returns the Caption field if non-nil, zero value otherwise.

### GetCaptionOk

`func (o *MentalHealthContentElement) GetCaptionOk() (*string, bool)`

GetCaptionOk returns a tuple with the Caption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaption

`func (o *MentalHealthContentElement) SetCaption(v string)`

SetCaption sets Caption field to given value.

### HasCaption

`func (o *MentalHealthContentElement) HasCaption() bool`

HasCaption returns a boolean if a field has been set.

### SetCaptionNil

`func (o *MentalHealthContentElement) SetCaptionNil(b bool)`

 SetCaptionNil sets the value for Caption to be an explicit nil

### UnsetCaption
`func (o *MentalHealthContentElement) UnsetCaption()`

UnsetCaption ensures that no value is present for Caption, not even an explicit nil
### GetCredit

`func (o *MentalHealthContentElement) GetCredit() string`

GetCredit returns the Credit field if non-nil, zero value otherwise.

### GetCreditOk

`func (o *MentalHealthContentElement) GetCreditOk() (*string, bool)`

GetCreditOk returns a tuple with the Credit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredit

`func (o *MentalHealthContentElement) SetCredit(v string)`

SetCredit sets Credit field to given value.

### HasCredit

`func (o *MentalHealthContentElement) HasCredit() bool`

HasCredit returns a boolean if a field has been set.

### SetCreditNil

`func (o *MentalHealthContentElement) SetCreditNil(b bool)`

 SetCreditNil sets the value for Credit to be an explicit nil

### UnsetCredit
`func (o *MentalHealthContentElement) UnsetCredit()`

UnsetCredit ensures that no value is present for Credit, not even an explicit nil
### GetLinks

`func (o *MentalHealthContentElement) GetLinks() []MentalHealthAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *MentalHealthContentElement) GetLinksOk() (*[]MentalHealthAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *MentalHealthContentElement) SetLinks(v []MentalHealthAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *MentalHealthContentElement) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### SetLinksNil

`func (o *MentalHealthContentElement) SetLinksNil(b bool)`

 SetLinksNil sets the value for Links to be an explicit nil

### UnsetLinks
`func (o *MentalHealthContentElement) UnsetLinks()`

UnsetLinks ensures that no value is present for Links, not even an explicit nil
### GetAcceptedAnswer

`func (o *MentalHealthContentElement) GetAcceptedAnswer() MentalHealthAnswer`

GetAcceptedAnswer returns the AcceptedAnswer field if non-nil, zero value otherwise.

### GetAcceptedAnswerOk

`func (o *MentalHealthContentElement) GetAcceptedAnswerOk() (*MentalHealthAnswer, bool)`

GetAcceptedAnswerOk returns a tuple with the AcceptedAnswer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptedAnswer

`func (o *MentalHealthContentElement) SetAcceptedAnswer(v MentalHealthAnswer)`

SetAcceptedAnswer sets AcceptedAnswer field to given value.

### HasAcceptedAnswer

`func (o *MentalHealthContentElement) HasAcceptedAnswer() bool`

HasAcceptedAnswer returns a boolean if a field has been set.

### SetAcceptedAnswerNil

`func (o *MentalHealthContentElement) SetAcceptedAnswerNil(b bool)`

 SetAcceptedAnswerNil sets the value for AcceptedAnswer to be an explicit nil

### UnsetAcceptedAnswer
`func (o *MentalHealthContentElement) UnsetAcceptedAnswer()`

UnsetAcceptedAnswer ensures that no value is present for AcceptedAnswer, not even an explicit nil
### GetMainEntity

`func (o *MentalHealthContentElement) GetMainEntity() MentalHealthContentElementMainEntity`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *MentalHealthContentElement) GetMainEntityOk() (*MentalHealthContentElementMainEntity, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *MentalHealthContentElement) SetMainEntity(v MentalHealthContentElementMainEntity)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *MentalHealthContentElement) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### SetMainEntityNil

`func (o *MentalHealthContentElement) SetMainEntityNil(b bool)`

 SetMainEntityNil sets the value for MainEntity to be an explicit nil

### UnsetMainEntity
`func (o *MentalHealthContentElement) UnsetMainEntity()`

UnsetMainEntity ensures that no value is present for MainEntity, not even an explicit nil
### GetMainEntityOfPage

`func (o *MentalHealthContentElement) GetMainEntityOfPage() []MentalHealthContentElementMainEntityOfPageInner`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *MentalHealthContentElement) GetMainEntityOfPageOk() (*[]MentalHealthContentElementMainEntityOfPageInner, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *MentalHealthContentElement) SetMainEntityOfPage(v []MentalHealthContentElementMainEntityOfPageInner)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *MentalHealthContentElement) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### SetMainEntityOfPageNil

`func (o *MentalHealthContentElement) SetMainEntityOfPageNil(b bool)`

 SetMainEntityOfPageNil sets the value for MainEntityOfPage to be an explicit nil

### UnsetMainEntityOfPage
`func (o *MentalHealthContentElement) UnsetMainEntityOfPage()`

UnsetMainEntityOfPage ensures that no value is present for MainEntityOfPage, not even an explicit nil
### GetHasPart

`func (o *MentalHealthContentElement) GetHasPart() []MentalHealthContentElementMainEntityOfPageInner`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *MentalHealthContentElement) GetHasPartOk() (*[]MentalHealthContentElementMainEntityOfPageInner, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *MentalHealthContentElement) SetHasPart(v []MentalHealthContentElementMainEntityOfPageInner)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *MentalHealthContentElement) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### SetHasPartNil

`func (o *MentalHealthContentElement) SetHasPartNil(b bool)`

 SetHasPartNil sets the value for HasPart to be an explicit nil

### UnsetHasPart
`func (o *MentalHealthContentElement) UnsetHasPart()`

UnsetHasPart ensures that no value is present for HasPart, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


