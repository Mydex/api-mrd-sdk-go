# PregnancyHealthTopicContent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **string** |  | [optional] 
**HasHealthAspect** | Pointer to **NullableString** | Schema.org health aspect represented by the section. | [optional] 
**Url** | Pointer to **NullableString** | Section URL. By default this is normally an MRD API URL and is rewritten where eligible when nhs_links is enabled. | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Headline** | Pointer to **NullableString** | Section heading. Empty strings are valid. | [optional] 
**HasPart** | Pointer to [**[]PregnancyContentElement**](PregnancyContentElement.md) |  | [optional] 

## Methods

### NewPregnancyHealthTopicContent

`func NewPregnancyHealthTopicContent() *PregnancyHealthTopicContent`

NewPregnancyHealthTopicContent instantiates a new PregnancyHealthTopicContent object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPregnancyHealthTopicContentWithDefaults

`func NewPregnancyHealthTopicContentWithDefaults() *PregnancyHealthTopicContent`

NewPregnancyHealthTopicContentWithDefaults instantiates a new PregnancyHealthTopicContent object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *PregnancyHealthTopicContent) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *PregnancyHealthTopicContent) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *PregnancyHealthTopicContent) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *PregnancyHealthTopicContent) HasType() bool`

HasType returns a boolean if a field has been set.

### GetHasHealthAspect

`func (o *PregnancyHealthTopicContent) GetHasHealthAspect() string`

GetHasHealthAspect returns the HasHealthAspect field if non-nil, zero value otherwise.

### GetHasHealthAspectOk

`func (o *PregnancyHealthTopicContent) GetHasHealthAspectOk() (*string, bool)`

GetHasHealthAspectOk returns a tuple with the HasHealthAspect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasHealthAspect

`func (o *PregnancyHealthTopicContent) SetHasHealthAspect(v string)`

SetHasHealthAspect sets HasHealthAspect field to given value.

### HasHasHealthAspect

`func (o *PregnancyHealthTopicContent) HasHasHealthAspect() bool`

HasHasHealthAspect returns a boolean if a field has been set.

### SetHasHealthAspectNil

`func (o *PregnancyHealthTopicContent) SetHasHealthAspectNil(b bool)`

 SetHasHealthAspectNil sets the value for HasHealthAspect to be an explicit nil

### UnsetHasHealthAspect
`func (o *PregnancyHealthTopicContent) UnsetHasHealthAspect()`

UnsetHasHealthAspect ensures that no value is present for HasHealthAspect, not even an explicit nil
### GetUrl

`func (o *PregnancyHealthTopicContent) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *PregnancyHealthTopicContent) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *PregnancyHealthTopicContent) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *PregnancyHealthTopicContent) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *PregnancyHealthTopicContent) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *PregnancyHealthTopicContent) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetDescription

`func (o *PregnancyHealthTopicContent) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PregnancyHealthTopicContent) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PregnancyHealthTopicContent) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PregnancyHealthTopicContent) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *PregnancyHealthTopicContent) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *PregnancyHealthTopicContent) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetHeadline

`func (o *PregnancyHealthTopicContent) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *PregnancyHealthTopicContent) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *PregnancyHealthTopicContent) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *PregnancyHealthTopicContent) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *PregnancyHealthTopicContent) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *PregnancyHealthTopicContent) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetHasPart

`func (o *PregnancyHealthTopicContent) GetHasPart() []PregnancyContentElement`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *PregnancyHealthTopicContent) GetHasPartOk() (*[]PregnancyContentElement, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *PregnancyHealthTopicContent) SetHasPart(v []PregnancyContentElement)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *PregnancyHealthTopicContent) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


