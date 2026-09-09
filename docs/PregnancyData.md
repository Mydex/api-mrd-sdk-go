# PregnancyData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to **string** |  | [optional] 
**Type** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**CopyrightHolder** | Pointer to [**PregnancyCopyrightHolder**](PregnancyCopyrightHolder.md) |  | [optional] 
**License** | Pointer to **string** |  | [optional] 
**Author** | Pointer to [**PregnancyAuthor**](PregnancyAuthor.md) |  | [optional] 
**About** | Pointer to [**PregnancyAbout**](PregnancyAbout.md) |  | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Url** | Pointer to **NullableString** | Canonical content URL. An MRD API URL is normally returned by default and is rewritten where applicable when nhs_links is enabled. | [optional] 
**Genre** | Pointer to **[]string** | Page genres. Pregnancy pages may return an empty array. | [optional] 
**Keywords** | Pointer to [**NullableLivewellAboutAlternateName**](LivewellAboutAlternateName.md) |  | [optional] 
**DateModified** | Pointer to **NullableTime** |  | [optional] 
**LastReviewed** | Pointer to **[]string** | Review date and review-due date when supplied by the source. | [optional] 
**HasPart** | Pointer to [**[]PregnancyHealthTopicContent**](PregnancyHealthTopicContent.md) | Structured health-topic sections. Some category pages may return an empty array. | [optional] 
**Breadcrumb** | Pointer to [**PregnancyBreadcrumb**](PregnancyBreadcrumb.md) |  | [optional] 
**RelatedLink** | Pointer to [**[]PregnancyRelatedLink**](PregnancyRelatedLink.md) | Navigation links associated with the page when supplied by the source. | [optional] 
**Headline** | Pointer to **NullableString** | Page headline. Empty strings are valid. | [optional] 
**ContentSubTypes** | Pointer to **[]string** |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]PregnancyContentElement**](PregnancyContentElement.md) | Top-level Pregnancy page content. The exact elements depend on the requested NHS page. | [optional] 
**ExpanderGroups** | Pointer to [**[]PregnancyExpanderGroup**](PregnancyExpanderGroup.md) | Expandable content groups when supplied by the Pregnancy source data. | [optional] 
**Webpage** | Pointer to **NullableString** | Original NHS webpage URL. | [optional] 
**Id** | Pointer to **NullableInt32** |  | [optional] 
**RouteMapping** | Pointer to **NullableString** |  | [optional] 
**Redirect** | Pointer to **NullableString** | Redirect value from the source dataset. Empty strings are valid. | [optional] 

## Methods

### NewPregnancyData

`func NewPregnancyData() *PregnancyData`

NewPregnancyData instantiates a new PregnancyData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPregnancyDataWithDefaults

`func NewPregnancyDataWithDefaults() *PregnancyData`

NewPregnancyDataWithDefaults instantiates a new PregnancyData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *PregnancyData) GetContext() string`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *PregnancyData) GetContextOk() (*string, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *PregnancyData) SetContext(v string)`

SetContext sets Context field to given value.

### HasContext

`func (o *PregnancyData) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetType

`func (o *PregnancyData) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *PregnancyData) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *PregnancyData) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *PregnancyData) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *PregnancyData) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PregnancyData) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PregnancyData) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PregnancyData) HasName() bool`

HasName returns a boolean if a field has been set.

### GetCopyrightHolder

`func (o *PregnancyData) GetCopyrightHolder() PregnancyCopyrightHolder`

GetCopyrightHolder returns the CopyrightHolder field if non-nil, zero value otherwise.

### GetCopyrightHolderOk

`func (o *PregnancyData) GetCopyrightHolderOk() (*PregnancyCopyrightHolder, bool)`

GetCopyrightHolderOk returns a tuple with the CopyrightHolder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCopyrightHolder

`func (o *PregnancyData) SetCopyrightHolder(v PregnancyCopyrightHolder)`

SetCopyrightHolder sets CopyrightHolder field to given value.

### HasCopyrightHolder

`func (o *PregnancyData) HasCopyrightHolder() bool`

HasCopyrightHolder returns a boolean if a field has been set.

### GetLicense

`func (o *PregnancyData) GetLicense() string`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *PregnancyData) GetLicenseOk() (*string, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *PregnancyData) SetLicense(v string)`

SetLicense sets License field to given value.

### HasLicense

`func (o *PregnancyData) HasLicense() bool`

HasLicense returns a boolean if a field has been set.

### GetAuthor

`func (o *PregnancyData) GetAuthor() PregnancyAuthor`

GetAuthor returns the Author field if non-nil, zero value otherwise.

### GetAuthorOk

`func (o *PregnancyData) GetAuthorOk() (*PregnancyAuthor, bool)`

GetAuthorOk returns a tuple with the Author field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthor

`func (o *PregnancyData) SetAuthor(v PregnancyAuthor)`

SetAuthor sets Author field to given value.

### HasAuthor

`func (o *PregnancyData) HasAuthor() bool`

HasAuthor returns a boolean if a field has been set.

### GetAbout

`func (o *PregnancyData) GetAbout() PregnancyAbout`

GetAbout returns the About field if non-nil, zero value otherwise.

### GetAboutOk

`func (o *PregnancyData) GetAboutOk() (*PregnancyAbout, bool)`

GetAboutOk returns a tuple with the About field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAbout

`func (o *PregnancyData) SetAbout(v PregnancyAbout)`

SetAbout sets About field to given value.

### HasAbout

`func (o *PregnancyData) HasAbout() bool`

HasAbout returns a boolean if a field has been set.

### GetDescription

`func (o *PregnancyData) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PregnancyData) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PregnancyData) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PregnancyData) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *PregnancyData) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *PregnancyData) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *PregnancyData) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *PregnancyData) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *PregnancyData) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *PregnancyData) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *PregnancyData) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *PregnancyData) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetGenre

`func (o *PregnancyData) GetGenre() []string`

GetGenre returns the Genre field if non-nil, zero value otherwise.

### GetGenreOk

`func (o *PregnancyData) GetGenreOk() (*[]string, bool)`

GetGenreOk returns a tuple with the Genre field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGenre

`func (o *PregnancyData) SetGenre(v []string)`

SetGenre sets Genre field to given value.

### HasGenre

`func (o *PregnancyData) HasGenre() bool`

HasGenre returns a boolean if a field has been set.

### GetKeywords

`func (o *PregnancyData) GetKeywords() LivewellAboutAlternateName`

GetKeywords returns the Keywords field if non-nil, zero value otherwise.

### GetKeywordsOk

`func (o *PregnancyData) GetKeywordsOk() (*LivewellAboutAlternateName, bool)`

GetKeywordsOk returns a tuple with the Keywords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeywords

`func (o *PregnancyData) SetKeywords(v LivewellAboutAlternateName)`

SetKeywords sets Keywords field to given value.

### HasKeywords

`func (o *PregnancyData) HasKeywords() bool`

HasKeywords returns a boolean if a field has been set.

### SetKeywordsNil

`func (o *PregnancyData) SetKeywordsNil(b bool)`

 SetKeywordsNil sets the value for Keywords to be an explicit nil

### UnsetKeywords
`func (o *PregnancyData) UnsetKeywords()`

UnsetKeywords ensures that no value is present for Keywords, not even an explicit nil
### GetDateModified

`func (o *PregnancyData) GetDateModified() time.Time`

GetDateModified returns the DateModified field if non-nil, zero value otherwise.

### GetDateModifiedOk

`func (o *PregnancyData) GetDateModifiedOk() (*time.Time, bool)`

GetDateModifiedOk returns a tuple with the DateModified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateModified

`func (o *PregnancyData) SetDateModified(v time.Time)`

SetDateModified sets DateModified field to given value.

### HasDateModified

`func (o *PregnancyData) HasDateModified() bool`

HasDateModified returns a boolean if a field has been set.

### SetDateModifiedNil

`func (o *PregnancyData) SetDateModifiedNil(b bool)`

 SetDateModifiedNil sets the value for DateModified to be an explicit nil

### UnsetDateModified
`func (o *PregnancyData) UnsetDateModified()`

UnsetDateModified ensures that no value is present for DateModified, not even an explicit nil
### GetLastReviewed

`func (o *PregnancyData) GetLastReviewed() []string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *PregnancyData) GetLastReviewedOk() (*[]string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *PregnancyData) SetLastReviewed(v []string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *PregnancyData) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### SetLastReviewedNil

`func (o *PregnancyData) SetLastReviewedNil(b bool)`

 SetLastReviewedNil sets the value for LastReviewed to be an explicit nil

### UnsetLastReviewed
`func (o *PregnancyData) UnsetLastReviewed()`

UnsetLastReviewed ensures that no value is present for LastReviewed, not even an explicit nil
### GetHasPart

`func (o *PregnancyData) GetHasPart() []PregnancyHealthTopicContent`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *PregnancyData) GetHasPartOk() (*[]PregnancyHealthTopicContent, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *PregnancyData) SetHasPart(v []PregnancyHealthTopicContent)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *PregnancyData) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### GetBreadcrumb

`func (o *PregnancyData) GetBreadcrumb() PregnancyBreadcrumb`

GetBreadcrumb returns the Breadcrumb field if non-nil, zero value otherwise.

### GetBreadcrumbOk

`func (o *PregnancyData) GetBreadcrumbOk() (*PregnancyBreadcrumb, bool)`

GetBreadcrumbOk returns a tuple with the Breadcrumb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBreadcrumb

`func (o *PregnancyData) SetBreadcrumb(v PregnancyBreadcrumb)`

SetBreadcrumb sets Breadcrumb field to given value.

### HasBreadcrumb

`func (o *PregnancyData) HasBreadcrumb() bool`

HasBreadcrumb returns a boolean if a field has been set.

### GetRelatedLink

`func (o *PregnancyData) GetRelatedLink() []PregnancyRelatedLink`

GetRelatedLink returns the RelatedLink field if non-nil, zero value otherwise.

### GetRelatedLinkOk

`func (o *PregnancyData) GetRelatedLinkOk() (*[]PregnancyRelatedLink, bool)`

GetRelatedLinkOk returns a tuple with the RelatedLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelatedLink

`func (o *PregnancyData) SetRelatedLink(v []PregnancyRelatedLink)`

SetRelatedLink sets RelatedLink field to given value.

### HasRelatedLink

`func (o *PregnancyData) HasRelatedLink() bool`

HasRelatedLink returns a boolean if a field has been set.

### SetRelatedLinkNil

`func (o *PregnancyData) SetRelatedLinkNil(b bool)`

 SetRelatedLinkNil sets the value for RelatedLink to be an explicit nil

### UnsetRelatedLink
`func (o *PregnancyData) UnsetRelatedLink()`

UnsetRelatedLink ensures that no value is present for RelatedLink, not even an explicit nil
### GetHeadline

`func (o *PregnancyData) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *PregnancyData) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *PregnancyData) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *PregnancyData) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *PregnancyData) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *PregnancyData) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetContentSubTypes

`func (o *PregnancyData) GetContentSubTypes() []string`

GetContentSubTypes returns the ContentSubTypes field if non-nil, zero value otherwise.

### GetContentSubTypesOk

`func (o *PregnancyData) GetContentSubTypesOk() (*[]string, bool)`

GetContentSubTypesOk returns a tuple with the ContentSubTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentSubTypes

`func (o *PregnancyData) SetContentSubTypes(v []string)`

SetContentSubTypes sets ContentSubTypes field to given value.

### HasContentSubTypes

`func (o *PregnancyData) HasContentSubTypes() bool`

HasContentSubTypes returns a boolean if a field has been set.

### GetMainEntityOfPage

`func (o *PregnancyData) GetMainEntityOfPage() []PregnancyContentElement`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *PregnancyData) GetMainEntityOfPageOk() (*[]PregnancyContentElement, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *PregnancyData) SetMainEntityOfPage(v []PregnancyContentElement)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *PregnancyData) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetExpanderGroups

`func (o *PregnancyData) GetExpanderGroups() []PregnancyExpanderGroup`

GetExpanderGroups returns the ExpanderGroups field if non-nil, zero value otherwise.

### GetExpanderGroupsOk

`func (o *PregnancyData) GetExpanderGroupsOk() (*[]PregnancyExpanderGroup, bool)`

GetExpanderGroupsOk returns a tuple with the ExpanderGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpanderGroups

`func (o *PregnancyData) SetExpanderGroups(v []PregnancyExpanderGroup)`

SetExpanderGroups sets ExpanderGroups field to given value.

### HasExpanderGroups

`func (o *PregnancyData) HasExpanderGroups() bool`

HasExpanderGroups returns a boolean if a field has been set.

### SetExpanderGroupsNil

`func (o *PregnancyData) SetExpanderGroupsNil(b bool)`

 SetExpanderGroupsNil sets the value for ExpanderGroups to be an explicit nil

### UnsetExpanderGroups
`func (o *PregnancyData) UnsetExpanderGroups()`

UnsetExpanderGroups ensures that no value is present for ExpanderGroups, not even an explicit nil
### GetWebpage

`func (o *PregnancyData) GetWebpage() string`

GetWebpage returns the Webpage field if non-nil, zero value otherwise.

### GetWebpageOk

`func (o *PregnancyData) GetWebpageOk() (*string, bool)`

GetWebpageOk returns a tuple with the Webpage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebpage

`func (o *PregnancyData) SetWebpage(v string)`

SetWebpage sets Webpage field to given value.

### HasWebpage

`func (o *PregnancyData) HasWebpage() bool`

HasWebpage returns a boolean if a field has been set.

### SetWebpageNil

`func (o *PregnancyData) SetWebpageNil(b bool)`

 SetWebpageNil sets the value for Webpage to be an explicit nil

### UnsetWebpage
`func (o *PregnancyData) UnsetWebpage()`

UnsetWebpage ensures that no value is present for Webpage, not even an explicit nil
### GetId

`func (o *PregnancyData) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *PregnancyData) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *PregnancyData) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *PregnancyData) HasId() bool`

HasId returns a boolean if a field has been set.

### SetIdNil

`func (o *PregnancyData) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *PregnancyData) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetRouteMapping

`func (o *PregnancyData) GetRouteMapping() string`

GetRouteMapping returns the RouteMapping field if non-nil, zero value otherwise.

### GetRouteMappingOk

`func (o *PregnancyData) GetRouteMappingOk() (*string, bool)`

GetRouteMappingOk returns a tuple with the RouteMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteMapping

`func (o *PregnancyData) SetRouteMapping(v string)`

SetRouteMapping sets RouteMapping field to given value.

### HasRouteMapping

`func (o *PregnancyData) HasRouteMapping() bool`

HasRouteMapping returns a boolean if a field has been set.

### SetRouteMappingNil

`func (o *PregnancyData) SetRouteMappingNil(b bool)`

 SetRouteMappingNil sets the value for RouteMapping to be an explicit nil

### UnsetRouteMapping
`func (o *PregnancyData) UnsetRouteMapping()`

UnsetRouteMapping ensures that no value is present for RouteMapping, not even an explicit nil
### GetRedirect

`func (o *PregnancyData) GetRedirect() string`

GetRedirect returns the Redirect field if non-nil, zero value otherwise.

### GetRedirectOk

`func (o *PregnancyData) GetRedirectOk() (*string, bool)`

GetRedirectOk returns a tuple with the Redirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedirect

`func (o *PregnancyData) SetRedirect(v string)`

SetRedirect sets Redirect field to given value.

### HasRedirect

`func (o *PregnancyData) HasRedirect() bool`

HasRedirect returns a boolean if a field has been set.

### SetRedirectNil

`func (o *PregnancyData) SetRedirectNil(b bool)`

 SetRedirectNil sets the value for Redirect to be an explicit nil

### UnsetRedirect
`func (o *PregnancyData) UnsetRedirect()`

UnsetRedirect ensures that no value is present for Redirect, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


