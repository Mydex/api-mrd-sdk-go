# MdsAllField

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FieldName** | **string** |  | 
**DisplayName** | **NullableString** |  | 
**DataType** | **NullableString** |  | 
**FieldDescription** | **NullableString** |  | 
**FieldExample** | **interface{}** | Example value associated with the field. The returned value type depends on the field definition. | 
**Source** | **NullableString** | Source associated with the MDS field. | 
**FieldOrder** | **interface{}** | Field ordering value as returned by the underlying MDS database. | 
**Length** | **interface{}** | Maximum field length when applicable, as returned by the underlying MDS database. | 
**NotNull** | **interface{}** | Underlying not-null value returned directly from the MDS database. | 
**Default** | **interface{}** | Underlying default value returned directly from the MDS database. | 

## Methods

### NewMdsAllField

`func NewMdsAllField(fieldName string, displayName NullableString, dataType NullableString, fieldDescription NullableString, fieldExample interface{}, source NullableString, fieldOrder interface{}, length interface{}, notNull interface{}, default_ interface{}, ) *MdsAllField`

NewMdsAllField instantiates a new MdsAllField object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMdsAllFieldWithDefaults

`func NewMdsAllFieldWithDefaults() *MdsAllField`

NewMdsAllFieldWithDefaults instantiates a new MdsAllField object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFieldName

`func (o *MdsAllField) GetFieldName() string`

GetFieldName returns the FieldName field if non-nil, zero value otherwise.

### GetFieldNameOk

`func (o *MdsAllField) GetFieldNameOk() (*string, bool)`

GetFieldNameOk returns a tuple with the FieldName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFieldName

`func (o *MdsAllField) SetFieldName(v string)`

SetFieldName sets FieldName field to given value.


### GetDisplayName

`func (o *MdsAllField) GetDisplayName() string`

GetDisplayName returns the DisplayName field if non-nil, zero value otherwise.

### GetDisplayNameOk

`func (o *MdsAllField) GetDisplayNameOk() (*string, bool)`

GetDisplayNameOk returns a tuple with the DisplayName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayName

`func (o *MdsAllField) SetDisplayName(v string)`

SetDisplayName sets DisplayName field to given value.


### SetDisplayNameNil

`func (o *MdsAllField) SetDisplayNameNil(b bool)`

 SetDisplayNameNil sets the value for DisplayName to be an explicit nil

### UnsetDisplayName
`func (o *MdsAllField) UnsetDisplayName()`

UnsetDisplayName ensures that no value is present for DisplayName, not even an explicit nil
### GetDataType

`func (o *MdsAllField) GetDataType() string`

GetDataType returns the DataType field if non-nil, zero value otherwise.

### GetDataTypeOk

`func (o *MdsAllField) GetDataTypeOk() (*string, bool)`

GetDataTypeOk returns a tuple with the DataType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDataType

`func (o *MdsAllField) SetDataType(v string)`

SetDataType sets DataType field to given value.


### SetDataTypeNil

`func (o *MdsAllField) SetDataTypeNil(b bool)`

 SetDataTypeNil sets the value for DataType to be an explicit nil

### UnsetDataType
`func (o *MdsAllField) UnsetDataType()`

UnsetDataType ensures that no value is present for DataType, not even an explicit nil
### GetFieldDescription

`func (o *MdsAllField) GetFieldDescription() string`

GetFieldDescription returns the FieldDescription field if non-nil, zero value otherwise.

### GetFieldDescriptionOk

`func (o *MdsAllField) GetFieldDescriptionOk() (*string, bool)`

GetFieldDescriptionOk returns a tuple with the FieldDescription field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFieldDescription

`func (o *MdsAllField) SetFieldDescription(v string)`

SetFieldDescription sets FieldDescription field to given value.


### SetFieldDescriptionNil

`func (o *MdsAllField) SetFieldDescriptionNil(b bool)`

 SetFieldDescriptionNil sets the value for FieldDescription to be an explicit nil

### UnsetFieldDescription
`func (o *MdsAllField) UnsetFieldDescription()`

UnsetFieldDescription ensures that no value is present for FieldDescription, not even an explicit nil
### GetFieldExample

`func (o *MdsAllField) GetFieldExample() interface{}`

GetFieldExample returns the FieldExample field if non-nil, zero value otherwise.

### GetFieldExampleOk

`func (o *MdsAllField) GetFieldExampleOk() (*interface{}, bool)`

GetFieldExampleOk returns a tuple with the FieldExample field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFieldExample

`func (o *MdsAllField) SetFieldExample(v interface{})`

SetFieldExample sets FieldExample field to given value.


### SetFieldExampleNil

`func (o *MdsAllField) SetFieldExampleNil(b bool)`

 SetFieldExampleNil sets the value for FieldExample to be an explicit nil

### UnsetFieldExample
`func (o *MdsAllField) UnsetFieldExample()`

UnsetFieldExample ensures that no value is present for FieldExample, not even an explicit nil
### GetSource

`func (o *MdsAllField) GetSource() string`

GetSource returns the Source field if non-nil, zero value otherwise.

### GetSourceOk

`func (o *MdsAllField) GetSourceOk() (*string, bool)`

GetSourceOk returns a tuple with the Source field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSource

`func (o *MdsAllField) SetSource(v string)`

SetSource sets Source field to given value.


### SetSourceNil

`func (o *MdsAllField) SetSourceNil(b bool)`

 SetSourceNil sets the value for Source to be an explicit nil

### UnsetSource
`func (o *MdsAllField) UnsetSource()`

UnsetSource ensures that no value is present for Source, not even an explicit nil
### GetFieldOrder

`func (o *MdsAllField) GetFieldOrder() interface{}`

GetFieldOrder returns the FieldOrder field if non-nil, zero value otherwise.

### GetFieldOrderOk

`func (o *MdsAllField) GetFieldOrderOk() (*interface{}, bool)`

GetFieldOrderOk returns a tuple with the FieldOrder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFieldOrder

`func (o *MdsAllField) SetFieldOrder(v interface{})`

SetFieldOrder sets FieldOrder field to given value.


### SetFieldOrderNil

`func (o *MdsAllField) SetFieldOrderNil(b bool)`

 SetFieldOrderNil sets the value for FieldOrder to be an explicit nil

### UnsetFieldOrder
`func (o *MdsAllField) UnsetFieldOrder()`

UnsetFieldOrder ensures that no value is present for FieldOrder, not even an explicit nil
### GetLength

`func (o *MdsAllField) GetLength() interface{}`

GetLength returns the Length field if non-nil, zero value otherwise.

### GetLengthOk

`func (o *MdsAllField) GetLengthOk() (*interface{}, bool)`

GetLengthOk returns a tuple with the Length field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLength

`func (o *MdsAllField) SetLength(v interface{})`

SetLength sets Length field to given value.


### SetLengthNil

`func (o *MdsAllField) SetLengthNil(b bool)`

 SetLengthNil sets the value for Length to be an explicit nil

### UnsetLength
`func (o *MdsAllField) UnsetLength()`

UnsetLength ensures that no value is present for Length, not even an explicit nil
### GetNotNull

`func (o *MdsAllField) GetNotNull() interface{}`

GetNotNull returns the NotNull field if non-nil, zero value otherwise.

### GetNotNullOk

`func (o *MdsAllField) GetNotNullOk() (*interface{}, bool)`

GetNotNullOk returns a tuple with the NotNull field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotNull

`func (o *MdsAllField) SetNotNull(v interface{})`

SetNotNull sets NotNull field to given value.


### SetNotNullNil

`func (o *MdsAllField) SetNotNullNil(b bool)`

 SetNotNullNil sets the value for NotNull to be an explicit nil

### UnsetNotNull
`func (o *MdsAllField) UnsetNotNull()`

UnsetNotNull ensures that no value is present for NotNull, not even an explicit nil
### GetDefault

`func (o *MdsAllField) GetDefault() interface{}`

GetDefault returns the Default field if non-nil, zero value otherwise.

### GetDefaultOk

`func (o *MdsAllField) GetDefaultOk() (*interface{}, bool)`

GetDefaultOk returns a tuple with the Default field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefault

`func (o *MdsAllField) SetDefault(v interface{})`

SetDefault sets Default field to given value.


### SetDefaultNil

`func (o *MdsAllField) SetDefaultNil(b bool)`

 SetDefaultNil sets the value for Default to be an explicit nil

### UnsetDefault
`func (o *MdsAllField) UnsetDefault()`

UnsetDefault ensures that no value is present for Default, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


