# ConditionSearchFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Value** | **string** | Text to search for. The value must not be empty and may contain only letters, numbers and whitespace. | 
**Operator** | **string** | Comparison operator accepted by the Conditions search validator. | 
**Condition** | **string** | Logical condition supplied with the filter. The property is required but may be an empty string. The current validator accepts an empty string, AND or OR. | 

## Methods

### NewConditionSearchFilter

`func NewConditionSearchFilter(value string, operator string, condition string, ) *ConditionSearchFilter`

NewConditionSearchFilter instantiates a new ConditionSearchFilter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConditionSearchFilterWithDefaults

`func NewConditionSearchFilterWithDefaults() *ConditionSearchFilter`

NewConditionSearchFilterWithDefaults instantiates a new ConditionSearchFilter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetValue

`func (o *ConditionSearchFilter) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *ConditionSearchFilter) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *ConditionSearchFilter) SetValue(v string)`

SetValue sets Value field to given value.


### GetOperator

`func (o *ConditionSearchFilter) GetOperator() string`

GetOperator returns the Operator field if non-nil, zero value otherwise.

### GetOperatorOk

`func (o *ConditionSearchFilter) GetOperatorOk() (*string, bool)`

GetOperatorOk returns a tuple with the Operator field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOperator

`func (o *ConditionSearchFilter) SetOperator(v string)`

SetOperator sets Operator field to given value.


### GetCondition

`func (o *ConditionSearchFilter) GetCondition() string`

GetCondition returns the Condition field if non-nil, zero value otherwise.

### GetConditionOk

`func (o *ConditionSearchFilter) GetConditionOk() (*string, bool)`

GetConditionOk returns a tuple with the Condition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCondition

`func (o *ConditionSearchFilter) SetCondition(v string)`

SetCondition sets Condition field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


