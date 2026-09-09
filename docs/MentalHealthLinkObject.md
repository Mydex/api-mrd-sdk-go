# MentalHealthLinkObject

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | Pointer to **NullableString** | Placeholder key used within the original HTML. This may be omitted when no_html is enabled. | [optional] 
**MrdApiLink** | Pointer to **NullableString** | Equivalent route in the MRD API. | [optional] 
**Link** | Pointer to **NullableString** | External web, NHS website or telephone link extracted from content. | [optional] 

## Methods

### NewMentalHealthLinkObject

`func NewMentalHealthLinkObject() *MentalHealthLinkObject`

NewMentalHealthLinkObject instantiates a new MentalHealthLinkObject object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMentalHealthLinkObjectWithDefaults

`func NewMentalHealthLinkObjectWithDefaults() *MentalHealthLinkObject`

NewMentalHealthLinkObjectWithDefaults instantiates a new MentalHealthLinkObject object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *MentalHealthLinkObject) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *MentalHealthLinkObject) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *MentalHealthLinkObject) SetKey(v string)`

SetKey sets Key field to given value.

### HasKey

`func (o *MentalHealthLinkObject) HasKey() bool`

HasKey returns a boolean if a field has been set.

### SetKeyNil

`func (o *MentalHealthLinkObject) SetKeyNil(b bool)`

 SetKeyNil sets the value for Key to be an explicit nil

### UnsetKey
`func (o *MentalHealthLinkObject) UnsetKey()`

UnsetKey ensures that no value is present for Key, not even an explicit nil
### GetMrdApiLink

`func (o *MentalHealthLinkObject) GetMrdApiLink() string`

GetMrdApiLink returns the MrdApiLink field if non-nil, zero value otherwise.

### GetMrdApiLinkOk

`func (o *MentalHealthLinkObject) GetMrdApiLinkOk() (*string, bool)`

GetMrdApiLinkOk returns a tuple with the MrdApiLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMrdApiLink

`func (o *MentalHealthLinkObject) SetMrdApiLink(v string)`

SetMrdApiLink sets MrdApiLink field to given value.

### HasMrdApiLink

`func (o *MentalHealthLinkObject) HasMrdApiLink() bool`

HasMrdApiLink returns a boolean if a field has been set.

### SetMrdApiLinkNil

`func (o *MentalHealthLinkObject) SetMrdApiLinkNil(b bool)`

 SetMrdApiLinkNil sets the value for MrdApiLink to be an explicit nil

### UnsetMrdApiLink
`func (o *MentalHealthLinkObject) UnsetMrdApiLink()`

UnsetMrdApiLink ensures that no value is present for MrdApiLink, not even an explicit nil
### GetLink

`func (o *MentalHealthLinkObject) GetLink() string`

GetLink returns the Link field if non-nil, zero value otherwise.

### GetLinkOk

`func (o *MentalHealthLinkObject) GetLinkOk() (*string, bool)`

GetLinkOk returns a tuple with the Link field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLink

`func (o *MentalHealthLinkObject) SetLink(v string)`

SetLink sets Link field to given value.

### HasLink

`func (o *MentalHealthLinkObject) HasLink() bool`

HasLink returns a boolean if a field has been set.

### SetLinkNil

`func (o *MentalHealthLinkObject) SetLinkNil(b bool)`

 SetLinkNil sets the value for Link to be an explicit nil

### UnsetLink
`func (o *MentalHealthLinkObject) UnsetLink()`

UnsetLink ensures that no value is present for Link, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


