# SearchFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Keyword** | Pointer to **string** | Optional keyword value to search. A non-empty value may contain letters, numbers, commas, spaces and hyphens and cannot consist only of whitespace. | [optional] 
**Description** | Pointer to **string** | Optional page-description value to search. A non-empty value may contain letters, numbers, commas, spaces and hyphens and cannot consist only of whitespace. | [optional] 
**Operator** | **string** | Comparison operator used for searchable fields in this filter. | 
**Condition** | **string** | Logical condition connecting this filter to another indexed filter. NOT is converted internally to AND NOT. The final filter should normally use an empty condition. | 

## Methods

### NewSearchFilter

`func NewSearchFilter(operator string, condition string, ) *SearchFilter`

NewSearchFilter instantiates a new SearchFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchFilterWithDefaults

`func NewSearchFilterWithDefaults() *SearchFilter`

NewSearchFilterWithDefaults instantiates a new SearchFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKeyword

`func (o *SearchFilter) GetKeyword() string`

GetKeyword returns the Keyword field if non-nil, zero value otherwise.

### GetKeywordOk

`func (o *SearchFilter) GetKeywordOk() (*string, bool)`

GetKeywordOk returns a tuple with the Keyword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeyword

`func (o *SearchFilter) SetKeyword(v string)`

SetKeyword sets Keyword field to given value.

### HasKeyword

`func (o *SearchFilter) HasKeyword() bool`

HasKeyword returns a boolean if a field has been set.

### GetDescription

`func (o *SearchFilter) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SearchFilter) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SearchFilter) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *SearchFilter) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetOperator

`func (o *SearchFilter) GetOperator() string`

GetOperator returns the Operator field if non-nil, zero value otherwise.

### GetOperatorOk

`func (o *SearchFilter) GetOperatorOk() (*string, bool)`

GetOperatorOk returns a tuple with the Operator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperator

`func (o *SearchFilter) SetOperator(v string)`

SetOperator sets Operator field to given value.


### GetCondition

`func (o *SearchFilter) GetCondition() string`

GetCondition returns the Condition field if non-nil, zero value otherwise.

### GetConditionOk

`func (o *SearchFilter) GetConditionOk() (*string, bool)`

GetConditionOk returns a tuple with the Condition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCondition

`func (o *SearchFilter) SetCondition(v string)`

SetCondition sets Condition field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


