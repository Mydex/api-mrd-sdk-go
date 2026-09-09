# MedicineContentElement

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
**Text** | Pointer to **NullableString** | Content or question text. HTML is retained by default and removed when no_html is enabled. | [optional] 
**Caption** | Pointer to **NullableString** | Caption content when supplied by the source. This is processed by the same content formatter as text. | [optional] 
**Credit** | Pointer to **NullableString** | Credit content when supplied by the source. This is processed by the same content formatter as text. | [optional] 
**Links** | Pointer to [**[]MedicineAnswerLinksInner**](MedicineAnswerLinksInner.md) |  | [optional] 
**AcceptedAnswer** | Pointer to [**NullableMedicineAnswer**](MedicineAnswer.md) |  | [optional] 
**MainEntity** | Pointer to [**NullableMedicineContentElementMainEntity**](MedicineContentElementMainEntity.md) |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]MedicineContentElement**](MedicineContentElement.md) | Nested page elements. | [optional] 
**HasPart** | Pointer to [**[]MedicineContentElement**](MedicineContentElement.md) | Nested content elements duplicated or grouped under hasPart by the source data. | [optional] 

## Methods

### NewMedicineContentElement

`func NewMedicineContentElement() *MedicineContentElement`

NewMedicineContentElement instantiates a new MedicineContentElement object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMedicineContentElementWithDefaults

`func NewMedicineContentElementWithDefaults() *MedicineContentElement`

NewMedicineContentElementWithDefaults instantiates a new MedicineContentElement object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *MedicineContentElement) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MedicineContentElement) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MedicineContentElement) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *MedicineContentElement) HasType() bool`

HasType returns a boolean if a field has been set.

### SetTypeNil

`func (o *MedicineContentElement) SetTypeNil(b bool)`

 SetTypeNil sets the value for Type to be an explicit nil

### UnsetType
`func (o *MedicineContentElement) UnsetType()`

UnsetType ensures that no value is present for Type, not even an explicit nil
### GetName

`func (o *MedicineContentElement) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MedicineContentElement) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MedicineContentElement) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *MedicineContentElement) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *MedicineContentElement) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *MedicineContentElement) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetIdentifier

`func (o *MedicineContentElement) GetIdentifier() ConditionVideoObjectIdentifier`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *MedicineContentElement) GetIdentifierOk() (*ConditionVideoObjectIdentifier, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *MedicineContentElement) SetIdentifier(v ConditionVideoObjectIdentifier)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *MedicineContentElement) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *MedicineContentElement) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *MedicineContentElement) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetPosition

`func (o *MedicineContentElement) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *MedicineContentElement) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *MedicineContentElement) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *MedicineContentElement) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *MedicineContentElement) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *MedicineContentElement) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetHeadline

`func (o *MedicineContentElement) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *MedicineContentElement) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *MedicineContentElement) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *MedicineContentElement) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *MedicineContentElement) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *MedicineContentElement) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetDescription

`func (o *MedicineContentElement) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *MedicineContentElement) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *MedicineContentElement) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *MedicineContentElement) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *MedicineContentElement) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *MedicineContentElement) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *MedicineContentElement) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *MedicineContentElement) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *MedicineContentElement) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *MedicineContentElement) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *MedicineContentElement) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *MedicineContentElement) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetText

`func (o *MedicineContentElement) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *MedicineContentElement) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *MedicineContentElement) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *MedicineContentElement) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *MedicineContentElement) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *MedicineContentElement) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetCaption

`func (o *MedicineContentElement) GetCaption() string`

GetCaption returns the Caption field if non-nil, zero value otherwise.

### GetCaptionOk

`func (o *MedicineContentElement) GetCaptionOk() (*string, bool)`

GetCaptionOk returns a tuple with the Caption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaption

`func (o *MedicineContentElement) SetCaption(v string)`

SetCaption sets Caption field to given value.

### HasCaption

`func (o *MedicineContentElement) HasCaption() bool`

HasCaption returns a boolean if a field has been set.

### SetCaptionNil

`func (o *MedicineContentElement) SetCaptionNil(b bool)`

 SetCaptionNil sets the value for Caption to be an explicit nil

### UnsetCaption
`func (o *MedicineContentElement) UnsetCaption()`

UnsetCaption ensures that no value is present for Caption, not even an explicit nil
### GetCredit

`func (o *MedicineContentElement) GetCredit() string`

GetCredit returns the Credit field if non-nil, zero value otherwise.

### GetCreditOk

`func (o *MedicineContentElement) GetCreditOk() (*string, bool)`

GetCreditOk returns a tuple with the Credit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredit

`func (o *MedicineContentElement) SetCredit(v string)`

SetCredit sets Credit field to given value.

### HasCredit

`func (o *MedicineContentElement) HasCredit() bool`

HasCredit returns a boolean if a field has been set.

### SetCreditNil

`func (o *MedicineContentElement) SetCreditNil(b bool)`

 SetCreditNil sets the value for Credit to be an explicit nil

### UnsetCredit
`func (o *MedicineContentElement) UnsetCredit()`

UnsetCredit ensures that no value is present for Credit, not even an explicit nil
### GetLinks

`func (o *MedicineContentElement) GetLinks() []MedicineAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *MedicineContentElement) GetLinksOk() (*[]MedicineAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *MedicineContentElement) SetLinks(v []MedicineAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *MedicineContentElement) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetAcceptedAnswer

`func (o *MedicineContentElement) GetAcceptedAnswer() MedicineAnswer`

GetAcceptedAnswer returns the AcceptedAnswer field if non-nil, zero value otherwise.

### GetAcceptedAnswerOk

`func (o *MedicineContentElement) GetAcceptedAnswerOk() (*MedicineAnswer, bool)`

GetAcceptedAnswerOk returns a tuple with the AcceptedAnswer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptedAnswer

`func (o *MedicineContentElement) SetAcceptedAnswer(v MedicineAnswer)`

SetAcceptedAnswer sets AcceptedAnswer field to given value.

### HasAcceptedAnswer

`func (o *MedicineContentElement) HasAcceptedAnswer() bool`

HasAcceptedAnswer returns a boolean if a field has been set.

### SetAcceptedAnswerNil

`func (o *MedicineContentElement) SetAcceptedAnswerNil(b bool)`

 SetAcceptedAnswerNil sets the value for AcceptedAnswer to be an explicit nil

### UnsetAcceptedAnswer
`func (o *MedicineContentElement) UnsetAcceptedAnswer()`

UnsetAcceptedAnswer ensures that no value is present for AcceptedAnswer, not even an explicit nil
### GetMainEntity

`func (o *MedicineContentElement) GetMainEntity() MedicineContentElementMainEntity`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *MedicineContentElement) GetMainEntityOk() (*MedicineContentElementMainEntity, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *MedicineContentElement) SetMainEntity(v MedicineContentElementMainEntity)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *MedicineContentElement) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### SetMainEntityNil

`func (o *MedicineContentElement) SetMainEntityNil(b bool)`

 SetMainEntityNil sets the value for MainEntity to be an explicit nil

### UnsetMainEntity
`func (o *MedicineContentElement) UnsetMainEntity()`

UnsetMainEntity ensures that no value is present for MainEntity, not even an explicit nil
### GetMainEntityOfPage

`func (o *MedicineContentElement) GetMainEntityOfPage() []MedicineContentElement`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *MedicineContentElement) GetMainEntityOfPageOk() (*[]MedicineContentElement, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *MedicineContentElement) SetMainEntityOfPage(v []MedicineContentElement)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *MedicineContentElement) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetHasPart

`func (o *MedicineContentElement) GetHasPart() []MedicineContentElement`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *MedicineContentElement) GetHasPartOk() (*[]MedicineContentElement, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *MedicineContentElement) SetHasPart(v []MedicineContentElement)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *MedicineContentElement) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


