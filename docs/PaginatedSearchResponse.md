# PaginatedSearchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Count** | **string** | Total number of database rows matching the search. PDO currently returns this count as a string. | 
**Data** | [**[]SearchResultItem**](SearchResultItem.md) | Matching MRD search records. | 
**Pagination** | [**SearchPagination**](SearchPagination.md) |  | 

## Methods

### NewPaginatedSearchResponse

`func NewPaginatedSearchResponse(count string, data []SearchResultItem, pagination SearchPagination, ) *PaginatedSearchResponse`

NewPaginatedSearchResponse instantiates a new PaginatedSearchResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPaginatedSearchResponseWithDefaults

`func NewPaginatedSearchResponseWithDefaults() *PaginatedSearchResponse`

NewPaginatedSearchResponseWithDefaults instantiates a new PaginatedSearchResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCount

`func (o *PaginatedSearchResponse) GetCount() string`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *PaginatedSearchResponse) GetCountOk() (*string, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *PaginatedSearchResponse) SetCount(v string)`

SetCount sets Count field to given value.


### GetData

`func (o *PaginatedSearchResponse) GetData() []SearchResultItem`

GetData returns the Data field if non-nil, zero value otherwise.

### GetDataOk

`func (o *PaginatedSearchResponse) GetDataOk() (*[]SearchResultItem, bool)`

GetDataOk returns a tuple with the Data field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetData

`func (o *PaginatedSearchResponse) SetData(v []SearchResultItem)`

SetData sets Data field to given value.


### GetPagination

`func (o *PaginatedSearchResponse) GetPagination() SearchPagination`

GetPagination returns the Pagination field if non-nil, zero value otherwise.

### GetPaginationOk

`func (o *PaginatedSearchResponse) GetPaginationOk() (*SearchPagination, bool)`

GetPaginationOk returns a tuple with the Pagination field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPagination

`func (o *PaginatedSearchResponse) SetPagination(v SearchPagination)`

SetPagination sets Pagination field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


