# SearchMrd200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Count** | **string** | Total number of database rows matching the search. PDO currently returns this count as a string. | 
**Data** | [**[]SearchResultItem**](SearchResultItem.md) | All matching MRD search records. | 
**Pagination** | [**SearchPagination**](SearchPagination.md) |  | 
**Error** | [**SearchErrorDetails**](SearchErrorDetails.md) |  | 

## Methods

### NewSearchMrd200Response

`func NewSearchMrd200Response(count string, data []SearchResultItem, pagination SearchPagination, error_ SearchErrorDetails, ) *SearchMrd200Response`

NewSearchMrd200Response instantiates a new SearchMrd200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchMrd200ResponseWithDefaults

`func NewSearchMrd200ResponseWithDefaults() *SearchMrd200Response`

NewSearchMrd200ResponseWithDefaults instantiates a new SearchMrd200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCount

`func (o *SearchMrd200Response) GetCount() string`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *SearchMrd200Response) GetCountOk() (*string, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *SearchMrd200Response) SetCount(v string)`

SetCount sets Count field to given value.


### GetData

`func (o *SearchMrd200Response) GetData() []SearchResultItem`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *SearchMrd200Response) GetDataOk() (*[]SearchResultItem, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *SearchMrd200Response) SetData(v []SearchResultItem)`

SetData sets Data field to given value.


### GetPagination

`func (o *SearchMrd200Response) GetPagination() SearchPagination`

GetPagination returns the Pagination field if non-nil, zero value otherwise.

### GetPaginationOk

`func (o *SearchMrd200Response) GetPaginationOk() (*SearchPagination, bool)`

GetPaginationOk returns a tuple with the Pagination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPagination

`func (o *SearchMrd200Response) SetPagination(v SearchPagination)`

SetPagination sets Pagination field to given value.


### GetError

`func (o *SearchMrd200Response) GetError() SearchErrorDetails`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *SearchMrd200Response) GetErrorOk() (*SearchErrorDetails, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *SearchMrd200Response) SetError(v SearchErrorDetails)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


