# ConditionBreadcrumb

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to **NullableString** |  | [optional] 
**Type** | **string** |  | 
**ItemListElement** | [**[]ConditionBreadcrumbListItem**](ConditionBreadcrumbListItem.md) |  | 

## Methods

### NewConditionBreadcrumb

`func NewConditionBreadcrumb(type_ string, itemListElement []ConditionBreadcrumbListItem, ) *ConditionBreadcrumb`

NewConditionBreadcrumb instantiates a new ConditionBreadcrumb object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConditionBreadcrumbWithDefaults

`func NewConditionBreadcrumbWithDefaults() *ConditionBreadcrumb`

NewConditionBreadcrumbWithDefaults instantiates a new ConditionBreadcrumb object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *ConditionBreadcrumb) GetContext() string`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *ConditionBreadcrumb) GetContextOk() (*string, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *ConditionBreadcrumb) SetContext(v string)`

SetContext sets Context field to given value.

### HasContext

`func (o *ConditionBreadcrumb) HasContext() bool`

HasContext returns a boolean if a field has been set.

### SetContextNil

`func (o *ConditionBreadcrumb) SetContextNil(b bool)`

 SetContextNil sets the value for Context to be an explicit nil

### UnsetContext
`func (o *ConditionBreadcrumb) UnsetContext()`

UnsetContext ensures that no value is present for Context, not even an explicit nil
### GetType

`func (o *ConditionBreadcrumb) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ConditionBreadcrumb) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ConditionBreadcrumb) SetType(v string)`

SetType sets Type field to given value.


### GetItemListElement

`func (o *ConditionBreadcrumb) GetItemListElement() []ConditionBreadcrumbListItem`

GetItemListElement returns the ItemListElement field if non-nil, zero value otherwise.

### GetItemListElementOk

`func (o *ConditionBreadcrumb) GetItemListElementOk() (*[]ConditionBreadcrumbListItem, bool)`

GetItemListElementOk returns a tuple with the ItemListElement field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItemListElement

`func (o *ConditionBreadcrumb) SetItemListElement(v []ConditionBreadcrumbListItem)`

SetItemListElement sets ItemListElement field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


