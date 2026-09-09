# GetLivewellLevelOne200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to **string** |  | [optional] 
**Type** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**CopyrightHolder** | Pointer to [**LivewellCopyrightHolder**](LivewellCopyrightHolder.md) |  | [optional] 
**License** | Pointer to **string** |  | [optional] 
**Author** | Pointer to [**LivewellAuthor**](LivewellAuthor.md) |  | [optional] 
**About** | Pointer to [**LivewellAbout**](LivewellAbout.md) |  | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Url** | Pointer to **NullableString** |  | [optional] 
**Genre** | Pointer to **[]string** |  | [optional] 
**Keywords** | Pointer to [**NullableLivewellAboutAlternateName**](LivewellAboutAlternateName.md) |  | [optional] 
**DateModified** | Pointer to **NullableTime** |  | [optional] 
**LastReviewed** | Pointer to **[]string** |  | [optional] 
**HasPart** | Pointer to [**[]LivewellDataHasPartInner**](LivewellDataHasPartInner.md) |  | [optional] 
**Breadcrumb** | Pointer to [**LivewellBreadcrumb**](LivewellBreadcrumb.md) |  | [optional] 
**RelatedLink** | Pointer to [**[]LivewellRelatedLink**](LivewellRelatedLink.md) |  | [optional] 
**Headline** | Pointer to **NullableString** |  | [optional] 
**ContentSubTypes** | Pointer to **[]string** |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]LivewellContentElementMainEntityInner**](LivewellContentElementMainEntityInner.md) |  | [optional] 
**ExpanderGroups** | Pointer to [**[]LivewellExpanderGroup**](LivewellExpanderGroup.md) |  | [optional] 
**Webpage** | Pointer to **NullableString** |  | [optional] 
**Id** | Pointer to **NullableInt32** |  | [optional] 
**RouteMapping** | Pointer to **NullableString** |  | [optional] 
**Redirect** | Pointer to **NullableString** |  | [optional] 
**Message** | **string** |  | 
**IndexOfLiveWellRoutes** | **string** |  | 

## Methods

### NewGetLivewellLevelOne200Response

`func NewGetLivewellLevelOne200Response(message string, indexOfLiveWellRoutes string, ) *GetLivewellLevelOne200Response`

NewGetLivewellLevelOne200Response instantiates a new GetLivewellLevelOne200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetLivewellLevelOne200ResponseWithDefaults

`func NewGetLivewellLevelOne200ResponseWithDefaults() *GetLivewellLevelOne200Response`

NewGetLivewellLevelOne200ResponseWithDefaults instantiates a new GetLivewellLevelOne200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *GetLivewellLevelOne200Response) GetContext() string`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *GetLivewellLevelOne200Response) GetContextOk() (*string, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *GetLivewellLevelOne200Response) SetContext(v string)`

SetContext sets Context field to given value.

### HasContext

`func (o *GetLivewellLevelOne200Response) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetType

`func (o *GetLivewellLevelOne200Response) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *GetLivewellLevelOne200Response) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *GetLivewellLevelOne200Response) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *GetLivewellLevelOne200Response) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *GetLivewellLevelOne200Response) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetLivewellLevelOne200Response) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetLivewellLevelOne200Response) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetLivewellLevelOne200Response) HasName() bool`

HasName returns a boolean if a field has been set.

### GetCopyrightHolder

`func (o *GetLivewellLevelOne200Response) GetCopyrightHolder() LivewellCopyrightHolder`

GetCopyrightHolder returns the CopyrightHolder field if non-nil, zero value otherwise.

### GetCopyrightHolderOk

`func (o *GetLivewellLevelOne200Response) GetCopyrightHolderOk() (*LivewellCopyrightHolder, bool)`

GetCopyrightHolderOk returns a tuple with the CopyrightHolder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCopyrightHolder

`func (o *GetLivewellLevelOne200Response) SetCopyrightHolder(v LivewellCopyrightHolder)`

SetCopyrightHolder sets CopyrightHolder field to given value.

### HasCopyrightHolder

`func (o *GetLivewellLevelOne200Response) HasCopyrightHolder() bool`

HasCopyrightHolder returns a boolean if a field has been set.

### GetLicense

`func (o *GetLivewellLevelOne200Response) GetLicense() string`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *GetLivewellLevelOne200Response) GetLicenseOk() (*string, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *GetLivewellLevelOne200Response) SetLicense(v string)`

SetLicense sets License field to given value.

### HasLicense

`func (o *GetLivewellLevelOne200Response) HasLicense() bool`

HasLicense returns a boolean if a field has been set.

### GetAuthor

`func (o *GetLivewellLevelOne200Response) GetAuthor() LivewellAuthor`

GetAuthor returns the Author field if non-nil, zero value otherwise.

### GetAuthorOk

`func (o *GetLivewellLevelOne200Response) GetAuthorOk() (*LivewellAuthor, bool)`

GetAuthorOk returns a tuple with the Author field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthor

`func (o *GetLivewellLevelOne200Response) SetAuthor(v LivewellAuthor)`

SetAuthor sets Author field to given value.

### HasAuthor

`func (o *GetLivewellLevelOne200Response) HasAuthor() bool`

HasAuthor returns a boolean if a field has been set.

### GetAbout

`func (o *GetLivewellLevelOne200Response) GetAbout() LivewellAbout`

GetAbout returns the About field if non-nil, zero value otherwise.

### GetAboutOk

`func (o *GetLivewellLevelOne200Response) GetAboutOk() (*LivewellAbout, bool)`

GetAboutOk returns a tuple with the About field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAbout

`func (o *GetLivewellLevelOne200Response) SetAbout(v LivewellAbout)`

SetAbout sets About field to given value.

### HasAbout

`func (o *GetLivewellLevelOne200Response) HasAbout() bool`

HasAbout returns a boolean if a field has been set.

### GetDescription

`func (o *GetLivewellLevelOne200Response) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *GetLivewellLevelOne200Response) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *GetLivewellLevelOne200Response) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *GetLivewellLevelOne200Response) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *GetLivewellLevelOne200Response) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *GetLivewellLevelOne200Response) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *GetLivewellLevelOne200Response) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *GetLivewellLevelOne200Response) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *GetLivewellLevelOne200Response) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *GetLivewellLevelOne200Response) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *GetLivewellLevelOne200Response) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *GetLivewellLevelOne200Response) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetGenre

`func (o *GetLivewellLevelOne200Response) GetGenre() []string`

GetGenre returns the Genre field if non-nil, zero value otherwise.

### GetGenreOk

`func (o *GetLivewellLevelOne200Response) GetGenreOk() (*[]string, bool)`

GetGenreOk returns a tuple with the Genre field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGenre

`func (o *GetLivewellLevelOne200Response) SetGenre(v []string)`

SetGenre sets Genre field to given value.

### HasGenre

`func (o *GetLivewellLevelOne200Response) HasGenre() bool`

HasGenre returns a boolean if a field has been set.

### GetKeywords

`func (o *GetLivewellLevelOne200Response) GetKeywords() LivewellAboutAlternateName`

GetKeywords returns the Keywords field if non-nil, zero value otherwise.

### GetKeywordsOk

`func (o *GetLivewellLevelOne200Response) GetKeywordsOk() (*LivewellAboutAlternateName, bool)`

GetKeywordsOk returns a tuple with the Keywords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeywords

`func (o *GetLivewellLevelOne200Response) SetKeywords(v LivewellAboutAlternateName)`

SetKeywords sets Keywords field to given value.

### HasKeywords

`func (o *GetLivewellLevelOne200Response) HasKeywords() bool`

HasKeywords returns a boolean if a field has been set.

### SetKeywordsNil

`func (o *GetLivewellLevelOne200Response) SetKeywordsNil(b bool)`

 SetKeywordsNil sets the value for Keywords to be an explicit nil

### UnsetKeywords
`func (o *GetLivewellLevelOne200Response) UnsetKeywords()`

UnsetKeywords ensures that no value is present for Keywords, not even an explicit nil
### GetDateModified

`func (o *GetLivewellLevelOne200Response) GetDateModified() time.Time`

GetDateModified returns the DateModified field if non-nil, zero value otherwise.

### GetDateModifiedOk

`func (o *GetLivewellLevelOne200Response) GetDateModifiedOk() (*time.Time, bool)`

GetDateModifiedOk returns a tuple with the DateModified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateModified

`func (o *GetLivewellLevelOne200Response) SetDateModified(v time.Time)`

SetDateModified sets DateModified field to given value.

### HasDateModified

`func (o *GetLivewellLevelOne200Response) HasDateModified() bool`

HasDateModified returns a boolean if a field has been set.

### SetDateModifiedNil

`func (o *GetLivewellLevelOne200Response) SetDateModifiedNil(b bool)`

 SetDateModifiedNil sets the value for DateModified to be an explicit nil

### UnsetDateModified
`func (o *GetLivewellLevelOne200Response) UnsetDateModified()`

UnsetDateModified ensures that no value is present for DateModified, not even an explicit nil
### GetLastReviewed

`func (o *GetLivewellLevelOne200Response) GetLastReviewed() []string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *GetLivewellLevelOne200Response) GetLastReviewedOk() (*[]string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *GetLivewellLevelOne200Response) SetLastReviewed(v []string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *GetLivewellLevelOne200Response) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### SetLastReviewedNil

`func (o *GetLivewellLevelOne200Response) SetLastReviewedNil(b bool)`

 SetLastReviewedNil sets the value for LastReviewed to be an explicit nil

### UnsetLastReviewed
`func (o *GetLivewellLevelOne200Response) UnsetLastReviewed()`

UnsetLastReviewed ensures that no value is present for LastReviewed, not even an explicit nil
### GetHasPart

`func (o *GetLivewellLevelOne200Response) GetHasPart() []LivewellDataHasPartInner`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *GetLivewellLevelOne200Response) GetHasPartOk() (*[]LivewellDataHasPartInner, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *GetLivewellLevelOne200Response) SetHasPart(v []LivewellDataHasPartInner)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *GetLivewellLevelOne200Response) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### GetBreadcrumb

`func (o *GetLivewellLevelOne200Response) GetBreadcrumb() LivewellBreadcrumb`

GetBreadcrumb returns the Breadcrumb field if non-nil, zero value otherwise.

### GetBreadcrumbOk

`func (o *GetLivewellLevelOne200Response) GetBreadcrumbOk() (*LivewellBreadcrumb, bool)`

GetBreadcrumbOk returns a tuple with the Breadcrumb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBreadcrumb

`func (o *GetLivewellLevelOne200Response) SetBreadcrumb(v LivewellBreadcrumb)`

SetBreadcrumb sets Breadcrumb field to given value.

### HasBreadcrumb

`func (o *GetLivewellLevelOne200Response) HasBreadcrumb() bool`

HasBreadcrumb returns a boolean if a field has been set.

### GetRelatedLink

`func (o *GetLivewellLevelOne200Response) GetRelatedLink() []LivewellRelatedLink`

GetRelatedLink returns the RelatedLink field if non-nil, zero value otherwise.

### GetRelatedLinkOk

`func (o *GetLivewellLevelOne200Response) GetRelatedLinkOk() (*[]LivewellRelatedLink, bool)`

GetRelatedLinkOk returns a tuple with the RelatedLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelatedLink

`func (o *GetLivewellLevelOne200Response) SetRelatedLink(v []LivewellRelatedLink)`

SetRelatedLink sets RelatedLink field to given value.

### HasRelatedLink

`func (o *GetLivewellLevelOne200Response) HasRelatedLink() bool`

HasRelatedLink returns a boolean if a field has been set.

### SetRelatedLinkNil

`func (o *GetLivewellLevelOne200Response) SetRelatedLinkNil(b bool)`

 SetRelatedLinkNil sets the value for RelatedLink to be an explicit nil

### UnsetRelatedLink
`func (o *GetLivewellLevelOne200Response) UnsetRelatedLink()`

UnsetRelatedLink ensures that no value is present for RelatedLink, not even an explicit nil
### GetHeadline

`func (o *GetLivewellLevelOne200Response) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *GetLivewellLevelOne200Response) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *GetLivewellLevelOne200Response) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *GetLivewellLevelOne200Response) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *GetLivewellLevelOne200Response) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *GetLivewellLevelOne200Response) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetContentSubTypes

`func (o *GetLivewellLevelOne200Response) GetContentSubTypes() []string`

GetContentSubTypes returns the ContentSubTypes field if non-nil, zero value otherwise.

### GetContentSubTypesOk

`func (o *GetLivewellLevelOne200Response) GetContentSubTypesOk() (*[]string, bool)`

GetContentSubTypesOk returns a tuple with the ContentSubTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentSubTypes

`func (o *GetLivewellLevelOne200Response) SetContentSubTypes(v []string)`

SetContentSubTypes sets ContentSubTypes field to given value.

### HasContentSubTypes

`func (o *GetLivewellLevelOne200Response) HasContentSubTypes() bool`

HasContentSubTypes returns a boolean if a field has been set.

### GetMainEntityOfPage

`func (o *GetLivewellLevelOne200Response) GetMainEntityOfPage() []LivewellContentElementMainEntityInner`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *GetLivewellLevelOne200Response) GetMainEntityOfPageOk() (*[]LivewellContentElementMainEntityInner, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *GetLivewellLevelOne200Response) SetMainEntityOfPage(v []LivewellContentElementMainEntityInner)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *GetLivewellLevelOne200Response) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetExpanderGroups

`func (o *GetLivewellLevelOne200Response) GetExpanderGroups() []LivewellExpanderGroup`

GetExpanderGroups returns the ExpanderGroups field if non-nil, zero value otherwise.

### GetExpanderGroupsOk

`func (o *GetLivewellLevelOne200Response) GetExpanderGroupsOk() (*[]LivewellExpanderGroup, bool)`

GetExpanderGroupsOk returns a tuple with the ExpanderGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpanderGroups

`func (o *GetLivewellLevelOne200Response) SetExpanderGroups(v []LivewellExpanderGroup)`

SetExpanderGroups sets ExpanderGroups field to given value.

### HasExpanderGroups

`func (o *GetLivewellLevelOne200Response) HasExpanderGroups() bool`

HasExpanderGroups returns a boolean if a field has been set.

### SetExpanderGroupsNil

`func (o *GetLivewellLevelOne200Response) SetExpanderGroupsNil(b bool)`

 SetExpanderGroupsNil sets the value for ExpanderGroups to be an explicit nil

### UnsetExpanderGroups
`func (o *GetLivewellLevelOne200Response) UnsetExpanderGroups()`

UnsetExpanderGroups ensures that no value is present for ExpanderGroups, not even an explicit nil
### GetWebpage

`func (o *GetLivewellLevelOne200Response) GetWebpage() string`

GetWebpage returns the Webpage field if non-nil, zero value otherwise.

### GetWebpageOk

`func (o *GetLivewellLevelOne200Response) GetWebpageOk() (*string, bool)`

GetWebpageOk returns a tuple with the Webpage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebpage

`func (o *GetLivewellLevelOne200Response) SetWebpage(v string)`

SetWebpage sets Webpage field to given value.

### HasWebpage

`func (o *GetLivewellLevelOne200Response) HasWebpage() bool`

HasWebpage returns a boolean if a field has been set.

### SetWebpageNil

`func (o *GetLivewellLevelOne200Response) SetWebpageNil(b bool)`

 SetWebpageNil sets the value for Webpage to be an explicit nil

### UnsetWebpage
`func (o *GetLivewellLevelOne200Response) UnsetWebpage()`

UnsetWebpage ensures that no value is present for Webpage, not even an explicit nil
### GetId

`func (o *GetLivewellLevelOne200Response) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetLivewellLevelOne200Response) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetLivewellLevelOne200Response) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *GetLivewellLevelOne200Response) HasId() bool`

HasId returns a boolean if a field has been set.

### SetIdNil

`func (o *GetLivewellLevelOne200Response) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *GetLivewellLevelOne200Response) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetRouteMapping

`func (o *GetLivewellLevelOne200Response) GetRouteMapping() string`

GetRouteMapping returns the RouteMapping field if non-nil, zero value otherwise.

### GetRouteMappingOk

`func (o *GetLivewellLevelOne200Response) GetRouteMappingOk() (*string, bool)`

GetRouteMappingOk returns a tuple with the RouteMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteMapping

`func (o *GetLivewellLevelOne200Response) SetRouteMapping(v string)`

SetRouteMapping sets RouteMapping field to given value.

### HasRouteMapping

`func (o *GetLivewellLevelOne200Response) HasRouteMapping() bool`

HasRouteMapping returns a boolean if a field has been set.

### SetRouteMappingNil

`func (o *GetLivewellLevelOne200Response) SetRouteMappingNil(b bool)`

 SetRouteMappingNil sets the value for RouteMapping to be an explicit nil

### UnsetRouteMapping
`func (o *GetLivewellLevelOne200Response) UnsetRouteMapping()`

UnsetRouteMapping ensures that no value is present for RouteMapping, not even an explicit nil
### GetRedirect

`func (o *GetLivewellLevelOne200Response) GetRedirect() string`

GetRedirect returns the Redirect field if non-nil, zero value otherwise.

### GetRedirectOk

`func (o *GetLivewellLevelOne200Response) GetRedirectOk() (*string, bool)`

GetRedirectOk returns a tuple with the Redirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedirect

`func (o *GetLivewellLevelOne200Response) SetRedirect(v string)`

SetRedirect sets Redirect field to given value.

### HasRedirect

`func (o *GetLivewellLevelOne200Response) HasRedirect() bool`

HasRedirect returns a boolean if a field has been set.

### SetRedirectNil

`func (o *GetLivewellLevelOne200Response) SetRedirectNil(b bool)`

 SetRedirectNil sets the value for Redirect to be an explicit nil

### UnsetRedirect
`func (o *GetLivewellLevelOne200Response) UnsetRedirect()`

UnsetRedirect ensures that no value is present for Redirect, not even an explicit nil
### GetMessage

`func (o *GetLivewellLevelOne200Response) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *GetLivewellLevelOne200Response) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *GetLivewellLevelOne200Response) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetIndexOfLiveWellRoutes

`func (o *GetLivewellLevelOne200Response) GetIndexOfLiveWellRoutes() string`

GetIndexOfLiveWellRoutes returns the IndexOfLiveWellRoutes field if non-nil, zero value otherwise.

### GetIndexOfLiveWellRoutesOk

`func (o *GetLivewellLevelOne200Response) GetIndexOfLiveWellRoutesOk() (*string, bool)`

GetIndexOfLiveWellRoutesOk returns a tuple with the IndexOfLiveWellRoutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndexOfLiveWellRoutes

`func (o *GetLivewellLevelOne200Response) SetIndexOfLiveWellRoutes(v string)`

SetIndexOfLiveWellRoutes sets IndexOfLiveWellRoutes field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


