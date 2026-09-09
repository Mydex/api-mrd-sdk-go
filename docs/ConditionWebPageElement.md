# ConditionWebPageElement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | Pointer to **NullableString** |  | [optional] 
**Identifier** | Pointer to [**NullableConditionVideoObjectIdentifier**](ConditionVideoObjectIdentifier.md) |  | [optional] 
**Name** | Pointer to **NullableString** |  | [optional] 
**Position** | Pointer to **NullableInt32** |  | [optional] 
**Headline** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Text** | Pointer to **NullableString** | Content text. HTML is included by default and removed when no_html is enabled. | [optional] 
**Url** | Pointer to **NullableString** |  | [optional] 
**HasHealthAspect** | Pointer to **NullableString** |  | [optional] 
**Links** | Pointer to [**[]ConditionLinkValue**](ConditionLinkValue.md) |  | [optional] 
**PotentialAction** | Pointer to [**ConditionPotentialAction**](ConditionPotentialAction.md) |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]ConditionContentNode**](ConditionContentNode.md) |  | [optional] 
**HasPart** | Pointer to [**[]ConditionContentNode**](ConditionContentNode.md) |  | [optional] 

## Methods

### NewConditionWebPageElement

`func NewConditionWebPageElement() *ConditionWebPageElement`

NewConditionWebPageElement instantiates a new ConditionWebPageElement object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConditionWebPageElementWithDefaults

`func NewConditionWebPageElementWithDefaults() *ConditionWebPageElement`

NewConditionWebPageElementWithDefaults instantiates a new ConditionWebPageElement object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *ConditionWebPageElement) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ConditionWebPageElement) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ConditionWebPageElement) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *ConditionWebPageElement) HasType() bool`

HasType returns a boolean if a field has been set.

### SetTypeNil

`func (o *ConditionWebPageElement) SetTypeNil(b bool)`

 SetTypeNil sets the value for Type to be an explicit nil

### UnsetType
`func (o *ConditionWebPageElement) UnsetType()`

UnsetType ensures that no value is present for Type, not even an explicit nil
### GetIdentifier

`func (o *ConditionWebPageElement) GetIdentifier() ConditionVideoObjectIdentifier`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *ConditionWebPageElement) GetIdentifierOk() (*ConditionVideoObjectIdentifier, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *ConditionWebPageElement) SetIdentifier(v ConditionVideoObjectIdentifier)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *ConditionWebPageElement) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *ConditionWebPageElement) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *ConditionWebPageElement) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetName

`func (o *ConditionWebPageElement) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ConditionWebPageElement) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ConditionWebPageElement) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ConditionWebPageElement) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *ConditionWebPageElement) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *ConditionWebPageElement) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetPosition

`func (o *ConditionWebPageElement) GetPosition() int32`

GetPosition returns the Position field if non-nil, zero value otherwise.

### GetPositionOk

`func (o *ConditionWebPageElement) GetPositionOk() (*int32, bool)`

GetPositionOk returns a tuple with the Position field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPosition

`func (o *ConditionWebPageElement) SetPosition(v int32)`

SetPosition sets Position field to given value.

### HasPosition

`func (o *ConditionWebPageElement) HasPosition() bool`

HasPosition returns a boolean if a field has been set.

### SetPositionNil

`func (o *ConditionWebPageElement) SetPositionNil(b bool)`

 SetPositionNil sets the value for Position to be an explicit nil

### UnsetPosition
`func (o *ConditionWebPageElement) UnsetPosition()`

UnsetPosition ensures that no value is present for Position, not even an explicit nil
### GetHeadline

`func (o *ConditionWebPageElement) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *ConditionWebPageElement) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *ConditionWebPageElement) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *ConditionWebPageElement) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *ConditionWebPageElement) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *ConditionWebPageElement) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetDescription

`func (o *ConditionWebPageElement) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ConditionWebPageElement) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ConditionWebPageElement) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ConditionWebPageElement) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *ConditionWebPageElement) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *ConditionWebPageElement) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetText

`func (o *ConditionWebPageElement) GetText() string`

GetText returns the Text field if non-nil, zero value otherwise.

### GetTextOk

`func (o *ConditionWebPageElement) GetTextOk() (*string, bool)`

GetTextOk returns a tuple with the Text field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetText

`func (o *ConditionWebPageElement) SetText(v string)`

SetText sets Text field to given value.

### HasText

`func (o *ConditionWebPageElement) HasText() bool`

HasText returns a boolean if a field has been set.

### SetTextNil

`func (o *ConditionWebPageElement) SetTextNil(b bool)`

 SetTextNil sets the value for Text to be an explicit nil

### UnsetText
`func (o *ConditionWebPageElement) UnsetText()`

UnsetText ensures that no value is present for Text, not even an explicit nil
### GetUrl

`func (o *ConditionWebPageElement) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *ConditionWebPageElement) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *ConditionWebPageElement) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *ConditionWebPageElement) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *ConditionWebPageElement) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *ConditionWebPageElement) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetHasHealthAspect

`func (o *ConditionWebPageElement) GetHasHealthAspect() string`

GetHasHealthAspect returns the HasHealthAspect field if non-nil, zero value otherwise.

### GetHasHealthAspectOk

`func (o *ConditionWebPageElement) GetHasHealthAspectOk() (*string, bool)`

GetHasHealthAspectOk returns a tuple with the HasHealthAspect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasHealthAspect

`func (o *ConditionWebPageElement) SetHasHealthAspect(v string)`

SetHasHealthAspect sets HasHealthAspect field to given value.

### HasHasHealthAspect

`func (o *ConditionWebPageElement) HasHasHealthAspect() bool`

HasHasHealthAspect returns a boolean if a field has been set.

### SetHasHealthAspectNil

`func (o *ConditionWebPageElement) SetHasHealthAspectNil(b bool)`

 SetHasHealthAspectNil sets the value for HasHealthAspect to be an explicit nil

### UnsetHasHealthAspect
`func (o *ConditionWebPageElement) UnsetHasHealthAspect()`

UnsetHasHealthAspect ensures that no value is present for HasHealthAspect, not even an explicit nil
### GetLinks

`func (o *ConditionWebPageElement) GetLinks() []ConditionLinkValue`

GetLinks returns the Links field if non-nil, zero value otherwise.

### GetLinksOk

`func (o *ConditionWebPageElement) GetLinksOk() (*[]ConditionLinkValue, bool)`

GetLinksOk returns a tuple with the Links field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLinks

`func (o *ConditionWebPageElement) SetLinks(v []ConditionLinkValue)`

SetLinks sets Links field to given value.

### HasLinks

`func (o *ConditionWebPageElement) HasLinks() bool`

HasLinks returns a boolean if a field has been set.

### GetPotentialAction

`func (o *ConditionWebPageElement) GetPotentialAction() ConditionPotentialAction`

GetPotentialAction returns the PotentialAction field if non-nil, zero value otherwise.

### GetPotentialActionOk

`func (o *ConditionWebPageElement) GetPotentialActionOk() (*ConditionPotentialAction, bool)`

GetPotentialActionOk returns a tuple with the PotentialAction field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPotentialAction

`func (o *ConditionWebPageElement) SetPotentialAction(v ConditionPotentialAction)`

SetPotentialAction sets PotentialAction field to given value.

### HasPotentialAction

`func (o *ConditionWebPageElement) HasPotentialAction() bool`

HasPotentialAction returns a boolean if a field has been set.

### GetMainEntityOfPage

`func (o *ConditionWebPageElement) GetMainEntityOfPage() []ConditionContentNode`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *ConditionWebPageElement) GetMainEntityOfPageOk() (*[]ConditionContentNode, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *ConditionWebPageElement) SetMainEntityOfPage(v []ConditionContentNode)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *ConditionWebPageElement) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetHasPart

`func (o *ConditionWebPageElement) GetHasPart() []ConditionContentNode`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *ConditionWebPageElement) GetHasPartOk() (*[]ConditionContentNode, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *ConditionWebPageElement) SetHasPart(v []ConditionContentNode)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *ConditionWebPageElement) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


