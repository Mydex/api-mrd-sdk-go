# CountriesErrorDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | **string** |  | 
**Hint** | Pointer to **NullableString** | Hint supplied when an unsupported filter name is requested. | [optional] 

## Methods

### NewCountriesErrorDetails

`func NewCountriesErrorDetails(message string, ) *CountriesErrorDetails`

NewCountriesErrorDetails instantiates a new CountriesErrorDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCountriesErrorDetailsWithDefaults

`func NewCountriesErrorDetailsWithDefaults() *CountriesErrorDetails`

NewCountriesErrorDetailsWithDefaults instantiates a new CountriesErrorDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *CountriesErrorDetails) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *CountriesErrorDetails) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *CountriesErrorDetails) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetHint

`func (o *CountriesErrorDetails) GetHint() string`

GetHint returns the Hint field if non-nil, zero value otherwise.

### GetHintOk

`func (o *CountriesErrorDetails) GetHintOk() (*string, bool)`

GetHintOk returns a tuple with the Hint field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHint

`func (o *CountriesErrorDetails) SetHint(v string)`

SetHint sets Hint field to given value.

### HasHint

`func (o *CountriesErrorDetails) HasHint() bool`

HasHint returns a boolean if a field has been set.

### SetHintNil

`func (o *CountriesErrorDetails) SetHintNil(b bool)`

 SetHintNil sets the value for Hint to be an explicit nil

### UnsetHint
`func (o *CountriesErrorDetails) UnsetHint()`

UnsetHint ensures that no value is present for Hint, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


