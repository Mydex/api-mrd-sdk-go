# LivewellDataHasPartInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** |  | [optional] 
**HasHealthAspect** | Pointer to **NullableString** |  | [optional] 
**Url** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Headline** | Pointer to **NullableString** |  | [optional] 
**HasPart** | Pointer to [**[]LivewellContentElementMainEntityInner**](LivewellContentElementMainEntityInner.md) |  | [optional] 
**Name** | Pointer to **NullableString** |  | [optional] 
**Identifier** | Pointer to [**NullableConditionVideoObjectIdentifier**](ConditionVideoObjectIdentifier.md) |  | [optional] 
**Position** | Pointer to **NullableInt32** |  | [optional] 
**Text** | Pointer to **NullableString** | Rendered video HTML or processed plain text. | [optional] 
**Links** | Pointer to [**[]LivewellAnswerLinksInner**](LivewellAnswerLinksInner.md) |  | [optional] 
**AcceptedAnswer** | Pointer to [**NullableLivewellAnswer**](LivewellAnswer.md) |  | [optional] 
**MainEntity** | Pointer to [**[]LivewellContentElementMainEntityInner**](LivewellContentElementMainEntityInner.md) |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]LivewellContentElementMainEntityInner**](LivewellContentElementMainEntityInner.md) |  | [optional] 
**EmbedUrl** | Pointer to **NullableString** |  | [optional] 
**ContentUrl** | Pointer to **NullableString** |  | [optional] 
**Duration** | Pointer to **NullableString** |  | [optional] 
**AlternateName** | Pointer to **NullableString** |  | [optional] 
**UploadDate** | Pointer to **NullableTime** |  | [optional] 
**LastReviewed** | Pointer to **[]string** |  | [optional] 
**ThumbnailUrl** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewLivewellDataHasPartInner

`func NewLivewellDataHasPartInner() *LivewellDataHasPartInner`

NewLivewellDataHasPartInner instantiates a new LivewellDataHasPartInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLivewellDataHasPartInnerWithDefaults

`func NewLivewellDataHasPartInnerWithDefaults() *LivewellDataHasPartInner`

NewLivewellDataHasPartInnerWithDefaults instantiates a new LivewellDataHasPartInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *LivewellDataHasPartInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *LivewellDataHasPartInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *LivewellDataHasPartInner) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *LivewellDataHasPartInner) HasType() bool`

HasType returns a boolean if a field has been set.

### GetHasHealthAspect

`func (o *LivewellDataHasPartInner) GetHasHealthAspect() string`

GetHasHealthAspect returns the HasHealthAspect field if non-nil, zero value otherwise.

### GetHasHealthAspectOk

`func (o *LivewellDataHasPartInner) GetHasHealthAspectOk() (*string, bool)`

GetHasHealthAspectOk returns a tuple with the HasHealthAspect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasHealthAspect

`func (o *LivewellDataHasPartInner) SetHasHealthAspect(v string)`

SetHasHealthAspect sets HasHealthAspect field to given value.

### HasHasHealthAspect

`func (o *LivewellDataHasPartInner) HasHasHealthAspect() bool`

HasHasHealthAspect returns a boolean if a field has been set.

### SetHasHealthAspectNil

`func (o *LivewellDataHasPartInner) SetHasHealthAspectNil(b bool)`

 SetHasHealthAspectNil sets the value for HasHealthAspect to be an explicit nil

### UnsetHasHealthAspect
`func (o *LivewellDataHasPartInner) UnsetHasHealthAspect()`

UnsetHasHealthAspect ensures that no value is present for HasHealthAspect, not even an explicit nil
### GetUrl

`func (o *LivewellDataHasPartInner) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *LivewellDataHasPartInner) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *LivewellDataHasPartInner) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *LivewellDataHasPartInner) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *LivewellDataHasPartInner) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *LivewellDataHasPartInner) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetDescription

`func (o *LivewellDataHasPartInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *LivewellDataHasPartInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *LivewellDataHasPartInner) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *LivewellDataHasPartInner) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *LivewellDataHasPartInner) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *LivewellDataHasPartInner) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetHeadline

`func (o *LivewellDataHasPartInner) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *LivewellDataHasPartInner) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *LivewellDataHasPartInner) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *LivewellDataHasPartInner) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *LivewellDataHasPartInner) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *LivewellDataHasPartInner) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetHasPart

`func (o *LivewellDataHasPartInner) GetHasPart() []LivewellContentElementMainEntityInner`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *LivewellDataHasPartInner) GetHasPartOk() (*[]LivewellContentElementMainEntityInner, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *LivewellDataHasPartInner) SetHasPart(v []LivewellContentElementMainEntityInner)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *LivewellDataHasPartInner) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### GetName

`func (o *LivewellDataHasPartInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *LivewellDataHasPartInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *LivewellDataHasPartInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *LivewellDataHasPartInner) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *LivewellDataHasPartInner) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *LivewellDataHasPartInner) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetIdentifier

`func (o *LivewellDataHasPartInner) GetIdentifier() ConditionVideoObjectIdentifier`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *LivewellDataHasPartInner) GetIdentifierOk() (*ConditionVideoObjectIdentifier, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *LivewellDataHasPartInner) SetIdentifier(v ConditionVideoObjectIdentifier)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *LivewellDataHasPartInner) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *LivewellDataHasPartInner) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *LivewellDataHasPartInner) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetPosition

`func (o *LivewellDataHasPartInner) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *LivewellDataHasPartInner) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *LivewellDataHasPartInner) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *LivewellDataHasPartInner) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *LivewellDataHasPartInner) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *LivewellDataHasPartInner) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetText

`func (o *LivewellDataHasPartInner) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *LivewellDataHasPartInner) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *LivewellDataHasPartInner) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *LivewellDataHasPartInner) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *LivewellDataHasPartInner) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *LivewellDataHasPartInner) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetLinks

`func (o *LivewellDataHasPartInner) GetLinks() []LivewellAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *LivewellDataHasPartInner) GetLinksOk() (*[]LivewellAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *LivewellDataHasPartInner) SetLinks(v []LivewellAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *LivewellDataHasPartInner) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetAcceptedAnswer

`func (o *LivewellDataHasPartInner) GetAcceptedAnswer() LivewellAnswer`

GetAcceptedAnswer returns the AcceptedAnswer field if non-nil, zero value otherwise.

### GetAcceptedAnswerOk

`func (o *LivewellDataHasPartInner) GetAcceptedAnswerOk() (*LivewellAnswer, bool)`

GetAcceptedAnswerOk returns a tuple with the AcceptedAnswer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptedAnswer

`func (o *LivewellDataHasPartInner) SetAcceptedAnswer(v LivewellAnswer)`

SetAcceptedAnswer sets AcceptedAnswer field to given value.

### HasAcceptedAnswer

`func (o *LivewellDataHasPartInner) HasAcceptedAnswer() bool`

HasAcceptedAnswer returns a boolean if a field has been set.

### SetAcceptedAnswerNil

`func (o *LivewellDataHasPartInner) SetAcceptedAnswerNil(b bool)`

 SetAcceptedAnswerNil sets the value for AcceptedAnswer to be an explicit nil

### UnsetAcceptedAnswer
`func (o *LivewellDataHasPartInner) UnsetAcceptedAnswer()`

UnsetAcceptedAnswer ensures that no value is present for AcceptedAnswer, not even an explicit nil
### GetMainEntity

`func (o *LivewellDataHasPartInner) GetMainEntity() []LivewellContentElementMainEntityInner`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *LivewellDataHasPartInner) GetMainEntityOk() (*[]LivewellContentElementMainEntityInner, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *LivewellDataHasPartInner) SetMainEntity(v []LivewellContentElementMainEntityInner)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *LivewellDataHasPartInner) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### GetMainEntityOfPage

`func (o *LivewellDataHasPartInner) GetMainEntityOfPage() []LivewellContentElementMainEntityInner`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *LivewellDataHasPartInner) GetMainEntityOfPageOk() (*[]LivewellContentElementMainEntityInner, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *LivewellDataHasPartInner) SetMainEntityOfPage(v []LivewellContentElementMainEntityInner)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *LivewellDataHasPartInner) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetEmbedUrl

`func (o *LivewellDataHasPartInner) GetEmbedUrl() string`

GetEmbedUrl returns the EmbedUrl field if non-nil, zero value otherwise.

### GetEmbedUrlOk

`func (o *LivewellDataHasPartInner) GetEmbedUrlOk() (*string, bool)`

GetEmbedUrlOk returns a tuple with the EmbedUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedUrl

`func (o *LivewellDataHasPartInner) SetEmbedUrl(v string)`

SetEmbedUrl sets EmbedUrl field to given value.

### HasEmbedUrl

`func (o *LivewellDataHasPartInner) HasEmbedUrl() bool`

HasEmbedUrl returns a boolean if a field has been set.

### SetEmbedUrlNil

`func (o *LivewellDataHasPartInner) SetEmbedUrlNil(b bool)`

 SetEmbedUrlNil sets the value for EmbedUrl to be an explicit nil

### UnsetEmbedUrl
`func (o *LivewellDataHasPartInner) UnsetEmbedUrl()`

UnsetEmbedUrl ensures that no value is present for EmbedUrl, not even an explicit nil
### GetContentUrl

`func (o *LivewellDataHasPartInner) GetContentUrl() string`

GetContentUrl returns the ContentUrl field if non-nil, zero value otherwise.

### GetContentUrlOk

`func (o *LivewellDataHasPartInner) GetContentUrlOk() (*string, bool)`

GetContentUrlOk returns a tuple with the ContentUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentUrl

`func (o *LivewellDataHasPartInner) SetContentUrl(v string)`

SetContentUrl sets ContentUrl field to given value.

### HasContentUrl

`func (o *LivewellDataHasPartInner) HasContentUrl() bool`

HasContentUrl returns a boolean if a field has been set.

### SetContentUrlNil

`func (o *LivewellDataHasPartInner) SetContentUrlNil(b bool)`

 SetContentUrlNil sets the value for ContentUrl to be an explicit nil

### UnsetContentUrl
`func (o *LivewellDataHasPartInner) UnsetContentUrl()`

UnsetContentUrl ensures that no value is present for ContentUrl, not even an explicit nil
### GetDuration

`func (o *LivewellDataHasPartInner) GetDuration() string`

GetDuration returns the Duration field if non-nil, zero value otherwise.

### GetDurationOk

`func (o *LivewellDataHasPartInner) GetDurationOk() (*string, bool)`

GetDurationOk returns a tuple with the Duration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuration

`func (o *LivewellDataHasPartInner) SetDuration(v string)`

SetDuration sets Duration field to given value.

### HasDuration

`func (o *LivewellDataHasPartInner) HasDuration() bool`

HasDuration returns a boolean if a field has been set.

### SetDurationNil

`func (o *LivewellDataHasPartInner) SetDurationNil(b bool)`

 SetDurationNil sets the value for Duration to be an explicit nil

### UnsetDuration
`func (o *LivewellDataHasPartInner) UnsetDuration()`

UnsetDuration ensures that no value is present for Duration, not even an explicit nil
### GetAlternateName

`func (o *LivewellDataHasPartInner) GetAlternateName() string`

GetAlternateName returns the AlternateName field if non-nil, zero value otherwise.

### GetAlternateNameOk

`func (o *LivewellDataHasPartInner) GetAlternateNameOk() (*string, bool)`

GetAlternateNameOk returns a tuple with the AlternateName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlternateName

`func (o *LivewellDataHasPartInner) SetAlternateName(v string)`

SetAlternateName sets AlternateName field to given value.

### HasAlternateName

`func (o *LivewellDataHasPartInner) HasAlternateName() bool`

HasAlternateName returns a boolean if a field has been set.

### SetAlternateNameNil

`func (o *LivewellDataHasPartInner) SetAlternateNameNil(b bool)`

 SetAlternateNameNil sets the value for AlternateName to be an explicit nil

### UnsetAlternateName
`func (o *LivewellDataHasPartInner) UnsetAlternateName()`

UnsetAlternateName ensures that no value is present for AlternateName, not even an explicit nil
### GetUploadDate

`func (o *LivewellDataHasPartInner) GetUploadDate() time.Time`

GetUploadDate returns the UploadDate field if non-nil, zero value otherwise.

### GetUploadDateOk

`func (o *LivewellDataHasPartInner) GetUploadDateOk() (*time.Time, bool)`

GetUploadDateOk returns a tuple with the UploadDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadDate

`func (o *LivewellDataHasPartInner) SetUploadDate(v time.Time)`

SetUploadDate sets UploadDate field to given value.

### HasUploadDate

`func (o *LivewellDataHasPartInner) HasUploadDate() bool`

HasUploadDate returns a boolean if a field has been set.

### SetUploadDateNil

`func (o *LivewellDataHasPartInner) SetUploadDateNil(b bool)`

 SetUploadDateNil sets the value for UploadDate to be an explicit nil

### UnsetUploadDate
`func (o *LivewellDataHasPartInner) UnsetUploadDate()`

UnsetUploadDate ensures that no value is present for UploadDate, not even an explicit nil
### GetLastReviewed

`func (o *LivewellDataHasPartInner) GetLastReviewed() []string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *LivewellDataHasPartInner) GetLastReviewedOk() (*[]string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *LivewellDataHasPartInner) SetLastReviewed(v []string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *LivewellDataHasPartInner) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### SetLastReviewedNil

`func (o *LivewellDataHasPartInner) SetLastReviewedNil(b bool)`

 SetLastReviewedNil sets the value for LastReviewed to be an explicit nil

### UnsetLastReviewed
`func (o *LivewellDataHasPartInner) UnsetLastReviewed()`

UnsetLastReviewed ensures that no value is present for LastReviewed, not even an explicit nil
### GetThumbnailUrl

`func (o *LivewellDataHasPartInner) GetThumbnailUrl() string`

GetThumbnailUrl returns the ThumbnailUrl field if non-nil, zero value otherwise.

### GetThumbnailUrlOk

`func (o *LivewellDataHasPartInner) GetThumbnailUrlOk() (*string, bool)`

GetThumbnailUrlOk returns a tuple with the ThumbnailUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailUrl

`func (o *LivewellDataHasPartInner) SetThumbnailUrl(v string)`

SetThumbnailUrl sets ThumbnailUrl field to given value.

### HasThumbnailUrl

`func (o *LivewellDataHasPartInner) HasThumbnailUrl() bool`

HasThumbnailUrl returns a boolean if a field has been set.

### SetThumbnailUrlNil

`func (o *LivewellDataHasPartInner) SetThumbnailUrlNil(b bool)`

 SetThumbnailUrlNil sets the value for ThumbnailUrl to be an explicit nil

### UnsetThumbnailUrl
`func (o *LivewellDataHasPartInner) UnsetThumbnailUrl()`

UnsetThumbnailUrl ensures that no value is present for ThumbnailUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


