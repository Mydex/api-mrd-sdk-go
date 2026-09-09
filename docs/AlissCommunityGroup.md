# AlissCommunityGroup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Displayorder** | Pointer to **int32** |  | [optional] 
**Id** | Pointer to **string** |  | [optional] 
**Isrange** | Pointer to **bool** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Slug** | Pointer to **string** |  | [optional] 
**Count** | Pointer to **int32** |  | [optional] 
**ParentId** | Pointer to **NullableString** |  | [optional] 
**SubCommunitygroups** | Pointer to [**[]AlissCommunityGroup**](AlissCommunityGroup.md) |  | [optional] 

## Methods

### NewAlissCommunityGroup

`func NewAlissCommunityGroup() *AlissCommunityGroup`

NewAlissCommunityGroup instantiates a new AlissCommunityGroup object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAlissCommunityGroupWithDefaults

`func NewAlissCommunityGroupWithDefaults() *AlissCommunityGroup`

NewAlissCommunityGroupWithDefaults instantiates a new AlissCommunityGroup object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDisplayorder

`func (o *AlissCommunityGroup) GetDisplayorder() int32`

GetDisplayorder returns the Displayorder field if non-nil, zero value otherwise.

### GetDisplayorderOk

`func (o *AlissCommunityGroup) GetDisplayorderOk() (*int32, bool)`

GetDisplayorderOk returns a tuple with the Displayorder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplayorder

`func (o *AlissCommunityGroup) SetDisplayorder(v int32)`

SetDisplayorder sets Displayorder field to given value.

### HasDisplayorder

`func (o *AlissCommunityGroup) HasDisplayorder() bool`

HasDisplayorder returns a boolean if a field has been set.

### GetId

`func (o *AlissCommunityGroup) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AlissCommunityGroup) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AlissCommunityGroup) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *AlissCommunityGroup) HasId() bool`

HasId returns a boolean if a field has been set.

### GetIsrange

`func (o *AlissCommunityGroup) GetIsrange() bool`

GetIsrange returns the Isrange field if non-nil, zero value otherwise.

### GetIsrangeOk

`func (o *AlissCommunityGroup) GetIsrangeOk() (*bool, bool)`

GetIsrangeOk returns a tuple with the Isrange field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsrange

`func (o *AlissCommunityGroup) SetIsrange(v bool)`

SetIsrange sets Isrange field to given value.

### HasIsrange

`func (o *AlissCommunityGroup) HasIsrange() bool`

HasIsrange returns a boolean if a field has been set.

### GetName

`func (o *AlissCommunityGroup) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AlissCommunityGroup) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AlissCommunityGroup) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *AlissCommunityGroup) HasName() bool`

HasName returns a boolean if a field has been set.

### GetSlug

`func (o *AlissCommunityGroup) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *AlissCommunityGroup) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *AlissCommunityGroup) SetSlug(v string)`

SetSlug sets Slug field to given value.

### HasSlug

`func (o *AlissCommunityGroup) HasSlug() bool`

HasSlug returns a boolean if a field has been set.

### GetCount

`func (o *AlissCommunityGroup) GetCount() int32`

GetCount returns the Count field if non-nil, zero value otherwise.

### GetCountOk

`func (o *AlissCommunityGroup) GetCountOk() (*int32, bool)`

GetCountOk returns a tuple with the Count field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCount

`func (o *AlissCommunityGroup) SetCount(v int32)`

SetCount sets Count field to given value.

### HasCount

`func (o *AlissCommunityGroup) HasCount() bool`

HasCount returns a boolean if a field has been set.

### GetParentId

`func (o *AlissCommunityGroup) GetParentId() string`

GetParentId returns the ParentId field if non-nil, zero value otherwise.

### GetParentIdOk

`func (o *AlissCommunityGroup) GetParentIdOk() (*string, bool)`

GetParentIdOk returns a tuple with the ParentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParentId

`func (o *AlissCommunityGroup) SetParentId(v string)`

SetParentId sets ParentId field to given value.

### HasParentId

`func (o *AlissCommunityGroup) HasParentId() bool`

HasParentId returns a boolean if a field has been set.

### SetParentIdNil

`func (o *AlissCommunityGroup) SetParentIdNil(b bool)`

 SetParentIdNil sets the value for ParentId to be an explicit nil

### UnsetParentId
`func (o *AlissCommunityGroup) UnsetParentId()`

UnsetParentId ensures that no value is present for ParentId, not even an explicit nil
### GetSubCommunitygroups

`func (o *AlissCommunityGroup) GetSubCommunitygroups() []AlissCommunityGroup`

GetSubCommunitygroups returns the SubCommunitygroups field if non-nil, zero value otherwise.

### GetSubCommunitygroupsOk

`func (o *AlissCommunityGroup) GetSubCommunitygroupsOk() (*[]AlissCommunityGroup, bool)`

GetSubCommunitygroupsOk returns a tuple with the SubCommunitygroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubCommunitygroups

`func (o *AlissCommunityGroup) SetSubCommunitygroups(v []AlissCommunityGroup)`

SetSubCommunitygroups sets SubCommunitygroups field to given value.

### HasSubCommunitygroups

`func (o *AlissCommunityGroup) HasSubCommunitygroups() bool`

HasSubCommunitygroups returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


