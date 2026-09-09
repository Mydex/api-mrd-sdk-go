# AlissServiceArea

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** |  | [optional] 
**Code** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Type** | Pointer to **string** |  | [optional] 
**Geojson** | Pointer to **map[string]interface{}** | GeoJSON object included when requested. | [optional] 

## Methods

### NewAlissServiceArea

`func NewAlissServiceArea() *AlissServiceArea`

NewAlissServiceArea instantiates a new AlissServiceArea object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAlissServiceAreaWithDefaults

`func NewAlissServiceAreaWithDefaults() *AlissServiceArea`

NewAlissServiceAreaWithDefaults instantiates a new AlissServiceArea object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AlissServiceArea) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AlissServiceArea) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AlissServiceArea) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *AlissServiceArea) HasId() bool`

HasId returns a boolean if a field has been set.

### GetCode

`func (o *AlissServiceArea) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *AlissServiceArea) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *AlissServiceArea) SetCode(v string)`

SetCode sets Code field to given value.

### HasCode

`func (o *AlissServiceArea) HasCode() bool`

HasCode returns a boolean if a field has been set.

### GetName

`func (o *AlissServiceArea) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AlissServiceArea) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AlissServiceArea) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AlissServiceArea) HasName() bool`

HasName returns a boolean if a field has been set.

### GetType

`func (o *AlissServiceArea) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AlissServiceArea) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AlissServiceArea) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *AlissServiceArea) HasType() bool`

HasType returns a boolean if a field has been set.

### GetGeojson

`func (o *AlissServiceArea) GetGeojson() map[string]interface{}`

GetGeojson returns the Geojson field if non-nil, zero value otherwise.

### GetGeojsonOk

`func (o *AlissServiceArea) GetGeojsonOk() (*map[string]interface{}, bool)`

GetGeojsonOk returns a tuple with the Geojson field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGeojson

`func (o *AlissServiceArea) SetGeojson(v map[string]interface{})`

SetGeojson sets Geojson field to given value.

### HasGeojson

`func (o *AlissServiceArea) HasGeojson() bool`

HasGeojson returns a boolean if a field has been set.

### SetGeojsonNil

`func (o *AlissServiceArea) SetGeojsonNil(b bool)`

 SetGeojsonNil sets the value for Geojson to be an explicit nil

### UnsetGeojson
`func (o *AlissServiceArea) UnsetGeojson()`

UnsetGeojson ensures that no value is present for Geojson, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


