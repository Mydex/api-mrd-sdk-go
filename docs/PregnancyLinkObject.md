# PregnancyLinkObject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **NullableString** | Placeholder key used within the original HTML. This may be omitted when no_html is enabled. | [optional] 
**MrdApiLink** | Pointer to **NullableString** | Equivalent route in the MRD API. | [optional] 
**Link** | Pointer to **NullableString** | External web, NHS website or telephone link extracted from content. | [optional] 

## Methods

### NewPregnancyLinkObject

`func NewPregnancyLinkObject() *PregnancyLinkObject`

NewPregnancyLinkObject instantiates a new PregnancyLinkObject object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPregnancyLinkObjectWithDefaults

`func NewPregnancyLinkObjectWithDefaults() *PregnancyLinkObject`

NewPregnancyLinkObjectWithDefaults instantiates a new PregnancyLinkObject object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *PregnancyLinkObject) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *PregnancyLinkObject) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *PregnancyLinkObject) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *PregnancyLinkObject) HasKey() bool`

HasKey returns a boolean if a field has been set.

### SetKeyNil

`func (o *PregnancyLinkObject) SetKeyNil(b bool)`

 SetKeyNil sets the value for Key to be an explicit nil

### UnsetKey
`func (o *PregnancyLinkObject) UnsetKey()`

UnsetKey ensures that no value is present for Key, not even an explicit nil
### GetMrdApiLink

`func (o *PregnancyLinkObject) GetMrdApiLink() string`

GetMrdApiLink returns the MrdApiLink field if non-nil, zero value otherwise.

### GetMrdApiLinkOk

`func (o *PregnancyLinkObject) GetMrdApiLinkOk() (*string, bool)`

GetMrdApiLinkOk returns a tuple with the MrdApiLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMrdApiLink

`func (o *PregnancyLinkObject) SetMrdApiLink(v string)`

SetMrdApiLink sets MrdApiLink field to given value.

### HasMrdApiLink

`func (o *PregnancyLinkObject) HasMrdApiLink() bool`

HasMrdApiLink returns a boolean if a field has been set.

### SetMrdApiLinkNil

`func (o *PregnancyLinkObject) SetMrdApiLinkNil(b bool)`

 SetMrdApiLinkNil sets the value for MrdApiLink to be an explicit nil

### UnsetMrdApiLink
`func (o *PregnancyLinkObject) UnsetMrdApiLink()`

UnsetMrdApiLink ensures that no value is present for MrdApiLink, not even an explicit nil
### GetLink

`func (o *PregnancyLinkObject) GetLink() string`

GetLink returns the Link field if non-nil, zero value otherwise.

### GetLinkOk

`func (o *PregnancyLinkObject) GetLinkOk() (*string, bool)`

GetLinkOk returns a tuple with the Link field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLink

`func (o *PregnancyLinkObject) SetLink(v string)`

SetLink sets Link field to given value.

### HasLink

`func (o *PregnancyLinkObject) HasLink() bool`

HasLink returns a boolean if a field has been set.

### SetLinkNil

`func (o *PregnancyLinkObject) SetLinkNil(b bool)`

 SetLinkNil sets the value for Link to be an explicit nil

### UnsetLink
`func (o *PregnancyLinkObject) UnsetLink()`

UnsetLink ensures that no value is present for Link, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


