# ConditionResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | **string** |  | 
**Type** | **string** |  | 
**Name** | **string** |  | 
**CopyrightHolder** | Pointer to [**ConditionOrganisation**](ConditionOrganisation.md) |  | [optional] 
**License** | Pointer to **NullableString** |  | [optional] 
**Author** | Pointer to [**ConditionOrganisation**](ConditionOrganisation.md) |  | [optional] 
**About** | Pointer to [**ConditionAbout**](ConditionAbout.md) |  | [optional] 
**Description** | **string** |  | 
**Url** | **string** | MRD URL by default or the original NHS URL when nhs_links is enabled. | 
**Genre** | Pointer to **[]string** |  | [optional] 
**Keywords** | Pointer to [**ConditionKeywords**](ConditionKeywords.md) |  | [optional] 
**DateModified** | Pointer to **NullableTime** |  | [optional] 
**LastReviewed** | Pointer to [**[]time.Time**](time.Time.md) | The last review date followed by the next review-due date when supplied. | [optional] 
**Breadcrumb** | Pointer to [**ConditionBreadcrumb**](ConditionBreadcrumb.md) |  | [optional] 
**HasPart** | Pointer to [**[]ConditionHealthTopicContent**](ConditionHealthTopicContent.md) |  | [optional] 
**RelatedLink** | Pointer to [**[]ConditionRelatedLink**](ConditionRelatedLink.md) |  | [optional] 
**ContentSubTypes** | Pointer to **[]string** |  | [optional] 
**Headline** | Pointer to **NullableString** |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]ConditionContentNode**](ConditionContentNode.md) |  | [optional] 
**Webpage** | Pointer to **string** |  | [optional] 
**Id** | **int64** |  | 
**RouteMapping** | **string** |  | 
**Success** | **int32** |  | 
**Message** | **string** |  | 

## Methods

### NewConditionResponse

`func NewConditionResponse(context string, type_ string, name string, description string, url string, id int64, routeMapping string, success int32, message string, ) *ConditionResponse`

NewConditionResponse instantiates a new ConditionResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConditionResponseWithDefaults

`func NewConditionResponseWithDefaults() *ConditionResponse`

NewConditionResponseWithDefaults instantiates a new ConditionResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *ConditionResponse) GetContext() string`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *ConditionResponse) GetContextOk() (*string, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *ConditionResponse) SetContext(v string)`

SetContext sets Context field to given value.


### GetType

`func (o *ConditionResponse) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ConditionResponse) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ConditionResponse) SetType(v string)`

SetType sets Type field to given value.


### GetName

`func (o *ConditionResponse) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ConditionResponse) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ConditionResponse) SetName(v string)`

SetName sets Name field to given value.


### GetCopyrightHolder

`func (o *ConditionResponse) GetCopyrightHolder() ConditionOrganisation`

GetCopyrightHolder returns the CopyrightHolder field if non-nil, zero value otherwise.

### GetCopyrightHolderOk

`func (o *ConditionResponse) GetCopyrightHolderOk() (*ConditionOrganisation, bool)`

GetCopyrightHolderOk returns a tuple with the CopyrightHolder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCopyrightHolder

`func (o *ConditionResponse) SetCopyrightHolder(v ConditionOrganisation)`

SetCopyrightHolder sets CopyrightHolder field to given value.

### HasCopyrightHolder

`func (o *ConditionResponse) HasCopyrightHolder() bool`

HasCopyrightHolder returns a boolean if a field has been set.

### GetLicense

`func (o *ConditionResponse) GetLicense() string`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *ConditionResponse) GetLicenseOk() (*string, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *ConditionResponse) SetLicense(v string)`

SetLicense sets License field to given value.

### HasLicense

`func (o *ConditionResponse) HasLicense() bool`

HasLicense returns a boolean if a field has been set.

### SetLicenseNil

`func (o *ConditionResponse) SetLicenseNil(b bool)`

 SetLicenseNil sets the value for License to be an explicit nil

### UnsetLicense
`func (o *ConditionResponse) UnsetLicense()`

UnsetLicense ensures that no value is present for License, not even an explicit nil
### GetAuthor

`func (o *ConditionResponse) GetAuthor() ConditionOrganisation`

GetAuthor returns the Author field if non-nil, zero value otherwise.

### GetAuthorOk

`func (o *ConditionResponse) GetAuthorOk() (*ConditionOrganisation, bool)`

GetAuthorOk returns a tuple with the Author field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthor

`func (o *ConditionResponse) SetAuthor(v ConditionOrganisation)`

SetAuthor sets Author field to given value.

### HasAuthor

`func (o *ConditionResponse) HasAuthor() bool`

HasAuthor returns a boolean if a field has been set.

### GetAbout

`func (o *ConditionResponse) GetAbout() ConditionAbout`

GetAbout returns the About field if non-nil, zero value otherwise.

### GetAboutOk

`func (o *ConditionResponse) GetAboutOk() (*ConditionAbout, bool)`

GetAboutOk returns a tuple with the About field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAbout

`func (o *ConditionResponse) SetAbout(v ConditionAbout)`

SetAbout sets About field to given value.

### HasAbout

`func (o *ConditionResponse) HasAbout() bool`

HasAbout returns a boolean if a field has been set.

### GetDescription

`func (o *ConditionResponse) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ConditionResponse) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ConditionResponse) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetUrl

`func (o *ConditionResponse) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *ConditionResponse) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *ConditionResponse) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetGenre

`func (o *ConditionResponse) GetGenre() []string`

GetGenre returns the Genre field if non-nil, zero value otherwise.

### GetGenreOk

`func (o *ConditionResponse) GetGenreOk() (*[]string, bool)`

GetGenreOk returns a tuple with the Genre field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGenre

`func (o *ConditionResponse) SetGenre(v []string)`

SetGenre sets Genre field to given value.

### HasGenre

`func (o *ConditionResponse) HasGenre() bool`

HasGenre returns a boolean if a field has been set.

### GetKeywords

`func (o *ConditionResponse) GetKeywords() ConditionKeywords`

GetKeywords returns the Keywords field if non-nil, zero value otherwise.

### GetKeywordsOk

`func (o *ConditionResponse) GetKeywordsOk() (*ConditionKeywords, bool)`

GetKeywordsOk returns a tuple with the Keywords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeywords

`func (o *ConditionResponse) SetKeywords(v ConditionKeywords)`

SetKeywords sets Keywords field to given value.

### HasKeywords

`func (o *ConditionResponse) HasKeywords() bool`

HasKeywords returns a boolean if a field has been set.

### GetDateModified

`func (o *ConditionResponse) GetDateModified() time.Time`

GetDateModified returns the DateModified field if non-nil, zero value otherwise.

### GetDateModifiedOk

`func (o *ConditionResponse) GetDateModifiedOk() (*time.Time, bool)`

GetDateModifiedOk returns a tuple with the DateModified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateModified

`func (o *ConditionResponse) SetDateModified(v time.Time)`

SetDateModified sets DateModified field to given value.

### HasDateModified

`func (o *ConditionResponse) HasDateModified() bool`

HasDateModified returns a boolean if a field has been set.

### SetDateModifiedNil

`func (o *ConditionResponse) SetDateModifiedNil(b bool)`

 SetDateModifiedNil sets the value for DateModified to be an explicit nil

### UnsetDateModified
`func (o *ConditionResponse) UnsetDateModified()`

UnsetDateModified ensures that no value is present for DateModified, not even an explicit nil
### GetLastReviewed

`func (o *ConditionResponse) GetLastReviewed() []time.Time`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *ConditionResponse) GetLastReviewedOk() (*[]time.Time, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *ConditionResponse) SetLastReviewed(v []time.Time)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *ConditionResponse) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### GetBreadcrumb

`func (o *ConditionResponse) GetBreadcrumb() ConditionBreadcrumb`

GetBreadcrumb returns the Breadcrumb field if non-nil, zero value otherwise.

### GetBreadcrumbOk

`func (o *ConditionResponse) GetBreadcrumbOk() (*ConditionBreadcrumb, bool)`

GetBreadcrumbOk returns a tuple with the Breadcrumb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBreadcrumb

`func (o *ConditionResponse) SetBreadcrumb(v ConditionBreadcrumb)`

SetBreadcrumb sets Breadcrumb field to given value.

### HasBreadcrumb

`func (o *ConditionResponse) HasBreadcrumb() bool`

HasBreadcrumb returns a boolean if a field has been set.

### GetHasPart

`func (o *ConditionResponse) GetHasPart() []ConditionHealthTopicContent`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *ConditionResponse) GetHasPartOk() (*[]ConditionHealthTopicContent, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *ConditionResponse) SetHasPart(v []ConditionHealthTopicContent)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *ConditionResponse) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### GetRelatedLink

`func (o *ConditionResponse) GetRelatedLink() []ConditionRelatedLink`

GetRelatedLink returns the RelatedLink field if non-nil, zero value otherwise.

### GetRelatedLinkOk

`func (o *ConditionResponse) GetRelatedLinkOk() (*[]ConditionRelatedLink, bool)`

GetRelatedLinkOk returns a tuple with the RelatedLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelatedLink

`func (o *ConditionResponse) SetRelatedLink(v []ConditionRelatedLink)`

SetRelatedLink sets RelatedLink field to given value.

### HasRelatedLink

`func (o *ConditionResponse) HasRelatedLink() bool`

HasRelatedLink returns a boolean if a field has been set.

### GetContentSubTypes

`func (o *ConditionResponse) GetContentSubTypes() []string`

GetContentSubTypes returns the ContentSubTypes field if non-nil, zero value otherwise.

### GetContentSubTypesOk

`func (o *ConditionResponse) GetContentSubTypesOk() (*[]string, bool)`

GetContentSubTypesOk returns a tuple with the ContentSubTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentSubTypes

`func (o *ConditionResponse) SetContentSubTypes(v []string)`

SetContentSubTypes sets ContentSubTypes field to given value.

### HasContentSubTypes

`func (o *ConditionResponse) HasContentSubTypes() bool`

HasContentSubTypes returns a boolean if a field has been set.

### GetHeadline

`func (o *ConditionResponse) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *ConditionResponse) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *ConditionResponse) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *ConditionResponse) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *ConditionResponse) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *ConditionResponse) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetMainEntityOfPage

`func (o *ConditionResponse) GetMainEntityOfPage() []ConditionContentNode`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *ConditionResponse) GetMainEntityOfPageOk() (*[]ConditionContentNode, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *ConditionResponse) SetMainEntityOfPage(v []ConditionContentNode)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *ConditionResponse) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetWebpage

`func (o *ConditionResponse) GetWebpage() string`

GetWebpage returns the Webpage field if non-nil, zero value otherwise.

### GetWebpageOk

`func (o *ConditionResponse) GetWebpageOk() (*string, bool)`

GetWebpageOk returns a tuple with the Webpage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebpage

`func (o *ConditionResponse) SetWebpage(v string)`

SetWebpage sets Webpage field to given value.

### HasWebpage

`func (o *ConditionResponse) HasWebpage() bool`

HasWebpage returns a boolean if a field has been set.

### GetId

`func (o *ConditionResponse) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ConditionResponse) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ConditionResponse) SetId(v int64)`

SetId sets Id field to given value.


### GetRouteMapping

`func (o *ConditionResponse) GetRouteMapping() string`

GetRouteMapping returns the RouteMapping field if non-nil, zero value otherwise.

### GetRouteMappingOk

`func (o *ConditionResponse) GetRouteMappingOk() (*string, bool)`

GetRouteMappingOk returns a tuple with the RouteMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteMapping

`func (o *ConditionResponse) SetRouteMapping(v string)`

SetRouteMapping sets RouteMapping field to given value.


### GetSuccess

`func (o *ConditionResponse) GetSuccess() int32`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *ConditionResponse) GetSuccessOk() (*int32, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *ConditionResponse) SetSuccess(v int32)`

SetSuccess sets Success field to given value.


### GetMessage

`func (o *ConditionResponse) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ConditionResponse) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ConditionResponse) SetMessage(v string)`

SetMessage sets Message field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


