# GetPregnancyLevelOne200Response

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
**Message** | **string** |  | 
**IndexOfPregnancyRoutes** | **string** |  | 

## Methods

### NewGetPregnancyLevelOne200Response

`func NewGetPregnancyLevelOne200Response(message string, indexOfPregnancyRoutes string, ) *GetPregnancyLevelOne200Response`

NewGetPregnancyLevelOne200Response instantiates a new GetPregnancyLevelOne200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetPregnancyLevelOne200ResponseWithDefaults

`func NewGetPregnancyLevelOne200ResponseWithDefaults() *GetPregnancyLevelOne200Response`

NewGetPregnancyLevelOne200ResponseWithDefaults instantiates a new GetPregnancyLevelOne200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *GetPregnancyLevelOne200Response) GetContext() string`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *GetPregnancyLevelOne200Response) GetContextOk() (*string, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *GetPregnancyLevelOne200Response) SetContext(v string)`

SetContext sets Context field to given value.

### HasContext

`func (o *GetPregnancyLevelOne200Response) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetType

`func (o *GetPregnancyLevelOne200Response) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *GetPregnancyLevelOne200Response) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *GetPregnancyLevelOne200Response) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *GetPregnancyLevelOne200Response) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *GetPregnancyLevelOne200Response) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetPregnancyLevelOne200Response) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetPregnancyLevelOne200Response) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetPregnancyLevelOne200Response) HasName() bool`

HasName returns a boolean if a field has been set.

### GetCopyrightHolder

`func (o *GetPregnancyLevelOne200Response) GetCopyrightHolder() PregnancyCopyrightHolder`

GetCopyrightHolder returns the CopyrightHolder field if non-nil, zero value otherwise.

### GetCopyrightHolderOk

`func (o *GetPregnancyLevelOne200Response) GetCopyrightHolderOk() (*PregnancyCopyrightHolder, bool)`

GetCopyrightHolderOk returns a tuple with the CopyrightHolder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCopyrightHolder

`func (o *GetPregnancyLevelOne200Response) SetCopyrightHolder(v PregnancyCopyrightHolder)`

SetCopyrightHolder sets CopyrightHolder field to given value.

### HasCopyrightHolder

`func (o *GetPregnancyLevelOne200Response) HasCopyrightHolder() bool`

HasCopyrightHolder returns a boolean if a field has been set.

### GetLicense

`func (o *GetPregnancyLevelOne200Response) GetLicense() string`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *GetPregnancyLevelOne200Response) GetLicenseOk() (*string, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *GetPregnancyLevelOne200Response) SetLicense(v string)`

SetLicense sets License field to given value.

### HasLicense

`func (o *GetPregnancyLevelOne200Response) HasLicense() bool`

HasLicense returns a boolean if a field has been set.

### GetAuthor

`func (o *GetPregnancyLevelOne200Response) GetAuthor() PregnancyAuthor`

GetAuthor returns the Author field if non-nil, zero value otherwise.

### GetAuthorOk

`func (o *GetPregnancyLevelOne200Response) GetAuthorOk() (*PregnancyAuthor, bool)`

GetAuthorOk returns a tuple with the Author field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthor

`func (o *GetPregnancyLevelOne200Response) SetAuthor(v PregnancyAuthor)`

SetAuthor sets Author field to given value.

### HasAuthor

`func (o *GetPregnancyLevelOne200Response) HasAuthor() bool`

HasAuthor returns a boolean if a field has been set.

### GetAbout

`func (o *GetPregnancyLevelOne200Response) GetAbout() PregnancyAbout`

GetAbout returns the About field if non-nil, zero value otherwise.

### GetAboutOk

`func (o *GetPregnancyLevelOne200Response) GetAboutOk() (*PregnancyAbout, bool)`

GetAboutOk returns a tuple with the About field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAbout

`func (o *GetPregnancyLevelOne200Response) SetAbout(v PregnancyAbout)`

SetAbout sets About field to given value.

### HasAbout

`func (o *GetPregnancyLevelOne200Response) HasAbout() bool`

HasAbout returns a boolean if a field has been set.

### GetDescription

`func (o *GetPregnancyLevelOne200Response) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *GetPregnancyLevelOne200Response) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *GetPregnancyLevelOne200Response) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *GetPregnancyLevelOne200Response) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *GetPregnancyLevelOne200Response) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *GetPregnancyLevelOne200Response) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *GetPregnancyLevelOne200Response) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *GetPregnancyLevelOne200Response) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *GetPregnancyLevelOne200Response) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *GetPregnancyLevelOne200Response) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *GetPregnancyLevelOne200Response) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *GetPregnancyLevelOne200Response) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetGenre

`func (o *GetPregnancyLevelOne200Response) GetGenre() []string`

GetGenre returns the Genre field if non-nil, zero value otherwise.

### GetGenreOk

`func (o *GetPregnancyLevelOne200Response) GetGenreOk() (*[]string, bool)`

GetGenreOk returns a tuple with the Genre field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGenre

`func (o *GetPregnancyLevelOne200Response) SetGenre(v []string)`

SetGenre sets Genre field to given value.

### HasGenre

`func (o *GetPregnancyLevelOne200Response) HasGenre() bool`

HasGenre returns a boolean if a field has been set.

### GetKeywords

`func (o *GetPregnancyLevelOne200Response) GetKeywords() LivewellAboutAlternateName`

GetKeywords returns the Keywords field if non-nil, zero value otherwise.

### GetKeywordsOk

`func (o *GetPregnancyLevelOne200Response) GetKeywordsOk() (*LivewellAboutAlternateName, bool)`

GetKeywordsOk returns a tuple with the Keywords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeywords

`func (o *GetPregnancyLevelOne200Response) SetKeywords(v LivewellAboutAlternateName)`

SetKeywords sets Keywords field to given value.

### HasKeywords

`func (o *GetPregnancyLevelOne200Response) HasKeywords() bool`

HasKeywords returns a boolean if a field has been set.

### SetKeywordsNil

`func (o *GetPregnancyLevelOne200Response) SetKeywordsNil(b bool)`

 SetKeywordsNil sets the value for Keywords to be an explicit nil

### UnsetKeywords
`func (o *GetPregnancyLevelOne200Response) UnsetKeywords()`

UnsetKeywords ensures that no value is present for Keywords, not even an explicit nil
### GetDateModified

`func (o *GetPregnancyLevelOne200Response) GetDateModified() time.Time`

GetDateModified returns the DateModified field if non-nil, zero value otherwise.

### GetDateModifiedOk

`func (o *GetPregnancyLevelOne200Response) GetDateModifiedOk() (*time.Time, bool)`

GetDateModifiedOk returns a tuple with the DateModified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateModified

`func (o *GetPregnancyLevelOne200Response) SetDateModified(v time.Time)`

SetDateModified sets DateModified field to given value.

### HasDateModified

`func (o *GetPregnancyLevelOne200Response) HasDateModified() bool`

HasDateModified returns a boolean if a field has been set.

### SetDateModifiedNil

`func (o *GetPregnancyLevelOne200Response) SetDateModifiedNil(b bool)`

 SetDateModifiedNil sets the value for DateModified to be an explicit nil

### UnsetDateModified
`func (o *GetPregnancyLevelOne200Response) UnsetDateModified()`

UnsetDateModified ensures that no value is present for DateModified, not even an explicit nil
### GetLastReviewed

`func (o *GetPregnancyLevelOne200Response) GetLastReviewed() []string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *GetPregnancyLevelOne200Response) GetLastReviewedOk() (*[]string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *GetPregnancyLevelOne200Response) SetLastReviewed(v []string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *GetPregnancyLevelOne200Response) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### SetLastReviewedNil

`func (o *GetPregnancyLevelOne200Response) SetLastReviewedNil(b bool)`

 SetLastReviewedNil sets the value for LastReviewed to be an explicit nil

### UnsetLastReviewed
`func (o *GetPregnancyLevelOne200Response) UnsetLastReviewed()`

UnsetLastReviewed ensures that no value is present for LastReviewed, not even an explicit nil
### GetHasPart

`func (o *GetPregnancyLevelOne200Response) GetHasPart() []PregnancyHealthTopicContent`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *GetPregnancyLevelOne200Response) GetHasPartOk() (*[]PregnancyHealthTopicContent, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *GetPregnancyLevelOne200Response) SetHasPart(v []PregnancyHealthTopicContent)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *GetPregnancyLevelOne200Response) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### GetBreadcrumb

`func (o *GetPregnancyLevelOne200Response) GetBreadcrumb() PregnancyBreadcrumb`

GetBreadcrumb returns the Breadcrumb field if non-nil, zero value otherwise.

### GetBreadcrumbOk

`func (o *GetPregnancyLevelOne200Response) GetBreadcrumbOk() (*PregnancyBreadcrumb, bool)`

GetBreadcrumbOk returns a tuple with the Breadcrumb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBreadcrumb

`func (o *GetPregnancyLevelOne200Response) SetBreadcrumb(v PregnancyBreadcrumb)`

SetBreadcrumb sets Breadcrumb field to given value.

### HasBreadcrumb

`func (o *GetPregnancyLevelOne200Response) HasBreadcrumb() bool`

HasBreadcrumb returns a boolean if a field has been set.

### GetRelatedLink

`func (o *GetPregnancyLevelOne200Response) GetRelatedLink() []PregnancyRelatedLink`

GetRelatedLink returns the RelatedLink field if non-nil, zero value otherwise.

### GetRelatedLinkOk

`func (o *GetPregnancyLevelOne200Response) GetRelatedLinkOk() (*[]PregnancyRelatedLink, bool)`

GetRelatedLinkOk returns a tuple with the RelatedLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelatedLink

`func (o *GetPregnancyLevelOne200Response) SetRelatedLink(v []PregnancyRelatedLink)`

SetRelatedLink sets RelatedLink field to given value.

### HasRelatedLink

`func (o *GetPregnancyLevelOne200Response) HasRelatedLink() bool`

HasRelatedLink returns a boolean if a field has been set.

### SetRelatedLinkNil

`func (o *GetPregnancyLevelOne200Response) SetRelatedLinkNil(b bool)`

 SetRelatedLinkNil sets the value for RelatedLink to be an explicit nil

### UnsetRelatedLink
`func (o *GetPregnancyLevelOne200Response) UnsetRelatedLink()`

UnsetRelatedLink ensures that no value is present for RelatedLink, not even an explicit nil
### GetHeadline

`func (o *GetPregnancyLevelOne200Response) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *GetPregnancyLevelOne200Response) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *GetPregnancyLevelOne200Response) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *GetPregnancyLevelOne200Response) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *GetPregnancyLevelOne200Response) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *GetPregnancyLevelOne200Response) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetContentSubTypes

`func (o *GetPregnancyLevelOne200Response) GetContentSubTypes() []string`

GetContentSubTypes returns the ContentSubTypes field if non-nil, zero value otherwise.

### GetContentSubTypesOk

`func (o *GetPregnancyLevelOne200Response) GetContentSubTypesOk() (*[]string, bool)`

GetContentSubTypesOk returns a tuple with the ContentSubTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentSubTypes

`func (o *GetPregnancyLevelOne200Response) SetContentSubTypes(v []string)`

SetContentSubTypes sets ContentSubTypes field to given value.

### HasContentSubTypes

`func (o *GetPregnancyLevelOne200Response) HasContentSubTypes() bool`

HasContentSubTypes returns a boolean if a field has been set.

### GetMainEntityOfPage

`func (o *GetPregnancyLevelOne200Response) GetMainEntityOfPage() []PregnancyContentElement`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *GetPregnancyLevelOne200Response) GetMainEntityOfPageOk() (*[]PregnancyContentElement, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *GetPregnancyLevelOne200Response) SetMainEntityOfPage(v []PregnancyContentElement)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *GetPregnancyLevelOne200Response) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetExpanderGroups

`func (o *GetPregnancyLevelOne200Response) GetExpanderGroups() []PregnancyExpanderGroup`

GetExpanderGroups returns the ExpanderGroups field if non-nil, zero value otherwise.

### GetExpanderGroupsOk

`func (o *GetPregnancyLevelOne200Response) GetExpanderGroupsOk() (*[]PregnancyExpanderGroup, bool)`

GetExpanderGroupsOk returns a tuple with the ExpanderGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpanderGroups

`func (o *GetPregnancyLevelOne200Response) SetExpanderGroups(v []PregnancyExpanderGroup)`

SetExpanderGroups sets ExpanderGroups field to given value.

### HasExpanderGroups

`func (o *GetPregnancyLevelOne200Response) HasExpanderGroups() bool`

HasExpanderGroups returns a boolean if a field has been set.

### SetExpanderGroupsNil

`func (o *GetPregnancyLevelOne200Response) SetExpanderGroupsNil(b bool)`

 SetExpanderGroupsNil sets the value for ExpanderGroups to be an explicit nil

### UnsetExpanderGroups
`func (o *GetPregnancyLevelOne200Response) UnsetExpanderGroups()`

UnsetExpanderGroups ensures that no value is present for ExpanderGroups, not even an explicit nil
### GetWebpage

`func (o *GetPregnancyLevelOne200Response) GetWebpage() string`

GetWebpage returns the Webpage field if non-nil, zero value otherwise.

### GetWebpageOk

`func (o *GetPregnancyLevelOne200Response) GetWebpageOk() (*string, bool)`

GetWebpageOk returns a tuple with the Webpage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebpage

`func (o *GetPregnancyLevelOne200Response) SetWebpage(v string)`

SetWebpage sets Webpage field to given value.

### HasWebpage

`func (o *GetPregnancyLevelOne200Response) HasWebpage() bool`

HasWebpage returns a boolean if a field has been set.

### SetWebpageNil

`func (o *GetPregnancyLevelOne200Response) SetWebpageNil(b bool)`

 SetWebpageNil sets the value for Webpage to be an explicit nil

### UnsetWebpage
`func (o *GetPregnancyLevelOne200Response) UnsetWebpage()`

UnsetWebpage ensures that no value is present for Webpage, not even an explicit nil
### GetId

`func (o *GetPregnancyLevelOne200Response) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetPregnancyLevelOne200Response) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetPregnancyLevelOne200Response) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *GetPregnancyLevelOne200Response) HasId() bool`

HasId returns a boolean if a field has been set.

### SetIdNil

`func (o *GetPregnancyLevelOne200Response) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *GetPregnancyLevelOne200Response) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetRouteMapping

`func (o *GetPregnancyLevelOne200Response) GetRouteMapping() string`

GetRouteMapping returns the RouteMapping field if non-nil, zero value otherwise.

### GetRouteMappingOk

`func (o *GetPregnancyLevelOne200Response) GetRouteMappingOk() (*string, bool)`

GetRouteMappingOk returns a tuple with the RouteMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteMapping

`func (o *GetPregnancyLevelOne200Response) SetRouteMapping(v string)`

SetRouteMapping sets RouteMapping field to given value.

### HasRouteMapping

`func (o *GetPregnancyLevelOne200Response) HasRouteMapping() bool`

HasRouteMapping returns a boolean if a field has been set.

### SetRouteMappingNil

`func (o *GetPregnancyLevelOne200Response) SetRouteMappingNil(b bool)`

 SetRouteMappingNil sets the value for RouteMapping to be an explicit nil

### UnsetRouteMapping
`func (o *GetPregnancyLevelOne200Response) UnsetRouteMapping()`

UnsetRouteMapping ensures that no value is present for RouteMapping, not even an explicit nil
### GetRedirect

`func (o *GetPregnancyLevelOne200Response) GetRedirect() string`

GetRedirect returns the Redirect field if non-nil, zero value otherwise.

### GetRedirectOk

`func (o *GetPregnancyLevelOne200Response) GetRedirectOk() (*string, bool)`

GetRedirectOk returns a tuple with the Redirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedirect

`func (o *GetPregnancyLevelOne200Response) SetRedirect(v string)`

SetRedirect sets Redirect field to given value.

### HasRedirect

`func (o *GetPregnancyLevelOne200Response) HasRedirect() bool`

HasRedirect returns a boolean if a field has been set.

### SetRedirectNil

`func (o *GetPregnancyLevelOne200Response) SetRedirectNil(b bool)`

 SetRedirectNil sets the value for Redirect to be an explicit nil

### UnsetRedirect
`func (o *GetPregnancyLevelOne200Response) UnsetRedirect()`

UnsetRedirect ensures that no value is present for Redirect, not even an explicit nil
### GetMessage

`func (o *GetPregnancyLevelOne200Response) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *GetPregnancyLevelOne200Response) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *GetPregnancyLevelOne200Response) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetIndexOfPregnancyRoutes

`func (o *GetPregnancyLevelOne200Response) GetIndexOfPregnancyRoutes() string`

GetIndexOfPregnancyRoutes returns the IndexOfPregnancyRoutes field if non-nil, zero value otherwise.

### GetIndexOfPregnancyRoutesOk

`func (o *GetPregnancyLevelOne200Response) GetIndexOfPregnancyRoutesOk() (*string, bool)`

GetIndexOfPregnancyRoutesOk returns a tuple with the IndexOfPregnancyRoutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndexOfPregnancyRoutes

`func (o *GetPregnancyLevelOne200Response) SetIndexOfPregnancyRoutes(v string)`

SetIndexOfPregnancyRoutes sets IndexOfPregnancyRoutes field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


