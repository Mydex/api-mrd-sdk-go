# ConditionPage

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

## Methods

### NewConditionPage

`func NewConditionPage(context string, type_ string, name string, description string, url string, id int64, routeMapping string, ) *ConditionPage`

NewConditionPage instantiates a new ConditionPage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConditionPageWithDefaults

`func NewConditionPageWithDefaults() *ConditionPage`

NewConditionPageWithDefaults instantiates a new ConditionPage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *ConditionPage) GetContext() string`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *ConditionPage) GetContextOk() (*string, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *ConditionPage) SetContext(v string)`

SetContext sets Context field to given value.


### GetType

`func (o *ConditionPage) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *ConditionPage) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *ConditionPage) SetType(v string)`

SetType sets Type field to given value.


### GetName

`func (o *ConditionPage) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ConditionPage) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ConditionPage) SetName(v string)`

SetName sets Name field to given value.


### GetCopyrightHolder

`func (o *ConditionPage) GetCopyrightHolder() ConditionOrganisation`

GetCopyrightHolder returns the CopyrightHolder field if non-nil, zero value otherwise.

### GetCopyrightHolderOk

`func (o *ConditionPage) GetCopyrightHolderOk() (*ConditionOrganisation, bool)`

GetCopyrightHolderOk returns a tuple with the CopyrightHolder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCopyrightHolder

`func (o *ConditionPage) SetCopyrightHolder(v ConditionOrganisation)`

SetCopyrightHolder sets CopyrightHolder field to given value.

### HasCopyrightHolder

`func (o *ConditionPage) HasCopyrightHolder() bool`

HasCopyrightHolder returns a boolean if a field has been set.

### GetLicense

`func (o *ConditionPage) GetLicense() string`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *ConditionPage) GetLicenseOk() (*string, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *ConditionPage) SetLicense(v string)`

SetLicense sets License field to given value.

### HasLicense

`func (o *ConditionPage) HasLicense() bool`

HasLicense returns a boolean if a field has been set.

### SetLicenseNil

`func (o *ConditionPage) SetLicenseNil(b bool)`

 SetLicenseNil sets the value for License to be an explicit nil

### UnsetLicense
`func (o *ConditionPage) UnsetLicense()`

UnsetLicense ensures that no value is present for License, not even an explicit nil
### GetAuthor

`func (o *ConditionPage) GetAuthor() ConditionOrganisation`

GetAuthor returns the Author field if non-nil, zero value otherwise.

### GetAuthorOk

`func (o *ConditionPage) GetAuthorOk() (*ConditionOrganisation, bool)`

GetAuthorOk returns a tuple with the Author field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthor

`func (o *ConditionPage) SetAuthor(v ConditionOrganisation)`

SetAuthor sets Author field to given value.

### HasAuthor

`func (o *ConditionPage) HasAuthor() bool`

HasAuthor returns a boolean if a field has been set.

### GetAbout

`func (o *ConditionPage) GetAbout() ConditionAbout`

GetAbout returns the About field if non-nil, zero value otherwise.

### GetAboutOk

`func (o *ConditionPage) GetAboutOk() (*ConditionAbout, bool)`

GetAboutOk returns a tuple with the About field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAbout

`func (o *ConditionPage) SetAbout(v ConditionAbout)`

SetAbout sets About field to given value.

### HasAbout

`func (o *ConditionPage) HasAbout() bool`

HasAbout returns a boolean if a field has been set.

### GetDescription

`func (o *ConditionPage) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ConditionPage) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ConditionPage) SetDescription(v string)`

SetDescription sets Description field to given value.


### GetUrl

`func (o *ConditionPage) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *ConditionPage) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *ConditionPage) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetGenre

`func (o *ConditionPage) GetGenre() []string`

GetGenre returns the Genre field if non-nil, zero value otherwise.

### GetGenreOk

`func (o *ConditionPage) GetGenreOk() (*[]string, bool)`

GetGenreOk returns a tuple with the Genre field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGenre

`func (o *ConditionPage) SetGenre(v []string)`

SetGenre sets Genre field to given value.

### HasGenre

`func (o *ConditionPage) HasGenre() bool`

HasGenre returns a boolean if a field has been set.

### GetKeywords

`func (o *ConditionPage) GetKeywords() ConditionKeywords`

GetKeywords returns the Keywords field if non-nil, zero value otherwise.

### GetKeywordsOk

`func (o *ConditionPage) GetKeywordsOk() (*ConditionKeywords, bool)`

GetKeywordsOk returns a tuple with the Keywords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeywords

`func (o *ConditionPage) SetKeywords(v ConditionKeywords)`

SetKeywords sets Keywords field to given value.

### HasKeywords

`func (o *ConditionPage) HasKeywords() bool`

HasKeywords returns a boolean if a field has been set.

### GetDateModified

`func (o *ConditionPage) GetDateModified() time.Time`

GetDateModified returns the DateModified field if non-nil, zero value otherwise.

### GetDateModifiedOk

`func (o *ConditionPage) GetDateModifiedOk() (*time.Time, bool)`

GetDateModifiedOk returns a tuple with the DateModified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateModified

`func (o *ConditionPage) SetDateModified(v time.Time)`

SetDateModified sets DateModified field to given value.

### HasDateModified

`func (o *ConditionPage) HasDateModified() bool`

HasDateModified returns a boolean if a field has been set.

### SetDateModifiedNil

`func (o *ConditionPage) SetDateModifiedNil(b bool)`

 SetDateModifiedNil sets the value for DateModified to be an explicit nil

### UnsetDateModified
`func (o *ConditionPage) UnsetDateModified()`

UnsetDateModified ensures that no value is present for DateModified, not even an explicit nil
### GetLastReviewed

`func (o *ConditionPage) GetLastReviewed() []time.Time`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *ConditionPage) GetLastReviewedOk() (*[]time.Time, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *ConditionPage) SetLastReviewed(v []time.Time)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *ConditionPage) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### GetBreadcrumb

`func (o *ConditionPage) GetBreadcrumb() ConditionBreadcrumb`

GetBreadcrumb returns the Breadcrumb field if non-nil, zero value otherwise.

### GetBreadcrumbOk

`func (o *ConditionPage) GetBreadcrumbOk() (*ConditionBreadcrumb, bool)`

GetBreadcrumbOk returns a tuple with the Breadcrumb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBreadcrumb

`func (o *ConditionPage) SetBreadcrumb(v ConditionBreadcrumb)`

SetBreadcrumb sets Breadcrumb field to given value.

### HasBreadcrumb

`func (o *ConditionPage) HasBreadcrumb() bool`

HasBreadcrumb returns a boolean if a field has been set.

### GetHasPart

`func (o *ConditionPage) GetHasPart() []ConditionHealthTopicContent`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *ConditionPage) GetHasPartOk() (*[]ConditionHealthTopicContent, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *ConditionPage) SetHasPart(v []ConditionHealthTopicContent)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *ConditionPage) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### GetRelatedLink

`func (o *ConditionPage) GetRelatedLink() []ConditionRelatedLink`

GetRelatedLink returns the RelatedLink field if non-nil, zero value otherwise.

### GetRelatedLinkOk

`func (o *ConditionPage) GetRelatedLinkOk() (*[]ConditionRelatedLink, bool)`

GetRelatedLinkOk returns a tuple with the RelatedLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelatedLink

`func (o *ConditionPage) SetRelatedLink(v []ConditionRelatedLink)`

SetRelatedLink sets RelatedLink field to given value.

### HasRelatedLink

`func (o *ConditionPage) HasRelatedLink() bool`

HasRelatedLink returns a boolean if a field has been set.

### GetContentSubTypes

`func (o *ConditionPage) GetContentSubTypes() []string`

GetContentSubTypes returns the ContentSubTypes field if non-nil, zero value otherwise.

### GetContentSubTypesOk

`func (o *ConditionPage) GetContentSubTypesOk() (*[]string, bool)`

GetContentSubTypesOk returns a tuple with the ContentSubTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentSubTypes

`func (o *ConditionPage) SetContentSubTypes(v []string)`

SetContentSubTypes sets ContentSubTypes field to given value.

### HasContentSubTypes

`func (o *ConditionPage) HasContentSubTypes() bool`

HasContentSubTypes returns a boolean if a field has been set.

### GetHeadline

`func (o *ConditionPage) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *ConditionPage) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *ConditionPage) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *ConditionPage) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *ConditionPage) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *ConditionPage) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetMainEntityOfPage

`func (o *ConditionPage) GetMainEntityOfPage() []ConditionContentNode`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *ConditionPage) GetMainEntityOfPageOk() (*[]ConditionContentNode, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *ConditionPage) SetMainEntityOfPage(v []ConditionContentNode)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *ConditionPage) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetWebpage

`func (o *ConditionPage) GetWebpage() string`

GetWebpage returns the Webpage field if non-nil, zero value otherwise.

### GetWebpageOk

`func (o *ConditionPage) GetWebpageOk() (*string, bool)`

GetWebpageOk returns a tuple with the Webpage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebpage

`func (o *ConditionPage) SetWebpage(v string)`

SetWebpage sets Webpage field to given value.

### HasWebpage

`func (o *ConditionPage) HasWebpage() bool`

HasWebpage returns a boolean if a field has been set.

### GetId

`func (o *ConditionPage) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ConditionPage) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ConditionPage) SetId(v int64)`

SetId sets Id field to given value.


### GetRouteMapping

`func (o *ConditionPage) GetRouteMapping() string`

GetRouteMapping returns the RouteMapping field if non-nil, zero value otherwise.

### GetRouteMappingOk

`func (o *ConditionPage) GetRouteMappingOk() (*string, bool)`

GetRouteMappingOk returns a tuple with the RouteMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteMapping

`func (o *ConditionPage) SetRouteMapping(v string)`

SetRouteMapping sets RouteMapping field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


