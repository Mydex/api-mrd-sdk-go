# SearchErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Error** | [**SearchErrorDetails**](SearchErrorDetails.md) |  | 

## Methods

### NewSearchErrorResponse

`func NewSearchErrorResponse(error_ SearchErrorDetails, ) *SearchErrorResponse`

NewSearchErrorResponse instantiates a new SearchErrorResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchErrorResponseWithDefaults

`func NewSearchErrorResponseWithDefaults() *SearchErrorResponse`

NewSearchErrorResponseWithDefaults instantiates a new SearchErrorResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetError

`func (o *SearchErrorResponse) GetError() SearchErrorDetails`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *SearchErrorResponse) GetErrorOk() (*SearchErrorDetails, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *SearchErrorResponse) SetError(v SearchErrorDetails)`

SetError sets Error field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


