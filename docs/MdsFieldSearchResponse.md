# MdsFieldSearchResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**SearchTerm** | **string** |  | 
**MatchingFields** | [**MdsFieldSearchResponseMatchingFields**](MdsFieldSearchResponseMatchingFields.md) |  | 

## Methods

### NewMdsFieldSearchResponse

`func NewMdsFieldSearchResponse(searchTerm string, matchingFields MdsFieldSearchResponseMatchingFields, ) *MdsFieldSearchResponse`

NewMdsFieldSearchResponse instantiates a new MdsFieldSearchResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMdsFieldSearchResponseWithDefaults

`func NewMdsFieldSearchResponseWithDefaults() *MdsFieldSearchResponse`

NewMdsFieldSearchResponseWithDefaults instantiates a new MdsFieldSearchResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSearchTerm

`func (o *MdsFieldSearchResponse) GetSearchTerm() string`

GetSearchTerm returns the SearchTerm field if non-nil, zero value otherwise.

### GetSearchTermOk

`func (o *MdsFieldSearchResponse) GetSearchTermOk() (*string, bool)`

GetSearchTermOk returns a tuple with the SearchTerm field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearchTerm

`func (o *MdsFieldSearchResponse) SetSearchTerm(v string)`

SetSearchTerm sets SearchTerm field to given value.


### GetMatchingFields

`func (o *MdsFieldSearchResponse) GetMatchingFields() MdsFieldSearchResponseMatchingFields`

GetMatchingFields returns the MatchingFields field if non-nil, zero value otherwise.

### GetMatchingFieldsOk

`func (o *MdsFieldSearchResponse) GetMatchingFieldsOk() (*MdsFieldSearchResponseMatchingFields, bool)`

GetMatchingFieldsOk returns a tuple with the MatchingFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchingFields

`func (o *MdsFieldSearchResponse) SetMatchingFields(v MdsFieldSearchResponseMatchingFields)`

SetMatchingFields sets MatchingFields field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


