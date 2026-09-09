# MdsFieldDetails

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FieldName** | **string** |  | 
**DisplayName** | **NullableString** |  | 
**DataType** | **NullableString** |  | 
**NotNull** | **string** | Whether the field is marked not-null. The API serializes this value as the string true or false. | 
**Default** | **NullableString** |  | 
**FieldDescription** | **NullableString** |  | 
**FieldExample** | **interface{}** | Example value associated with the field. The returned value type depends on the field definition. | 
**FieldOrder** | **NullableString** | Field ordering value as serialized by the current API. | 
**Length** | **NullableString** | Maximum field length when applicable, serialized by the current API as a string. | 
**Status** | **NullableString** |  | 

## Methods

### NewMdsFieldDetails

`func NewMdsFieldDetails(fieldName string, displayName NullableString, dataType NullableString, notNull string, default_ NullableString, fieldDescription NullableString, fieldExample interface{}, fieldOrder NullableString, length NullableString, status NullableString, ) *MdsFieldDetails`

NewMdsFieldDetails instantiates a new MdsFieldDetails object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMdsFieldDetailsWithDefaults

`func NewMdsFieldDetailsWithDefaults() *MdsFieldDetails`

NewMdsFieldDetailsWithDefaults instantiates a new MdsFieldDetails object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFieldName

`func (o *MdsFieldDetails) GetFieldName() string`

GetFieldName returns the FieldName field if non-nil, zero value otherwise.

### GetFieldNameOk

`func (o *MdsFieldDetails) GetFieldNameOk() (*string, bool)`

GetFieldNameOk returns a tuple with the FieldName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFieldName

`func (o *MdsFieldDetails) SetFieldName(v string)`

SetFieldName sets FieldName field to given value.


### GetDisplayName

`func (o *MdsFieldDetails) GetDisplayName() string`

GetDisplayName returns the DisplayName field if non-nil, zero value otherwise.

### GetDisplayNameOk

`func (o *MdsFieldDetails) GetDisplayNameOk() (*string, bool)`

GetDisplayNameOk returns a tuple with the DisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayName

`func (o *MdsFieldDetails) SetDisplayName(v string)`

SetDisplayName sets DisplayName field to given value.


### SetDisplayNameNil

`func (o *MdsFieldDetails) SetDisplayNameNil(b bool)`

 SetDisplayNameNil sets the value for DisplayName to be an explicit nil

### UnsetDisplayName
`func (o *MdsFieldDetails) UnsetDisplayName()`

UnsetDisplayName ensures that no value is present for DisplayName, not even an explicit nil
### GetDataType

`func (o *MdsFieldDetails) GetDataType() string`

GetDataType returns the DataType field if non-nil, zero value otherwise.

### GetDataTypeOk

`func (o *MdsFieldDetails) GetDataTypeOk() (*string, bool)`

GetDataTypeOk returns a tuple with the DataType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDataType

`func (o *MdsFieldDetails) SetDataType(v string)`

SetDataType sets DataType field to given value.


### SetDataTypeNil

`func (o *MdsFieldDetails) SetDataTypeNil(b bool)`

 SetDataTypeNil sets the value for DataType to be an explicit nil

### UnsetDataType
`func (o *MdsFieldDetails) UnsetDataType()`

UnsetDataType ensures that no value is present for DataType, not even an explicit nil
### GetNotNull

`func (o *MdsFieldDetails) GetNotNull() string`

GetNotNull returns the NotNull field if non-nil, zero value otherwise.

### GetNotNullOk

`func (o *MdsFieldDetails) GetNotNullOk() (*string, bool)`

GetNotNullOk returns a tuple with the NotNull field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotNull

`func (o *MdsFieldDetails) SetNotNull(v string)`

SetNotNull sets NotNull field to given value.


### GetDefault

`func (o *MdsFieldDetails) GetDefault() string`

GetDefault returns the Default field if non-nil, zero value otherwise.

### GetDefaultOk

`func (o *MdsFieldDetails) GetDefaultOk() (*string, bool)`

GetDefaultOk returns a tuple with the Default field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefault

`func (o *MdsFieldDetails) SetDefault(v string)`

SetDefault sets Default field to given value.


### SetDefaultNil

`func (o *MdsFieldDetails) SetDefaultNil(b bool)`

 SetDefaultNil sets the value for Default to be an explicit nil

### UnsetDefault
`func (o *MdsFieldDetails) UnsetDefault()`

UnsetDefault ensures that no value is present for Default, not even an explicit nil
### GetFieldDescription

`func (o *MdsFieldDetails) GetFieldDescription() string`

GetFieldDescription returns the FieldDescription field if non-nil, zero value otherwise.

### GetFieldDescriptionOk

`func (o *MdsFieldDetails) GetFieldDescriptionOk() (*string, bool)`

GetFieldDescriptionOk returns a tuple with the FieldDescription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFieldDescription

`func (o *MdsFieldDetails) SetFieldDescription(v string)`

SetFieldDescription sets FieldDescription field to given value.


### SetFieldDescriptionNil

`func (o *MdsFieldDetails) SetFieldDescriptionNil(b bool)`

 SetFieldDescriptionNil sets the value for FieldDescription to be an explicit nil

### UnsetFieldDescription
`func (o *MdsFieldDetails) UnsetFieldDescription()`

UnsetFieldDescription ensures that no value is present for FieldDescription, not even an explicit nil
### GetFieldExample

`func (o *MdsFieldDetails) GetFieldExample() interface{}`

GetFieldExample returns the FieldExample field if non-nil, zero value otherwise.

### GetFieldExampleOk

`func (o *MdsFieldDetails) GetFieldExampleOk() (*interface{}, bool)`

GetFieldExampleOk returns a tuple with the FieldExample field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFieldExample

`func (o *MdsFieldDetails) SetFieldExample(v interface{})`

SetFieldExample sets FieldExample field to given value.


### SetFieldExampleNil

`func (o *MdsFieldDetails) SetFieldExampleNil(b bool)`

 SetFieldExampleNil sets the value for FieldExample to be an explicit nil

### UnsetFieldExample
`func (o *MdsFieldDetails) UnsetFieldExample()`

UnsetFieldExample ensures that no value is present for FieldExample, not even an explicit nil
### GetFieldOrder

`func (o *MdsFieldDetails) GetFieldOrder() string`

GetFieldOrder returns the FieldOrder field if non-nil, zero value otherwise.

### GetFieldOrderOk

`func (o *MdsFieldDetails) GetFieldOrderOk() (*string, bool)`

GetFieldOrderOk returns a tuple with the FieldOrder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFieldOrder

`func (o *MdsFieldDetails) SetFieldOrder(v string)`

SetFieldOrder sets FieldOrder field to given value.


### SetFieldOrderNil

`func (o *MdsFieldDetails) SetFieldOrderNil(b bool)`

 SetFieldOrderNil sets the value for FieldOrder to be an explicit nil

### UnsetFieldOrder
`func (o *MdsFieldDetails) UnsetFieldOrder()`

UnsetFieldOrder ensures that no value is present for FieldOrder, not even an explicit nil
### GetLength

`func (o *MdsFieldDetails) GetLength() string`

GetLength returns the Length field if non-nil, zero value otherwise.

### GetLengthOk

`func (o *MdsFieldDetails) GetLengthOk() (*string, bool)`

GetLengthOk returns a tuple with the Length field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLength

`func (o *MdsFieldDetails) SetLength(v string)`

SetLength sets Length field to given value.


### SetLengthNil

`func (o *MdsFieldDetails) SetLengthNil(b bool)`

 SetLengthNil sets the value for Length to be an explicit nil

### UnsetLength
`func (o *MdsFieldDetails) UnsetLength()`

UnsetLength ensures that no value is present for Length, not even an explicit nil
### GetStatus

`func (o *MdsFieldDetails) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *MdsFieldDetails) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *MdsFieldDetails) SetStatus(v string)`

SetStatus sets Status field to given value.


### SetStatusNil

`func (o *MdsFieldDetails) SetStatusNil(b bool)`

 SetStatusNil sets the value for Status to be an explicit nil

### UnsetStatus
`func (o *MdsFieldDetails) UnsetStatus()`

UnsetStatus ensures that no value is present for Status, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


