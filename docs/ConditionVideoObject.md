# ConditionVideoObject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **NullableString** |  | [optional] 
**EmbedUrl** | Pointer to **NullableString** |  | [optional] 
**ContentUrl** | Pointer to **NullableString** |  | [optional] 
**Duration** | Pointer to **NullableString** |  | [optional] 
**Position** | Pointer to **NullableInt32** |  | [optional] 
**Identifier** | Pointer to [**NullableConditionVideoObjectIdentifier**](ConditionVideoObjectIdentifier.md) |  | [optional] 
**AlternateName** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**UploadDate** | Pointer to **NullableTime** |  | [optional] 
**LastReviewed** | Pointer to **[]string** |  | [optional] 
**ThumbnailUrl** | Pointer to **NullableString** |  | [optional] 
**Text** | Pointer to **NullableString** | HTML video markup when no_html is false, or processed plain text when no_html is enabled. | [optional] 

## Methods

### NewConditionVideoObject

`func NewConditionVideoObject() *ConditionVideoObject`

NewConditionVideoObject instantiates a new ConditionVideoObject object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConditionVideoObjectWithDefaults

`func NewConditionVideoObjectWithDefaults() *ConditionVideoObject`

NewConditionVideoObjectWithDefaults instantiates a new ConditionVideoObject object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ConditionVideoObject) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ConditionVideoObject) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ConditionVideoObject) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *ConditionVideoObject) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *ConditionVideoObject) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ConditionVideoObject) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ConditionVideoObject) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ConditionVideoObject) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *ConditionVideoObject) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *ConditionVideoObject) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetEmbedUrl

`func (o *ConditionVideoObject) GetEmbedUrl() string`

GetEmbedUrl returns the EmbedUrl field if non-nil, zero value otherwise.

### GetEmbedUrlOk

`func (o *ConditionVideoObject) GetEmbedUrlOk() (*string, bool)`

GetEmbedUrlOk returns a tuple with the EmbedUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedUrl

`func (o *ConditionVideoObject) SetEmbedUrl(v string)`

SetEmbedUrl sets EmbedUrl field to given value.

### HasEmbedUrl

`func (o *ConditionVideoObject) HasEmbedUrl() bool`

HasEmbedUrl returns a boolean if a field has been set.

### SetEmbedUrlNil

`func (o *ConditionVideoObject) SetEmbedUrlNil(b bool)`

 SetEmbedUrlNil sets the value for EmbedUrl to be an explicit nil

### UnsetEmbedUrl
`func (o *ConditionVideoObject) UnsetEmbedUrl()`

UnsetEmbedUrl ensures that no value is present for EmbedUrl, not even an explicit nil
### GetContentUrl

`func (o *ConditionVideoObject) GetContentUrl() string`

GetContentUrl returns the ContentUrl field if non-nil, zero value otherwise.

### GetContentUrlOk

`func (o *ConditionVideoObject) GetContentUrlOk() (*string, bool)`

GetContentUrlOk returns a tuple with the ContentUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentUrl

`func (o *ConditionVideoObject) SetContentUrl(v string)`

SetContentUrl sets ContentUrl field to given value.

### HasContentUrl

`func (o *ConditionVideoObject) HasContentUrl() bool`

HasContentUrl returns a boolean if a field has been set.

### SetContentUrlNil

`func (o *ConditionVideoObject) SetContentUrlNil(b bool)`

 SetContentUrlNil sets the value for ContentUrl to be an explicit nil

### UnsetContentUrl
`func (o *ConditionVideoObject) UnsetContentUrl()`

UnsetContentUrl ensures that no value is present for ContentUrl, not even an explicit nil
### GetDuration

`func (o *ConditionVideoObject) GetDuration() string`

GetDuration returns the Duration field if non-nil, zero value otherwise.

### GetDurationOk

`func (o *ConditionVideoObject) GetDurationOk() (*string, bool)`

GetDurationOk returns a tuple with the Duration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuration

`func (o *ConditionVideoObject) SetDuration(v string)`

SetDuration sets Duration field to given value.

### HasDuration

`func (o *ConditionVideoObject) HasDuration() bool`

HasDuration returns a boolean if a field has been set.

### SetDurationNil

`func (o *ConditionVideoObject) SetDurationNil(b bool)`

 SetDurationNil sets the value for Duration to be an explicit nil

### UnsetDuration
`func (o *ConditionVideoObject) UnsetDuration()`

UnsetDuration ensures that no value is present for Duration, not even an explicit nil
### GetPosition

`func (o *ConditionVideoObject) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *ConditionVideoObject) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *ConditionVideoObject) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *ConditionVideoObject) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *ConditionVideoObject) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *ConditionVideoObject) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetIdentifier

`func (o *ConditionVideoObject) GetIdentifier() ConditionVideoObjectIdentifier`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *ConditionVideoObject) GetIdentifierOk() (*ConditionVideoObjectIdentifier, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *ConditionVideoObject) SetIdentifier(v ConditionVideoObjectIdentifier)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *ConditionVideoObject) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *ConditionVideoObject) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *ConditionVideoObject) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetAlternateName

`func (o *ConditionVideoObject) GetAlternateName() string`

GetAlternateName returns the AlternateName field if non-nil, zero value otherwise.

### GetAlternateNameOk

`func (o *ConditionVideoObject) GetAlternateNameOk() (*string, bool)`

GetAlternateNameOk returns a tuple with the AlternateName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlternateName

`func (o *ConditionVideoObject) SetAlternateName(v string)`

SetAlternateName sets AlternateName field to given value.

### HasAlternateName

`func (o *ConditionVideoObject) HasAlternateName() bool`

HasAlternateName returns a boolean if a field has been set.

### SetAlternateNameNil

`func (o *ConditionVideoObject) SetAlternateNameNil(b bool)`

 SetAlternateNameNil sets the value for AlternateName to be an explicit nil

### UnsetAlternateName
`func (o *ConditionVideoObject) UnsetAlternateName()`

UnsetAlternateName ensures that no value is present for AlternateName, not even an explicit nil
### GetDescription

`func (o *ConditionVideoObject) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ConditionVideoObject) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ConditionVideoObject) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ConditionVideoObject) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *ConditionVideoObject) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *ConditionVideoObject) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUploadDate

`func (o *ConditionVideoObject) GetUploadDate() time.Time`

GetUploadDate returns the UploadDate field if non-nil, zero value otherwise.

### GetUploadDateOk

`func (o *ConditionVideoObject) GetUploadDateOk() (*time.Time, bool)`

GetUploadDateOk returns a tuple with the UploadDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadDate

`func (o *ConditionVideoObject) SetUploadDate(v time.Time)`

SetUploadDate sets UploadDate field to given value.

### HasUploadDate

`func (o *ConditionVideoObject) HasUploadDate() bool`

HasUploadDate returns a boolean if a field has been set.

### SetUploadDateNil

`func (o *ConditionVideoObject) SetUploadDateNil(b bool)`

 SetUploadDateNil sets the value for UploadDate to be an explicit nil

### UnsetUploadDate
`func (o *ConditionVideoObject) UnsetUploadDate()`

UnsetUploadDate ensures that no value is present for UploadDate, not even an explicit nil
### GetLastReviewed

`func (o *ConditionVideoObject) GetLastReviewed() []string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *ConditionVideoObject) GetLastReviewedOk() (*[]string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *ConditionVideoObject) SetLastReviewed(v []string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *ConditionVideoObject) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### GetThumbnailUrl

`func (o *ConditionVideoObject) GetThumbnailUrl() string`

GetThumbnailUrl returns the ThumbnailUrl field if non-nil, zero value otherwise.

### GetThumbnailUrlOk

`func (o *ConditionVideoObject) GetThumbnailUrlOk() (*string, bool)`

GetThumbnailUrlOk returns a tuple with the ThumbnailUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailUrl

`func (o *ConditionVideoObject) SetThumbnailUrl(v string)`

SetThumbnailUrl sets ThumbnailUrl field to given value.

### HasThumbnailUrl

`func (o *ConditionVideoObject) HasThumbnailUrl() bool`

HasThumbnailUrl returns a boolean if a field has been set.

### SetThumbnailUrlNil

`func (o *ConditionVideoObject) SetThumbnailUrlNil(b bool)`

 SetThumbnailUrlNil sets the value for ThumbnailUrl to be an explicit nil

### UnsetThumbnailUrl
`func (o *ConditionVideoObject) UnsetThumbnailUrl()`

UnsetThumbnailUrl ensures that no value is present for ThumbnailUrl, not even an explicit nil
### GetText

`func (o *ConditionVideoObject) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *ConditionVideoObject) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *ConditionVideoObject) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *ConditionVideoObject) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *ConditionVideoObject) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *ConditionVideoObject) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


