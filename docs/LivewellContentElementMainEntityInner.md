# LivewellContentElementMainEntityInner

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
**Text** | Pointer to **NullableString** | Rendered video HTML or processed plain text. | [optional] 
**Links** | Pointer to [**[]LivewellAnswerLinksInner**](LivewellAnswerLinksInner.md) |  | [optional] 
**AcceptedAnswer** | Pointer to [**NullableLivewellAnswer**](LivewellAnswer.md) |  | [optional] 
**MainEntity** | Pointer to [**[]LivewellContentElementMainEntityInner**](LivewellContentElementMainEntityInner.md) |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]LivewellContentElementMainEntityInner**](LivewellContentElementMainEntityInner.md) |  | [optional] 
**HasPart** | Pointer to [**[]LivewellContentElementMainEntityInner**](LivewellContentElementMainEntityInner.md) |  | [optional] 
**EmbedUrl** | Pointer to **NullableString** |  | [optional] 
**ContentUrl** | Pointer to **NullableString** |  | [optional] 
**Duration** | Pointer to **NullableString** |  | [optional] 
**AlternateName** | Pointer to **NullableString** |  | [optional] 
**UploadDate** | Pointer to **NullableTime** |  | [optional] 
**LastReviewed** | Pointer to **[]string** |  | [optional] 
**ThumbnailUrl** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewLivewellContentElementMainEntityInner

`func NewLivewellContentElementMainEntityInner() *LivewellContentElementMainEntityInner`

NewLivewellContentElementMainEntityInner instantiates a new LivewellContentElementMainEntityInner object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLivewellContentElementMainEntityInnerWithDefaults

`func NewLivewellContentElementMainEntityInnerWithDefaults() *LivewellContentElementMainEntityInner`

NewLivewellContentElementMainEntityInnerWithDefaults instantiates a new LivewellContentElementMainEntityInner object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *LivewellContentElementMainEntityInner) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *LivewellContentElementMainEntityInner) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *LivewellContentElementMainEntityInner) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *LivewellContentElementMainEntityInner) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *LivewellContentElementMainEntityInner) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *LivewellContentElementMainEntityInner) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *LivewellContentElementMainEntityInner) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *LivewellContentElementMainEntityInner) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *LivewellContentElementMainEntityInner) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *LivewellContentElementMainEntityInner) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetIdentifier

`func (o *LivewellContentElementMainEntityInner) GetIdentifier() ConditionVideoObjectIdentifier`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *LivewellContentElementMainEntityInner) GetIdentifierOk() (*ConditionVideoObjectIdentifier, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *LivewellContentElementMainEntityInner) SetIdentifier(v ConditionVideoObjectIdentifier)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *LivewellContentElementMainEntityInner) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *LivewellContentElementMainEntityInner) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *LivewellContentElementMainEntityInner) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetPosition

`func (o *LivewellContentElementMainEntityInner) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *LivewellContentElementMainEntityInner) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *LivewellContentElementMainEntityInner) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *LivewellContentElementMainEntityInner) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *LivewellContentElementMainEntityInner) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *LivewellContentElementMainEntityInner) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetHeadline

`func (o *LivewellContentElementMainEntityInner) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *LivewellContentElementMainEntityInner) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *LivewellContentElementMainEntityInner) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *LivewellContentElementMainEntityInner) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *LivewellContentElementMainEntityInner) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *LivewellContentElementMainEntityInner) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetDescription

`func (o *LivewellContentElementMainEntityInner) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *LivewellContentElementMainEntityInner) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *LivewellContentElementMainEntityInner) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *LivewellContentElementMainEntityInner) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *LivewellContentElementMainEntityInner) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *LivewellContentElementMainEntityInner) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *LivewellContentElementMainEntityInner) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *LivewellContentElementMainEntityInner) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *LivewellContentElementMainEntityInner) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *LivewellContentElementMainEntityInner) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *LivewellContentElementMainEntityInner) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *LivewellContentElementMainEntityInner) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetText

`func (o *LivewellContentElementMainEntityInner) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *LivewellContentElementMainEntityInner) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *LivewellContentElementMainEntityInner) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *LivewellContentElementMainEntityInner) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *LivewellContentElementMainEntityInner) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *LivewellContentElementMainEntityInner) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetLinks

`func (o *LivewellContentElementMainEntityInner) GetLinks() []LivewellAnswerLinksInner`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *LivewellContentElementMainEntityInner) GetLinksOk() (*[]LivewellAnswerLinksInner, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *LivewellContentElementMainEntityInner) SetLinks(v []LivewellAnswerLinksInner)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *LivewellContentElementMainEntityInner) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetAcceptedAnswer

`func (o *LivewellContentElementMainEntityInner) GetAcceptedAnswer() LivewellAnswer`

GetAcceptedAnswer returns the AcceptedAnswer field if non-nil, zero value otherwise.

### GetAcceptedAnswerOk

`func (o *LivewellContentElementMainEntityInner) GetAcceptedAnswerOk() (*LivewellAnswer, bool)`

GetAcceptedAnswerOk returns a tuple with the AcceptedAnswer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcceptedAnswer

`func (o *LivewellContentElementMainEntityInner) SetAcceptedAnswer(v LivewellAnswer)`

SetAcceptedAnswer sets AcceptedAnswer field to given value.

### HasAcceptedAnswer

`func (o *LivewellContentElementMainEntityInner) HasAcceptedAnswer() bool`

HasAcceptedAnswer returns a boolean if a field has been set.

### SetAcceptedAnswerNil

`func (o *LivewellContentElementMainEntityInner) SetAcceptedAnswerNil(b bool)`

 SetAcceptedAnswerNil sets the value for AcceptedAnswer to be an explicit nil

### UnsetAcceptedAnswer
`func (o *LivewellContentElementMainEntityInner) UnsetAcceptedAnswer()`

UnsetAcceptedAnswer ensures that no value is present for AcceptedAnswer, not even an explicit nil
### GetMainEntity

`func (o *LivewellContentElementMainEntityInner) GetMainEntity() []LivewellContentElementMainEntityInner`

GetMainEntity returns the MainEntity field if non-nil, zero value otherwise.

### GetMainEntityOk

`func (o *LivewellContentElementMainEntityInner) GetMainEntityOk() (*[]LivewellContentElementMainEntityInner, bool)`

GetMainEntityOk returns a tuple with the MainEntity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntity

`func (o *LivewellContentElementMainEntityInner) SetMainEntity(v []LivewellContentElementMainEntityInner)`

SetMainEntity sets MainEntity field to given value.

### HasMainEntity

`func (o *LivewellContentElementMainEntityInner) HasMainEntity() bool`

HasMainEntity returns a boolean if a field has been set.

### GetMainEntityOfPage

`func (o *LivewellContentElementMainEntityInner) GetMainEntityOfPage() []LivewellContentElementMainEntityInner`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *LivewellContentElementMainEntityInner) GetMainEntityOfPageOk() (*[]LivewellContentElementMainEntityInner, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *LivewellContentElementMainEntityInner) SetMainEntityOfPage(v []LivewellContentElementMainEntityInner)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *LivewellContentElementMainEntityInner) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetHasPart

`func (o *LivewellContentElementMainEntityInner) GetHasPart() []LivewellContentElementMainEntityInner`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *LivewellContentElementMainEntityInner) GetHasPartOk() (*[]LivewellContentElementMainEntityInner, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *LivewellContentElementMainEntityInner) SetHasPart(v []LivewellContentElementMainEntityInner)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *LivewellContentElementMainEntityInner) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### GetEmbedUrl

`func (o *LivewellContentElementMainEntityInner) GetEmbedUrl() string`

GetEmbedUrl returns the EmbedUrl field if non-nil, zero value otherwise.

### GetEmbedUrlOk

`func (o *LivewellContentElementMainEntityInner) GetEmbedUrlOk() (*string, bool)`

GetEmbedUrlOk returns a tuple with the EmbedUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedUrl

`func (o *LivewellContentElementMainEntityInner) SetEmbedUrl(v string)`

SetEmbedUrl sets EmbedUrl field to given value.

### HasEmbedUrl

`func (o *LivewellContentElementMainEntityInner) HasEmbedUrl() bool`

HasEmbedUrl returns a boolean if a field has been set.

### SetEmbedUrlNil

`func (o *LivewellContentElementMainEntityInner) SetEmbedUrlNil(b bool)`

 SetEmbedUrlNil sets the value for EmbedUrl to be an explicit nil

### UnsetEmbedUrl
`func (o *LivewellContentElementMainEntityInner) UnsetEmbedUrl()`

UnsetEmbedUrl ensures that no value is present for EmbedUrl, not even an explicit nil
### GetContentUrl

`func (o *LivewellContentElementMainEntityInner) GetContentUrl() string`

GetContentUrl returns the ContentUrl field if non-nil, zero value otherwise.

### GetContentUrlOk

`func (o *LivewellContentElementMainEntityInner) GetContentUrlOk() (*string, bool)`

GetContentUrlOk returns a tuple with the ContentUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentUrl

`func (o *LivewellContentElementMainEntityInner) SetContentUrl(v string)`

SetContentUrl sets ContentUrl field to given value.

### HasContentUrl

`func (o *LivewellContentElementMainEntityInner) HasContentUrl() bool`

HasContentUrl returns a boolean if a field has been set.

### SetContentUrlNil

`func (o *LivewellContentElementMainEntityInner) SetContentUrlNil(b bool)`

 SetContentUrlNil sets the value for ContentUrl to be an explicit nil

### UnsetContentUrl
`func (o *LivewellContentElementMainEntityInner) UnsetContentUrl()`

UnsetContentUrl ensures that no value is present for ContentUrl, not even an explicit nil
### GetDuration

`func (o *LivewellContentElementMainEntityInner) GetDuration() string`

GetDuration returns the Duration field if non-nil, zero value otherwise.

### GetDurationOk

`func (o *LivewellContentElementMainEntityInner) GetDurationOk() (*string, bool)`

GetDurationOk returns a tuple with the Duration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuration

`func (o *LivewellContentElementMainEntityInner) SetDuration(v string)`

SetDuration sets Duration field to given value.

### HasDuration

`func (o *LivewellContentElementMainEntityInner) HasDuration() bool`

HasDuration returns a boolean if a field has been set.

### SetDurationNil

`func (o *LivewellContentElementMainEntityInner) SetDurationNil(b bool)`

 SetDurationNil sets the value for Duration to be an explicit nil

### UnsetDuration
`func (o *LivewellContentElementMainEntityInner) UnsetDuration()`

UnsetDuration ensures that no value is present for Duration, not even an explicit nil
### GetAlternateName

`func (o *LivewellContentElementMainEntityInner) GetAlternateName() string`

GetAlternateName returns the AlternateName field if non-nil, zero value otherwise.

### GetAlternateNameOk

`func (o *LivewellContentElementMainEntityInner) GetAlternateNameOk() (*string, bool)`

GetAlternateNameOk returns a tuple with the AlternateName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlternateName

`func (o *LivewellContentElementMainEntityInner) SetAlternateName(v string)`

SetAlternateName sets AlternateName field to given value.

### HasAlternateName

`func (o *LivewellContentElementMainEntityInner) HasAlternateName() bool`

HasAlternateName returns a boolean if a field has been set.

### SetAlternateNameNil

`func (o *LivewellContentElementMainEntityInner) SetAlternateNameNil(b bool)`

 SetAlternateNameNil sets the value for AlternateName to be an explicit nil

### UnsetAlternateName
`func (o *LivewellContentElementMainEntityInner) UnsetAlternateName()`

UnsetAlternateName ensures that no value is present for AlternateName, not even an explicit nil
### GetUploadDate

`func (o *LivewellContentElementMainEntityInner) GetUploadDate() time.Time`

GetUploadDate returns the UploadDate field if non-nil, zero value otherwise.

### GetUploadDateOk

`func (o *LivewellContentElementMainEntityInner) GetUploadDateOk() (*time.Time, bool)`

GetUploadDateOk returns a tuple with the UploadDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadDate

`func (o *LivewellContentElementMainEntityInner) SetUploadDate(v time.Time)`

SetUploadDate sets UploadDate field to given value.

### HasUploadDate

`func (o *LivewellContentElementMainEntityInner) HasUploadDate() bool`

HasUploadDate returns a boolean if a field has been set.

### SetUploadDateNil

`func (o *LivewellContentElementMainEntityInner) SetUploadDateNil(b bool)`

 SetUploadDateNil sets the value for UploadDate to be an explicit nil

### UnsetUploadDate
`func (o *LivewellContentElementMainEntityInner) UnsetUploadDate()`

UnsetUploadDate ensures that no value is present for UploadDate, not even an explicit nil
### GetLastReviewed

`func (o *LivewellContentElementMainEntityInner) GetLastReviewed() []string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *LivewellContentElementMainEntityInner) GetLastReviewedOk() (*[]string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *LivewellContentElementMainEntityInner) SetLastReviewed(v []string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *LivewellContentElementMainEntityInner) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### SetLastReviewedNil

`func (o *LivewellContentElementMainEntityInner) SetLastReviewedNil(b bool)`

 SetLastReviewedNil sets the value for LastReviewed to be an explicit nil

### UnsetLastReviewed
`func (o *LivewellContentElementMainEntityInner) UnsetLastReviewed()`

UnsetLastReviewed ensures that no value is present for LastReviewed, not even an explicit nil
### GetThumbnailUrl

`func (o *LivewellContentElementMainEntityInner) GetThumbnailUrl() string`

GetThumbnailUrl returns the ThumbnailUrl field if non-nil, zero value otherwise.

### GetThumbnailUrlOk

`func (o *LivewellContentElementMainEntityInner) GetThumbnailUrlOk() (*string, bool)`

GetThumbnailUrlOk returns a tuple with the ThumbnailUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailUrl

`func (o *LivewellContentElementMainEntityInner) SetThumbnailUrl(v string)`

SetThumbnailUrl sets ThumbnailUrl field to given value.

### HasThumbnailUrl

`func (o *LivewellContentElementMainEntityInner) HasThumbnailUrl() bool`

HasThumbnailUrl returns a boolean if a field has been set.

### SetThumbnailUrlNil

`func (o *LivewellContentElementMainEntityInner) SetThumbnailUrlNil(b bool)`

 SetThumbnailUrlNil sets the value for ThumbnailUrl to be an explicit nil

### UnsetThumbnailUrl
`func (o *LivewellContentElementMainEntityInner) UnsetThumbnailUrl()`

UnsetThumbnailUrl ensures that no value is present for ThumbnailUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


