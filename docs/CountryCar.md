# CountryCar

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Signs** | **[]string** |  | 
**Side** | **NullableString** |  | 

## Methods

### NewCountryCar

`func NewCountryCar(signs []string, side NullableString, ) *CountryCar`

NewCountryCar instantiates a new CountryCar object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCountryCarWithDefaults

`func NewCountryCarWithDefaults() *CountryCar`

NewCountryCarWithDefaults instantiates a new CountryCar object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSigns

`func (o *CountryCar) GetSigns() []string`

GetSigns returns the Signs field if non-nil, zero value otherwise.

### GetSignsOk

`func (o *CountryCar) GetSignsOk() (*[]string, bool)`

GetSignsOk returns a tuple with the Signs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSigns

`func (o *CountryCar) SetSigns(v []string)`

SetSigns sets Signs field to given value.


### GetSide

`func (o *CountryCar) GetSide() string`

GetSide returns the Side field if non-nil, zero value otherwise.

### GetSideOk

`func (o *CountryCar) GetSideOk() (*string, bool)`

GetSideOk returns a tuple with the Side field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSide

`func (o *CountryCar) SetSide(v string)`

SetSide sets Side field to given value.


### SetSideNil

`func (o *CountryCar) SetSideNil(b bool)`

 SetSideNil sets the value for Side to be an explicit nil

### UnsetSide
`func (o *CountryCar) UnsetSide()`

UnsetSide ensures that no value is present for Side, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


