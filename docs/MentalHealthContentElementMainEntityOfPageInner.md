# MentalHealthContentElementMainEntityOfPageInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **NullableString** |  | [optional] 
**Identifier** | Pointer to [**NullableConditionVideoObjectIdentifier**](ConditionVideoObjectIdentifier.md) |  | [optional] 
**Position** | Pointer to **NullableInt32** |  | [optional] 
**Headline** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Url** | Pointer to **NullableString** |  | [optional] 
**Text** | Pointer to **NullableString** |  | [optional] 
**Caption** | Pointer to **NullableString** | Caption content when supplied by the source. This is processed by the content formatter. | [optional] 
**Credit** | Pointer to **NullableString** | Credit content when supplied by the source. This is processed by the content formatter. | [optional] 
**Links** | Pointer to [**[]MentalHealthAnswerLinksInner**](MentalHealthAnswerLinksInner.md) |  | [optional] 
**AcceptedAnswer** | Pointer to [**NullableMentalHealthAnswer**](MentalHealthAnswer.md) |  | [optional] 
**MainEntity** | Pointer to [**NullableMentalHealthContentElementMainEntity**](MentalHealthContentElementMainEntity.md) |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]MentalHealthContentElementMainEntityOfPageInner**](MentalHealthContentElementMainEntityOfPageInner.md) |  | [optional] 
**HasPart** | Pointer to [**[]MentalHealthContentElementMainEntityOfPageInner**](MentalHealthContentElementMainEntityOfPageInner.md) |  | [optional] 
**EmbedUrl** | Pointer to **NullableString** |  | [optional] 
**ContentUrl** | Pointer to **NullableString** |  | [optional] 
**Duration** | Pointer to **NullableString** | ISO 8601 media duration. | [optional] 
**AlternateName** | Pointer to **NullableString** |  | [optional] 
**UploadDate** | Pointer to **NullableTime** |  | [optional] 
**LastReviewed** | Pointer to **[]string** |  | [optional] 
**ThumbnailUrl** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewMentalHealthContentElementMainEntityOfPageInner

`func NewMentalHealthContentElementMainEntityOfPageInner() *MentalHealthContentElementMainEntityOfPageInner`

NewMentalHealthContentElementMainEntityOfPageInner instantiates a new MentalHealthContentElementMainEntityOfPageInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMentalHealthContentElementMainEntityOfPageInnerWithDefaults

`func NewMentalHealthContentElementMainEntityOfPageInnerWithDefaults() *MentalHealthContentElementMainEntityOfPageInner`

NewMentalHealthContentElementMainEntityOfPageInnerWithDefaults instantiates a new MentalHealthContentElementMainEntityOfPageInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetIdentifier

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetIdentifier() ConditionVideoObjectIdentifier`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetIdentifierOk() (*ConditionVideoObjectIdentifier, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetIdentifier(v ConditionVideoObjectIdentifier)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetPosition

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetHeadline

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetDescription

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetText

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetCaption

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetCaption() string`

GetCaption returns the Caption field if non-nil, zero value otherwise.

### GetCaptionOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetCaptionOk() (*string, bool)`

GetCaptionOk returns a tuple with the Caption field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCaption

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetCaption(v string)`

SetCaption sets Caption field to given value.

### HasCaption

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasCaption() bool`

HasCaption returns a boolean if a field has been set.

### SetCaptionNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetCaptionNil(b bool)`

 SetCaptionNil sets the value for Caption to be an explicit nil

### UnsetCaption
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetCaption()`

UnsetCaption ensures that no value is present for Caption, not even an explicit nil
### GetCredit

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetCredit() string`

GetCredit returns the Credit field if non-nil, zero value otherwise.

### GetCreditOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetCreditOk() (*string, bool)`

GetCreditOk returns a tuple with the Credit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCredit

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetCredit(v string)`

SetCredit sets Credit field to given value.

### HasCredit

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasCredit() bool`

HasCredit returns a boolean if a field has been set.

### SetCreditNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetCreditNil(b bool)`

 SetCreditNil sets the value for Credit to be an explicit nil

### UnsetCredit
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetCredit()`

UnsetCredit ensures that no value is present for Credit, not even an explicit nil
### GetLinks

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetLinks() []MentalHealthAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetLinksOk() (*[]MentalHealthAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetLinks(v []MentalHealthAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### SetLinksNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetLinksNil(b bool)`

 SetLinksNil sets the value for Links to be an explicit nil

### UnsetLinks
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetLinks()`

UnsetLinks ensures that no value is present for Links, not even an explicit nil
### GetAcceptedAnswer

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetAcceptedAnswer() MentalHealthAnswer`

GetAcceptedAnswer returns the AcceptedAnswer field if non-nil, zero value otherwise.

### GetAcceptedAnswerOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetAcceptedAnswerOk() (*MentalHealthAnswer, bool)`

GetAcceptedAnswerOk returns a tuple with the AcceptedAnswer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptedAnswer

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetAcceptedAnswer(v MentalHealthAnswer)`

SetAcceptedAnswer sets AcceptedAnswer field to given value.

### HasAcceptedAnswer

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasAcceptedAnswer() bool`

HasAcceptedAnswer returns a boolean if a field has been set.

### SetAcceptedAnswerNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetAcceptedAnswerNil(b bool)`

 SetAcceptedAnswerNil sets the value for AcceptedAnswer to be an explicit nil

### UnsetAcceptedAnswer
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetAcceptedAnswer()`

UnsetAcceptedAnswer ensures that no value is present for AcceptedAnswer, not even an explicit nil
### GetMainEntity

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetMainEntity() MentalHealthContentElementMainEntity`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetMainEntityOk() (*MentalHealthContentElementMainEntity, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetMainEntity(v MentalHealthContentElementMainEntity)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### SetMainEntityNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetMainEntityNil(b bool)`

 SetMainEntityNil sets the value for MainEntity to be an explicit nil

### UnsetMainEntity
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetMainEntity()`

UnsetMainEntity ensures that no value is present for MainEntity, not even an explicit nil
### GetMainEntityOfPage

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetMainEntityOfPage() []MentalHealthContentElementMainEntityOfPageInner`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetMainEntityOfPageOk() (*[]MentalHealthContentElementMainEntityOfPageInner, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetMainEntityOfPage(v []MentalHealthContentElementMainEntityOfPageInner)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### SetMainEntityOfPageNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetMainEntityOfPageNil(b bool)`

 SetMainEntityOfPageNil sets the value for MainEntityOfPage to be an explicit nil

### UnsetMainEntityOfPage
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetMainEntityOfPage()`

UnsetMainEntityOfPage ensures that no value is present for MainEntityOfPage, not even an explicit nil
### GetHasPart

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetHasPart() []MentalHealthContentElementMainEntityOfPageInner`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetHasPartOk() (*[]MentalHealthContentElementMainEntityOfPageInner, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetHasPart(v []MentalHealthContentElementMainEntityOfPageInner)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### SetHasPartNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetHasPartNil(b bool)`

 SetHasPartNil sets the value for HasPart to be an explicit nil

### UnsetHasPart
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetHasPart()`

UnsetHasPart ensures that no value is present for HasPart, not even an explicit nil
### GetEmbedUrl

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetEmbedUrl() string`

GetEmbedUrl returns the EmbedUrl field if non-nil, zero value otherwise.

### GetEmbedUrlOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetEmbedUrlOk() (*string, bool)`

GetEmbedUrlOk returns a tuple with the EmbedUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedUrl

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetEmbedUrl(v string)`

SetEmbedUrl sets EmbedUrl field to given value.

### HasEmbedUrl

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasEmbedUrl() bool`

HasEmbedUrl returns a boolean if a field has been set.

### SetEmbedUrlNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetEmbedUrlNil(b bool)`

 SetEmbedUrlNil sets the value for EmbedUrl to be an explicit nil

### UnsetEmbedUrl
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetEmbedUrl()`

UnsetEmbedUrl ensures that no value is present for EmbedUrl, not even an explicit nil
### GetContentUrl

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetContentUrl() string`

GetContentUrl returns the ContentUrl field if non-nil, zero value otherwise.

### GetContentUrlOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetContentUrlOk() (*string, bool)`

GetContentUrlOk returns a tuple with the ContentUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentUrl

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetContentUrl(v string)`

SetContentUrl sets ContentUrl field to given value.

### HasContentUrl

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasContentUrl() bool`

HasContentUrl returns a boolean if a field has been set.

### SetContentUrlNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetContentUrlNil(b bool)`

 SetContentUrlNil sets the value for ContentUrl to be an explicit nil

### UnsetContentUrl
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetContentUrl()`

UnsetContentUrl ensures that no value is present for ContentUrl, not even an explicit nil
### GetDuration

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetDuration() string`

GetDuration returns the Duration field if non-nil, zero value otherwise.

### GetDurationOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetDurationOk() (*string, bool)`

GetDurationOk returns a tuple with the Duration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuration

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetDuration(v string)`

SetDuration sets Duration field to given value.

### HasDuration

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasDuration() bool`

HasDuration returns a boolean if a field has been set.

### SetDurationNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetDurationNil(b bool)`

 SetDurationNil sets the value for Duration to be an explicit nil

### UnsetDuration
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetDuration()`

UnsetDuration ensures that no value is present for Duration, not even an explicit nil
### GetAlternateName

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetAlternateName() string`

GetAlternateName returns the AlternateName field if non-nil, zero value otherwise.

### GetAlternateNameOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetAlternateNameOk() (*string, bool)`

GetAlternateNameOk returns a tuple with the AlternateName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlternateName

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetAlternateName(v string)`

SetAlternateName sets AlternateName field to given value.

### HasAlternateName

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasAlternateName() bool`

HasAlternateName returns a boolean if a field has been set.

### SetAlternateNameNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetAlternateNameNil(b bool)`

 SetAlternateNameNil sets the value for AlternateName to be an explicit nil

### UnsetAlternateName
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetAlternateName()`

UnsetAlternateName ensures that no value is present for AlternateName, not even an explicit nil
### GetUploadDate

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetUploadDate() time.Time`

GetUploadDate returns the UploadDate field if non-nil, zero value otherwise.

### GetUploadDateOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetUploadDateOk() (*time.Time, bool)`

GetUploadDateOk returns a tuple with the UploadDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadDate

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetUploadDate(v time.Time)`

SetUploadDate sets UploadDate field to given value.

### HasUploadDate

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasUploadDate() bool`

HasUploadDate returns a boolean if a field has been set.

### SetUploadDateNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetUploadDateNil(b bool)`

 SetUploadDateNil sets the value for UploadDate to be an explicit nil

### UnsetUploadDate
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetUploadDate()`

UnsetUploadDate ensures that no value is present for UploadDate, not even an explicit nil
### GetLastReviewed

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetLastReviewed() []string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetLastReviewedOk() (*[]string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetLastReviewed(v []string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### SetLastReviewedNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetLastReviewedNil(b bool)`

 SetLastReviewedNil sets the value for LastReviewed to be an explicit nil

### UnsetLastReviewed
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetLastReviewed()`

UnsetLastReviewed ensures that no value is present for LastReviewed, not even an explicit nil
### GetThumbnailUrl

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetThumbnailUrl() string`

GetThumbnailUrl returns the ThumbnailUrl field if non-nil, zero value otherwise.

### GetThumbnailUrlOk

`func (o *MentalHealthContentElementMainEntityOfPageInner) GetThumbnailUrlOk() (*string, bool)`

GetThumbnailUrlOk returns a tuple with the ThumbnailUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailUrl

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetThumbnailUrl(v string)`

SetThumbnailUrl sets ThumbnailUrl field to given value.

### HasThumbnailUrl

`func (o *MentalHealthContentElementMainEntityOfPageInner) HasThumbnailUrl() bool`

HasThumbnailUrl returns a boolean if a field has been set.

### SetThumbnailUrlNil

`func (o *MentalHealthContentElementMainEntityOfPageInner) SetThumbnailUrlNil(b bool)`

 SetThumbnailUrlNil sets the value for ThumbnailUrl to be an explicit nil

### UnsetThumbnailUrl
`func (o *MentalHealthContentElementMainEntityOfPageInner) UnsetThumbnailUrl()`

UnsetThumbnailUrl ensures that no value is present for ThumbnailUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


