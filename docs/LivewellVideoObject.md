# LivewellVideoObject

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
**Text** | Pointer to **NullableString** | Rendered video HTML or processed plain text. | [optional] 

## Methods

### NewLivewellVideoObject

`func NewLivewellVideoObject() *LivewellVideoObject`

NewLivewellVideoObject instantiates a new LivewellVideoObject object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLivewellVideoObjectWithDefaults

`func NewLivewellVideoObjectWithDefaults() *LivewellVideoObject`

NewLivewellVideoObjectWithDefaults instantiates a new LivewellVideoObject object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *LivewellVideoObject) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *LivewellVideoObject) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *LivewellVideoObject) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *LivewellVideoObject) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *LivewellVideoObject) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *LivewellVideoObject) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *LivewellVideoObject) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *LivewellVideoObject) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *LivewellVideoObject) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *LivewellVideoObject) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetEmbedUrl

`func (o *LivewellVideoObject) GetEmbedUrl() string`

GetEmbedUrl returns the EmbedUrl field if non-nil, zero value otherwise.

### GetEmbedUrlOk

`func (o *LivewellVideoObject) GetEmbedUrlOk() (*string, bool)`

GetEmbedUrlOk returns a tuple with the EmbedUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmbedUrl

`func (o *LivewellVideoObject) SetEmbedUrl(v string)`

SetEmbedUrl sets EmbedUrl field to given value.

### HasEmbedUrl

`func (o *LivewellVideoObject) HasEmbedUrl() bool`

HasEmbedUrl returns a boolean if a field has been set.

### SetEmbedUrlNil

`func (o *LivewellVideoObject) SetEmbedUrlNil(b bool)`

 SetEmbedUrlNil sets the value for EmbedUrl to be an explicit nil

### UnsetEmbedUrl
`func (o *LivewellVideoObject) UnsetEmbedUrl()`

UnsetEmbedUrl ensures that no value is present for EmbedUrl, not even an explicit nil
### GetContentUrl

`func (o *LivewellVideoObject) GetContentUrl() string`

GetContentUrl returns the ContentUrl field if non-nil, zero value otherwise.

### GetContentUrlOk

`func (o *LivewellVideoObject) GetContentUrlOk() (*string, bool)`

GetContentUrlOk returns a tuple with the ContentUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentUrl

`func (o *LivewellVideoObject) SetContentUrl(v string)`

SetContentUrl sets ContentUrl field to given value.

### HasContentUrl

`func (o *LivewellVideoObject) HasContentUrl() bool`

HasContentUrl returns a boolean if a field has been set.

### SetContentUrlNil

`func (o *LivewellVideoObject) SetContentUrlNil(b bool)`

 SetContentUrlNil sets the value for ContentUrl to be an explicit nil

### UnsetContentUrl
`func (o *LivewellVideoObject) UnsetContentUrl()`

UnsetContentUrl ensures that no value is present for ContentUrl, not even an explicit nil
### GetDuration

`func (o *LivewellVideoObject) GetDuration() string`

GetDuration returns the Duration field if non-nil, zero value otherwise.

### GetDurationOk

`func (o *LivewellVideoObject) GetDurationOk() (*string, bool)`

GetDurationOk returns a tuple with the Duration field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDuration

`func (o *LivewellVideoObject) SetDuration(v string)`

SetDuration sets Duration field to given value.

### HasDuration

`func (o *LivewellVideoObject) HasDuration() bool`

HasDuration returns a boolean if a field has been set.

### SetDurationNil

`func (o *LivewellVideoObject) SetDurationNil(b bool)`

 SetDurationNil sets the value for Duration to be an explicit nil

### UnsetDuration
`func (o *LivewellVideoObject) UnsetDuration()`

UnsetDuration ensures that no value is present for Duration, not even an explicit nil
### GetPosition

`func (o *LivewellVideoObject) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *LivewellVideoObject) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *LivewellVideoObject) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *LivewellVideoObject) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *LivewellVideoObject) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *LivewellVideoObject) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetIdentifier

`func (o *LivewellVideoObject) GetIdentifier() ConditionVideoObjectIdentifier`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *LivewellVideoObject) GetIdentifierOk() (*ConditionVideoObjectIdentifier, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *LivewellVideoObject) SetIdentifier(v ConditionVideoObjectIdentifier)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *LivewellVideoObject) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *LivewellVideoObject) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *LivewellVideoObject) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetAlternateName

`func (o *LivewellVideoObject) GetAlternateName() string`

GetAlternateName returns the AlternateName field if non-nil, zero value otherwise.

### GetAlternateNameOk

`func (o *LivewellVideoObject) GetAlternateNameOk() (*string, bool)`

GetAlternateNameOk returns a tuple with the AlternateName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAlternateName

`func (o *LivewellVideoObject) SetAlternateName(v string)`

SetAlternateName sets AlternateName field to given value.

### HasAlternateName

`func (o *LivewellVideoObject) HasAlternateName() bool`

HasAlternateName returns a boolean if a field has been set.

### SetAlternateNameNil

`func (o *LivewellVideoObject) SetAlternateNameNil(b bool)`

 SetAlternateNameNil sets the value for AlternateName to be an explicit nil

### UnsetAlternateName
`func (o *LivewellVideoObject) UnsetAlternateName()`

UnsetAlternateName ensures that no value is present for AlternateName, not even an explicit nil
### GetDescription

`func (o *LivewellVideoObject) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *LivewellVideoObject) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *LivewellVideoObject) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *LivewellVideoObject) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *LivewellVideoObject) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *LivewellVideoObject) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUploadDate

`func (o *LivewellVideoObject) GetUploadDate() time.Time`

GetUploadDate returns the UploadDate field if non-nil, zero value otherwise.

### GetUploadDateOk

`func (o *LivewellVideoObject) GetUploadDateOk() (*time.Time, bool)`

GetUploadDateOk returns a tuple with the UploadDate field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUploadDate

`func (o *LivewellVideoObject) SetUploadDate(v time.Time)`

SetUploadDate sets UploadDate field to given value.

### HasUploadDate

`func (o *LivewellVideoObject) HasUploadDate() bool`

HasUploadDate returns a boolean if a field has been set.

### SetUploadDateNil

`func (o *LivewellVideoObject) SetUploadDateNil(b bool)`

 SetUploadDateNil sets the value for UploadDate to be an explicit nil

### UnsetUploadDate
`func (o *LivewellVideoObject) UnsetUploadDate()`

UnsetUploadDate ensures that no value is present for UploadDate, not even an explicit nil
### GetLastReviewed

`func (o *LivewellVideoObject) GetLastReviewed() []string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *LivewellVideoObject) GetLastReviewedOk() (*[]string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *LivewellVideoObject) SetLastReviewed(v []string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *LivewellVideoObject) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### SetLastReviewedNil

`func (o *LivewellVideoObject) SetLastReviewedNil(b bool)`

 SetLastReviewedNil sets the value for LastReviewed to be an explicit nil

### UnsetLastReviewed
`func (o *LivewellVideoObject) UnsetLastReviewed()`

UnsetLastReviewed ensures that no value is present for LastReviewed, not even an explicit nil
### GetThumbnailUrl

`func (o *LivewellVideoObject) GetThumbnailUrl() string`

GetThumbnailUrl returns the ThumbnailUrl field if non-nil, zero value otherwise.

### GetThumbnailUrlOk

`func (o *LivewellVideoObject) GetThumbnailUrlOk() (*string, bool)`

GetThumbnailUrlOk returns a tuple with the ThumbnailUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetThumbnailUrl

`func (o *LivewellVideoObject) SetThumbnailUrl(v string)`

SetThumbnailUrl sets ThumbnailUrl field to given value.

### HasThumbnailUrl

`func (o *LivewellVideoObject) HasThumbnailUrl() bool`

HasThumbnailUrl returns a boolean if a field has been set.

### SetThumbnailUrlNil

`func (o *LivewellVideoObject) SetThumbnailUrlNil(b bool)`

 SetThumbnailUrlNil sets the value for ThumbnailUrl to be an explicit nil

### UnsetThumbnailUrl
`func (o *LivewellVideoObject) UnsetThumbnailUrl()`

UnsetThumbnailUrl ensures that no value is present for ThumbnailUrl, not even an explicit nil
### GetText

`func (o *LivewellVideoObject) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *LivewellVideoObject) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *LivewellVideoObject) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *LivewellVideoObject) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *LivewellVideoObject) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *LivewellVideoObject) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


