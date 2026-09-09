# UnpaginatedSearchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Count** | **string** | Total number of database rows matching the search. PDO currently returns this count as a string. | 
**Data** | [**[]SearchResultItem**](SearchResultItem.md) | All matching MRD search records. | 

## Methods

### NewUnpaginatedSearchResponse

`func NewUnpaginatedSearchResponse(count string, data []SearchResultItem, ) *UnpaginatedSearchResponse`

NewUnpaginatedSearchResponse instantiates a new UnpaginatedSearchResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUnpaginatedSearchResponseWithDefaults

`func NewUnpaginatedSearchResponseWithDefaults() *UnpaginatedSearchResponse`

NewUnpaginatedSearchResponseWithDefaults instantiates a new UnpaginatedSearchResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCount

`func (o *UnpaginatedSearchResponse) GetCount() string`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *UnpaginatedSearchResponse) GetCountOk() (*string, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *UnpaginatedSearchResponse) SetCount(v string)`

SetCount sets Count field to given value.


### GetData

`func (o *UnpaginatedSearchResponse) GetData() []SearchResultItem`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *UnpaginatedSearchResponse) GetDataOk() (*[]SearchResultItem, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *UnpaginatedSearchResponse) SetData(v []SearchResultItem)`

SetData sets Data field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


