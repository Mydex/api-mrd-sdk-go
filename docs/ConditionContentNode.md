# ConditionContentNode

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** |  | [optional] 
**Identifier** | Pointer to [**NullableConditionVideoObjectIdentifier**](ConditionVideoObjectIdentifier.md) |  | [optional] 
**Name** | Pointer to **NullableString** |  | [optional] 
**Position** | Pointer to **NullableInt32** |  | [optional] 
**Headline** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Text** | Pointer to **NullableString** | HTML video markup when no_html is false, or processed plain text when no_html is enabled. | [optional] 
**Url** | Pointer to **NullableString** |  | [optional] 
**HasHealthAspect** | Pointer to **NullableString** |  | [optional] 
**Links** | Pointer to [**[]ConditionLinkValue**](ConditionLinkValue.md) |  | [optional] 
**PotentialAction** | Pointer to [**ConditionPotentialAction**](ConditionPotentialAction.md) |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]ConditionContentNode**](ConditionContentNode.md) |  | [optional] 
**HasPart** | Pointer to [**[]ConditionContentNode**](ConditionContentNode.md) |  | [optional] 
**EmbedUrl** | Pointer to **NullableString** |  | [optional] 
**ContentUrl** | Pointer to **NullableString** |  | [optional] 
**Duration** | Pointer to **NullableString** |  | [optional] 
**AlternateName** | Pointer to **NullableString** |  | [optional] 
**UploadDate** | Pointer to **NullableTime** |  | [optional] 
**LastReviewed** | Pointer to **[]string** |  | [optional] 
**ThumbnailUrl** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewConditionContentNode

`func NewConditionContentNode() *ConditionContentNode`

NewConditionContentNode instantiates a new ConditionContentNode object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConditionContentNodeWithDefaults

`func NewConditionContentNodeWithDefaults() *ConditionContentNode`

NewConditionContentNodeWithDefaults instantiates a new ConditionContentNode object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ConditionContentNode) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ConditionContentNode) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ConditionContentNode) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *ConditionContentNode) HasType() bool`

HasType returns a boolean if a field has been set.

### GetIdentifier

`func (o *ConditionContentNode) GetIdentifier() ConditionVideoObjectIdentifier`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *ConditionContentNode) GetIdentifierOk() (*ConditionVideoObjectIdentifier, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *ConditionContentNode) SetIdentifier(v ConditionVideoObjectIdentifier)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *ConditionContentNode) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *ConditionContentNode) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *ConditionContentNode) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetName

`func (o *ConditionContentNode) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ConditionContentNode) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ConditionContentNode) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ConditionContentNode) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *ConditionContentNode) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *ConditionContentNode) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetPosition

`func (o *ConditionContentNode) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *ConditionContentNode) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *ConditionContentNode) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *ConditionContentNode) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *ConditionContentNode) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *ConditionContentNode) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetHeadline

`func (o *ConditionContentNode) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *ConditionContentNode) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *ConditionContentNode) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *ConditionContentNode) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *ConditionContentNode) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *ConditionContentNode) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetDescription

`func (o *ConditionContentNode) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ConditionContentNode) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ConditionContentNode) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ConditionContentNode) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *ConditionContentNode) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *ConditionContentNode) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetText

`func (o *ConditionContentNode) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *ConditionContentNode) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *ConditionContentNode) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *ConditionContentNode) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *ConditionContentNode) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *ConditionContentNode) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetUrl

`func (o *ConditionContentNode) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *ConditionContentNode) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *ConditionContentNode) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *ConditionContentNode) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *ConditionContentNode) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *ConditionContentNode) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetHasHealthAspect

`func (o *ConditionContentNode) GetHasHealthAspect() string`

GetHasHealthAspect returns the HasHealthAspect field if non-nil, zero value otherwise.

### GetHasHealthAspectOk

`func (o *ConditionContentNode) GetHasHealthAspectOk() (*string, bool)`

GetHasHealthAspectOk returns a tuple with the HasHealthAspect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasHealthAspect

`func (o *ConditionContentNode) SetHasHealthAspect(v string)`

SetHasHealthAspect sets HasHealthAspect field to given value.

### HasHasHealthAspect

`func (o *ConditionContentNode) HasHasHealthAspect() bool`

HasHasHealthAspect returns a boolean if a field has been set.

### SetHasHealthAspectNil

`func (o *ConditionContentNode) SetHasHealthAspectNil(b bool)`

 SetHasHealthAspectNil sets the value for HasHealthAspect to be an explicit nil

### UnsetHasHealthAspect
`func (o *ConditionContentNode) UnsetHasHealthAspect()`

UnsetHasHealthAspect ensures that no value is present for HasHealthAspect, not even an explicit nil
### GetLinks

`func (o *ConditionContentNode) GetLinks() []ConditionLinkValue`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *ConditionContentNode) GetLinksOk() (*[]ConditionLinkValue, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *ConditionContentNode) SetLinks(v []ConditionLinkValue)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *ConditionContentNode) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetPotentialAction

`func (o *ConditionContentNode) GetPotentialAction() ConditionPotentialAction`

GetPotentialAction returns the PotentialAction field if non-nil, zero value otherwise.

### GetPotentialActionOk

`func (o *ConditionContentNode) GetPotentialActionOk() (*ConditionPotentialAction, bool)`

GetPotentialActionOk returns a tuple with the PotentialAction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPotentialAction

`func (o *ConditionContentNode) SetPotentialAction(v ConditionPotentialAction)`

SetPotentialAction sets PotentialAction field to given value.

### HasPotentialAction

`func (o *ConditionContentNode) HasPotentialAction() bool`

HasPotentialAction returns a boolean if a field has been set.

### GetMainEntityOfPage

`func (o *ConditionContentNode) GetMainEntityOfPage() []ConditionContentNode`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *ConditionContentNode) GetMainEntityOfPageOk() (*[]ConditionContentNode, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *ConditionContentNode) SetMainEntityOfPage(v []ConditionContentNode)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *ConditionContentNode) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetHasPart

`func (o *ConditionContentNode) GetHasPart() []ConditionContentNode`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *ConditionContentNode) GetHasPartOk() (*[]ConditionContentNode, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *ConditionContentNode) SetHasPart(v []ConditionContentNode)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *ConditionContentNode) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### GetEmbedUrl

`func (o *ConditionContentNode) GetEmbedUrl() string`

GetEmbedUrl returns the EmbedUrl field if non-nil, zero value otherwise.

### GetEmbedUrlOk

`func (o *ConditionContentNode) GetEmbedUrlOk() (*string, bool)`

GetEmbedUrlOk returns a tuple with the EmbedUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedUrl

`func (o *ConditionContentNode) SetEmbedUrl(v string)`

SetEmbedUrl sets EmbedUrl field to given value.

### HasEmbedUrl

`func (o *ConditionContentNode) HasEmbedUrl() bool`

HasEmbedUrl returns a boolean if a field has been set.

### SetEmbedUrlNil

`func (o *ConditionContentNode) SetEmbedUrlNil(b bool)`

 SetEmbedUrlNil sets the value for EmbedUrl to be an explicit nil

### UnsetEmbedUrl
`func (o *ConditionContentNode) UnsetEmbedUrl()`

UnsetEmbedUrl ensures that no value is present for EmbedUrl, not even an explicit nil
### GetContentUrl

`func (o *ConditionContentNode) GetContentUrl() string`

GetContentUrl returns the ContentUrl field if non-nil, zero value otherwise.

### GetContentUrlOk

`func (o *ConditionContentNode) GetContentUrlOk() (*string, bool)`

GetContentUrlOk returns a tuple with the ContentUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentUrl

`func (o *ConditionContentNode) SetContentUrl(v string)`

SetContentUrl sets ContentUrl field to given value.

### HasContentUrl

`func (o *ConditionContentNode) HasContentUrl() bool`

HasContentUrl returns a boolean if a field has been set.

### SetContentUrlNil

`func (o *ConditionContentNode) SetContentUrlNil(b bool)`

 SetContentUrlNil sets the value for ContentUrl to be an explicit nil

### UnsetContentUrl
`func (o *ConditionContentNode) UnsetContentUrl()`

UnsetContentUrl ensures that no value is present for ContentUrl, not even an explicit nil
### GetDuration

`func (o *ConditionContentNode) GetDuration() string`

GetDuration returns the Duration field if non-nil, zero value otherwise.

### GetDurationOk

`func (o *ConditionContentNode) GetDurationOk() (*string, bool)`

GetDurationOk returns a tuple with the Duration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuration

`func (o *ConditionContentNode) SetDuration(v string)`

SetDuration sets Duration field to given value.

### HasDuration

`func (o *ConditionContentNode) HasDuration() bool`

HasDuration returns a boolean if a field has been set.

### SetDurationNil

`func (o *ConditionContentNode) SetDurationNil(b bool)`

 SetDurationNil sets the value for Duration to be an explicit nil

### UnsetDuration
`func (o *ConditionContentNode) UnsetDuration()`

UnsetDuration ensures that no value is present for Duration, not even an explicit nil
### GetAlternateName

`func (o *ConditionContentNode) GetAlternateName() string`

GetAlternateName returns the AlternateName field if non-nil, zero value otherwise.

### GetAlternateNameOk

`func (o *ConditionContentNode) GetAlternateNameOk() (*string, bool)`

GetAlternateNameOk returns a tuple with the AlternateName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlternateName

`func (o *ConditionContentNode) SetAlternateName(v string)`

SetAlternateName sets AlternateName field to given value.

### HasAlternateName

`func (o *ConditionContentNode) HasAlternateName() bool`

HasAlternateName returns a boolean if a field has been set.

### SetAlternateNameNil

`func (o *ConditionContentNode) SetAlternateNameNil(b bool)`

 SetAlternateNameNil sets the value for AlternateName to be an explicit nil

### UnsetAlternateName
`func (o *ConditionContentNode) UnsetAlternateName()`

UnsetAlternateName ensures that no value is present for AlternateName, not even an explicit nil
### GetUploadDate

`func (o *ConditionContentNode) GetUploadDate() time.Time`

GetUploadDate returns the UploadDate field if non-nil, zero value otherwise.

### GetUploadDateOk

`func (o *ConditionContentNode) GetUploadDateOk() (*time.Time, bool)`

GetUploadDateOk returns a tuple with the UploadDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadDate

`func (o *ConditionContentNode) SetUploadDate(v time.Time)`

SetUploadDate sets UploadDate field to given value.

### HasUploadDate

`func (o *ConditionContentNode) HasUploadDate() bool`

HasUploadDate returns a boolean if a field has been set.

### SetUploadDateNil

`func (o *ConditionContentNode) SetUploadDateNil(b bool)`

 SetUploadDateNil sets the value for UploadDate to be an explicit nil

### UnsetUploadDate
`func (o *ConditionContentNode) UnsetUploadDate()`

UnsetUploadDate ensures that no value is present for UploadDate, not even an explicit nil
### GetLastReviewed

`func (o *ConditionContentNode) GetLastReviewed() []string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *ConditionContentNode) GetLastReviewedOk() (*[]string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *ConditionContentNode) SetLastReviewed(v []string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *ConditionContentNode) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### GetThumbnailUrl

`func (o *ConditionContentNode) GetThumbnailUrl() string`

GetThumbnailUrl returns the ThumbnailUrl field if non-nil, zero value otherwise.

### GetThumbnailUrlOk

`func (o *ConditionContentNode) GetThumbnailUrlOk() (*string, bool)`

GetThumbnailUrlOk returns a tuple with the ThumbnailUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailUrl

`func (o *ConditionContentNode) SetThumbnailUrl(v string)`

SetThumbnailUrl sets ThumbnailUrl field to given value.

### HasThumbnailUrl

`func (o *ConditionContentNode) HasThumbnailUrl() bool`

HasThumbnailUrl returns a boolean if a field has been set.

### SetThumbnailUrlNil

`func (o *ConditionContentNode) SetThumbnailUrlNil(b bool)`

 SetThumbnailUrlNil sets the value for ThumbnailUrl to be an explicit nil

### UnsetThumbnailUrl
`func (o *ConditionContentNode) UnsetThumbnailUrl()`

UnsetThumbnailUrl ensures that no value is present for ThumbnailUrl, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


