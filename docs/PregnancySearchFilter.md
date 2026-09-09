# PregnancySearchFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | **string** | Text to search for. The value must not be empty and may contain only letters, numbers and whitespace. | 
**Operator** | **string** | Comparison operator supported by the Pregnancy search. | 
**Condition** | **string** | Logical condition accepted by the shared search validator. The property is required but may be empty. The Pregnancy search implementation currently combines generated search clauses using AND. | 

## Methods

### NewPregnancySearchFilter

`func NewPregnancySearchFilter(value string, operator string, condition string, ) *PregnancySearchFilter`

NewPregnancySearchFilter instantiates a new PregnancySearchFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPregnancySearchFilterWithDefaults

`func NewPregnancySearchFilterWithDefaults() *PregnancySearchFilter`

NewPregnancySearchFilterWithDefaults instantiates a new PregnancySearchFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *PregnancySearchFilter) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *PregnancySearchFilter) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *PregnancySearchFilter) SetValue(v string)`

SetValue sets Value field to given value.


### GetOperator

`func (o *PregnancySearchFilter) GetOperator() string`

GetOperator returns the Operator field if non-nil, zero value otherwise.

### GetOperatorOk

`func (o *PregnancySearchFilter) GetOperatorOk() (*string, bool)`

GetOperatorOk returns a tuple with the Operator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperator

`func (o *PregnancySearchFilter) SetOperator(v string)`

SetOperator sets Operator field to given value.


### GetCondition

`func (o *PregnancySearchFilter) GetCondition() string`

GetCondition returns the Condition field if non-nil, zero value otherwise.

### GetConditionOk

`func (o *PregnancySearchFilter) GetConditionOk() (*string, bool)`

GetConditionOk returns a tuple with the Condition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCondition

`func (o *PregnancySearchFilter) SetCondition(v string)`

SetCondition sets Condition field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


