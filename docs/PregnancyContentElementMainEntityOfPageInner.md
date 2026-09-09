# PregnancyContentElementMainEntityOfPageInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** |  | [optional] 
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
**ThumbnailUrl** | Pointer to **NullableString** |  | [optional] 
**UploadDate** | Pointer to **NullableString** |  | [optional] 
**ContentUrl** | Pointer to **NullableString** |  | [optional] 
**EmbedUrl** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewPregnancyContentElementMainEntityOfPageInner

`func NewPregnancyContentElementMainEntityOfPageInner() *PregnancyContentElementMainEntityOfPageInner`

NewPregnancyContentElementMainEntityOfPageInner instantiates a new PregnancyContentElementMainEntityOfPageInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPregnancyContentElementMainEntityOfPageInnerWithDefaults

`func NewPregnancyContentElementMainEntityOfPageInnerWithDefaults() *PregnancyContentElementMainEntityOfPageInner`

NewPregnancyContentElementMainEntityOfPageInnerWithDefaults instantiates a new PregnancyContentElementMainEntityOfPageInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *PregnancyContentElementMainEntityOfPageInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *PregnancyContentElementMainEntityOfPageInner) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *PregnancyContentElementMainEntityOfPageInner) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *PregnancyContentElementMainEntityOfPageInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PregnancyContentElementMainEntityOfPageInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PregnancyContentElementMainEntityOfPageInner) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetIdentifier

`func (o *PregnancyContentElementMainEntityOfPageInner) GetIdentifier() ConditionVideoObjectIdentifier`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetIdentifierOk() (*ConditionVideoObjectIdentifier, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *PregnancyContentElementMainEntityOfPageInner) SetIdentifier(v ConditionVideoObjectIdentifier)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *PregnancyContentElementMainEntityOfPageInner) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetPosition

`func (o *PregnancyContentElementMainEntityOfPageInner) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *PregnancyContentElementMainEntityOfPageInner) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *PregnancyContentElementMainEntityOfPageInner) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetHeadline

`func (o *PregnancyContentElementMainEntityOfPageInner) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *PregnancyContentElementMainEntityOfPageInner) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *PregnancyContentElementMainEntityOfPageInner) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetDescription

`func (o *PregnancyContentElementMainEntityOfPageInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PregnancyContentElementMainEntityOfPageInner) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PregnancyContentElementMainEntityOfPageInner) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *PregnancyContentElementMainEntityOfPageInner) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *PregnancyContentElementMainEntityOfPageInner) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *PregnancyContentElementMainEntityOfPageInner) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetText

`func (o *PregnancyContentElementMainEntityOfPageInner) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *PregnancyContentElementMainEntityOfPageInner) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *PregnancyContentElementMainEntityOfPageInner) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetCaption

`func (o *PregnancyContentElementMainEntityOfPageInner) GetCaption() string`

GetCaption returns the Caption field if non-nil, zero value otherwise.

### GetCaptionOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetCaptionOk() (*string, bool)`

GetCaptionOk returns a tuple with the Caption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaption

`func (o *PregnancyContentElementMainEntityOfPageInner) SetCaption(v string)`

SetCaption sets Caption field to given value.

### HasCaption

`func (o *PregnancyContentElementMainEntityOfPageInner) HasCaption() bool`

HasCaption returns a boolean if a field has been set.

### SetCaptionNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetCaptionNil(b bool)`

 SetCaptionNil sets the value for Caption to be an explicit nil

### UnsetCaption
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetCaption()`

UnsetCaption ensures that no value is present for Caption, not even an explicit nil
### GetCredit

`func (o *PregnancyContentElementMainEntityOfPageInner) GetCredit() string`

GetCredit returns the Credit field if non-nil, zero value otherwise.

### GetCreditOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetCreditOk() (*string, bool)`

GetCreditOk returns a tuple with the Credit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredit

`func (o *PregnancyContentElementMainEntityOfPageInner) SetCredit(v string)`

SetCredit sets Credit field to given value.

### HasCredit

`func (o *PregnancyContentElementMainEntityOfPageInner) HasCredit() bool`

HasCredit returns a boolean if a field has been set.

### SetCreditNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetCreditNil(b bool)`

 SetCreditNil sets the value for Credit to be an explicit nil

### UnsetCredit
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetCredit()`

UnsetCredit ensures that no value is present for Credit, not even an explicit nil
### GetLinks

`func (o *PregnancyContentElementMainEntityOfPageInner) GetLinks() []PregnancyAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetLinksOk() (*[]PregnancyAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *PregnancyContentElementMainEntityOfPageInner) SetLinks(v []PregnancyAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *PregnancyContentElementMainEntityOfPageInner) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### SetLinksNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetLinksNil(b bool)`

 SetLinksNil sets the value for Links to be an explicit nil

### UnsetLinks
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetLinks()`

UnsetLinks ensures that no value is present for Links, not even an explicit nil
### GetAcceptedAnswer

`func (o *PregnancyContentElementMainEntityOfPageInner) GetAcceptedAnswer() PregnancyAnswer`

GetAcceptedAnswer returns the AcceptedAnswer field if non-nil, zero value otherwise.

### GetAcceptedAnswerOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetAcceptedAnswerOk() (*PregnancyAnswer, bool)`

GetAcceptedAnswerOk returns a tuple with the AcceptedAnswer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptedAnswer

`func (o *PregnancyContentElementMainEntityOfPageInner) SetAcceptedAnswer(v PregnancyAnswer)`

SetAcceptedAnswer sets AcceptedAnswer field to given value.

### HasAcceptedAnswer

`func (o *PregnancyContentElementMainEntityOfPageInner) HasAcceptedAnswer() bool`

HasAcceptedAnswer returns a boolean if a field has been set.

### SetAcceptedAnswerNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetAcceptedAnswerNil(b bool)`

 SetAcceptedAnswerNil sets the value for AcceptedAnswer to be an explicit nil

### UnsetAcceptedAnswer
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetAcceptedAnswer()`

UnsetAcceptedAnswer ensures that no value is present for AcceptedAnswer, not even an explicit nil
### GetMainEntity

`func (o *PregnancyContentElementMainEntityOfPageInner) GetMainEntity() PregnancyContentElementMainEntity`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetMainEntityOk() (*PregnancyContentElementMainEntity, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *PregnancyContentElementMainEntityOfPageInner) SetMainEntity(v PregnancyContentElementMainEntity)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *PregnancyContentElementMainEntityOfPageInner) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### SetMainEntityNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetMainEntityNil(b bool)`

 SetMainEntityNil sets the value for MainEntity to be an explicit nil

### UnsetMainEntity
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetMainEntity()`

UnsetMainEntity ensures that no value is present for MainEntity, not even an explicit nil
### GetMainEntityOfPage

`func (o *PregnancyContentElementMainEntityOfPageInner) GetMainEntityOfPage() []PregnancyContentElementMainEntityOfPageInner`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetMainEntityOfPageOk() (*[]PregnancyContentElementMainEntityOfPageInner, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *PregnancyContentElementMainEntityOfPageInner) SetMainEntityOfPage(v []PregnancyContentElementMainEntityOfPageInner)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *PregnancyContentElementMainEntityOfPageInner) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### SetMainEntityOfPageNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetMainEntityOfPageNil(b bool)`

 SetMainEntityOfPageNil sets the value for MainEntityOfPage to be an explicit nil

### UnsetMainEntityOfPage
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetMainEntityOfPage()`

UnsetMainEntityOfPage ensures that no value is present for MainEntityOfPage, not even an explicit nil
### GetHasPart

`func (o *PregnancyContentElementMainEntityOfPageInner) GetHasPart() []PregnancyContentElement`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetHasPartOk() (*[]PregnancyContentElement, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *PregnancyContentElementMainEntityOfPageInner) SetHasPart(v []PregnancyContentElement)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *PregnancyContentElementMainEntityOfPageInner) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### SetHasPartNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetHasPartNil(b bool)`

 SetHasPartNil sets the value for HasPart to be an explicit nil

### UnsetHasPart
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetHasPart()`

UnsetHasPart ensures that no value is present for HasPart, not even an explicit nil
### GetThumbnailUrl

`func (o *PregnancyContentElementMainEntityOfPageInner) GetThumbnailUrl() string`

GetThumbnailUrl returns the ThumbnailUrl field if non-nil, zero value otherwise.

### GetThumbnailUrlOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetThumbnailUrlOk() (*string, bool)`

GetThumbnailUrlOk returns a tuple with the ThumbnailUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailUrl

`func (o *PregnancyContentElementMainEntityOfPageInner) SetThumbnailUrl(v string)`

SetThumbnailUrl sets ThumbnailUrl field to given value.

### HasThumbnailUrl

`func (o *PregnancyContentElementMainEntityOfPageInner) HasThumbnailUrl() bool`

HasThumbnailUrl returns a boolean if a field has been set.

### SetThumbnailUrlNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetThumbnailUrlNil(b bool)`

 SetThumbnailUrlNil sets the value for ThumbnailUrl to be an explicit nil

### UnsetThumbnailUrl
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetThumbnailUrl()`

UnsetThumbnailUrl ensures that no value is present for ThumbnailUrl, not even an explicit nil
### GetUploadDate

`func (o *PregnancyContentElementMainEntityOfPageInner) GetUploadDate() string`

GetUploadDate returns the UploadDate field if non-nil, zero value otherwise.

### GetUploadDateOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetUploadDateOk() (*string, bool)`

GetUploadDateOk returns a tuple with the UploadDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadDate

`func (o *PregnancyContentElementMainEntityOfPageInner) SetUploadDate(v string)`

SetUploadDate sets UploadDate field to given value.

### HasUploadDate

`func (o *PregnancyContentElementMainEntityOfPageInner) HasUploadDate() bool`

HasUploadDate returns a boolean if a field has been set.

### SetUploadDateNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetUploadDateNil(b bool)`

 SetUploadDateNil sets the value for UploadDate to be an explicit nil

### UnsetUploadDate
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetUploadDate()`

UnsetUploadDate ensures that no value is present for UploadDate, not even an explicit nil
### GetContentUrl

`func (o *PregnancyContentElementMainEntityOfPageInner) GetContentUrl() string`

GetContentUrl returns the ContentUrl field if non-nil, zero value otherwise.

### GetContentUrlOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetContentUrlOk() (*string, bool)`

GetContentUrlOk returns a tuple with the ContentUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentUrl

`func (o *PregnancyContentElementMainEntityOfPageInner) SetContentUrl(v string)`

SetContentUrl sets ContentUrl field to given value.

### HasContentUrl

`func (o *PregnancyContentElementMainEntityOfPageInner) HasContentUrl() bool`

HasContentUrl returns a boolean if a field has been set.

### SetContentUrlNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetContentUrlNil(b bool)`

 SetContentUrlNil sets the value for ContentUrl to be an explicit nil

### UnsetContentUrl
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetContentUrl()`

UnsetContentUrl ensures that no value is present for ContentUrl, not even an explicit nil
### GetEmbedUrl

`func (o *PregnancyContentElementMainEntityOfPageInner) GetEmbedUrl() string`

GetEmbedUrl returns the EmbedUrl field if non-nil, zero value otherwise.

### GetEmbedUrlOk

`func (o *PregnancyContentElementMainEntityOfPageInner) GetEmbedUrlOk() (*string, bool)`

GetEmbedUrlOk returns a tuple with the EmbedUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedUrl

`func (o *PregnancyContentElementMainEntityOfPageInner) SetEmbedUrl(v string)`

SetEmbedUrl sets EmbedUrl field to given value.

### HasEmbedUrl

`func (o *PregnancyContentElementMainEntityOfPageInner) HasEmbedUrl() bool`

HasEmbedUrl returns a boolean if a field has been set.

### SetEmbedUrlNil

`func (o *PregnancyContentElementMainEntityOfPageInner) SetEmbedUrlNil(b bool)`

 SetEmbedUrlNil sets the value for EmbedUrl to be an explicit nil

### UnsetEmbedUrl
`func (o *PregnancyContentElementMainEntityOfPageInner) UnsetEmbedUrl()`

UnsetEmbedUrl ensures that no value is present for EmbedUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


