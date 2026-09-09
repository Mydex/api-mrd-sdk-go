# MentalHealthData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to **string** |  | [optional] 
**Type** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**CopyrightHolder** | Pointer to [**MentalHealthCopyrightHolder**](MentalHealthCopyrightHolder.md) |  | [optional] 
**License** | Pointer to **string** |  | [optional] 
**Author** | Pointer to [**MentalHealthAuthor**](MentalHealthAuthor.md) |  | [optional] 
**About** | Pointer to [**MentalHealthAbout**](MentalHealthAbout.md) |  | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Url** | Pointer to **NullableString** |  | [optional] 
**Genre** | Pointer to **[]string** |  | [optional] 
**Keywords** | Pointer to [**NullableLivewellAboutAlternateName**](LivewellAboutAlternateName.md) |  | [optional] 
**DateModified** | Pointer to **NullableTime** |  | [optional] 
**LastReviewed** | Pointer to **[]string** |  | [optional] 
**HasPart** | Pointer to [**[]MentalHealthHealthTopicContent**](MentalHealthHealthTopicContent.md) |  | [optional] 
**Breadcrumb** | Pointer to [**MentalHealthBreadcrumb**](MentalHealthBreadcrumb.md) |  | [optional] 
**RelatedLink** | Pointer to [**[]MentalHealthRelatedLink**](MentalHealthRelatedLink.md) |  | [optional] 
**Headline** | Pointer to **NullableString** |  | [optional] 
**ContentSubTypes** | Pointer to **[]string** |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]MentalHealthContentElementMainEntityOfPageInner**](MentalHealthContentElementMainEntityOfPageInner.md) |  | [optional] 
**ExpanderGroups** | Pointer to [**[]MentalHealthExpanderGroup**](MentalHealthExpanderGroup.md) |  | [optional] 
**Webpage** | Pointer to **NullableString** |  | [optional] 
**Id** | Pointer to **NullableInt32** |  | [optional] 
**RouteMapping** | Pointer to **NullableString** |  | [optional] 
**Redirect** | Pointer to **NullableString** |  | [optional] 

## Methods

### NewMentalHealthData

`func NewMentalHealthData() *MentalHealthData`

NewMentalHealthData instantiates a new MentalHealthData object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewMentalHealthDataWithDefaults

`func NewMentalHealthDataWithDefaults() *MentalHealthData`

NewMentalHealthDataWithDefaults instantiates a new MentalHealthData object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *MentalHealthData) GetContext() string`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *MentalHealthData) GetContextOk() (*string, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *MentalHealthData) SetContext(v string)`

SetContext sets Context field to given value.

### HasContext

`func (o *MentalHealthData) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetType

`func (o *MentalHealthData) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *MentalHealthData) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *MentalHealthData) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *MentalHealthData) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *MentalHealthData) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *MentalHealthData) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *MentalHealthData) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *MentalHealthData) HasName() bool`

HasName returns a boolean if a field has been set.

### GetCopyrightHolder

`func (o *MentalHealthData) GetCopyrightHolder() MentalHealthCopyrightHolder`

GetCopyrightHolder returns the CopyrightHolder field if non-nil, zero value otherwise.

### GetCopyrightHolderOk

`func (o *MentalHealthData) GetCopyrightHolderOk() (*MentalHealthCopyrightHolder, bool)`

GetCopyrightHolderOk returns a tuple with the CopyrightHolder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCopyrightHolder

`func (o *MentalHealthData) SetCopyrightHolder(v MentalHealthCopyrightHolder)`

SetCopyrightHolder sets CopyrightHolder field to given value.

### HasCopyrightHolder

`func (o *MentalHealthData) HasCopyrightHolder() bool`

HasCopyrightHolder returns a boolean if a field has been set.

### GetLicense

`func (o *MentalHealthData) GetLicense() string`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *MentalHealthData) GetLicenseOk() (*string, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *MentalHealthData) SetLicense(v string)`

SetLicense sets License field to given value.

### HasLicense

`func (o *MentalHealthData) HasLicense() bool`

HasLicense returns a boolean if a field has been set.

### GetAuthor

`func (o *MentalHealthData) GetAuthor() MentalHealthAuthor`

GetAuthor returns the Author field if non-nil, zero value otherwise.

### GetAuthorOk

`func (o *MentalHealthData) GetAuthorOk() (*MentalHealthAuthor, bool)`

GetAuthorOk returns a tuple with the Author field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthor

`func (o *MentalHealthData) SetAuthor(v MentalHealthAuthor)`

SetAuthor sets Author field to given value.

### HasAuthor

`func (o *MentalHealthData) HasAuthor() bool`

HasAuthor returns a boolean if a field has been set.

### GetAbout

`func (o *MentalHealthData) GetAbout() MentalHealthAbout`

GetAbout returns the About field if non-nil, zero value otherwise.

### GetAboutOk

`func (o *MentalHealthData) GetAboutOk() (*MentalHealthAbout, bool)`

GetAboutOk returns a tuple with the About field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAbout

`func (o *MentalHealthData) SetAbout(v MentalHealthAbout)`

SetAbout sets About field to given value.

### HasAbout

`func (o *MentalHealthData) HasAbout() bool`

HasAbout returns a boolean if a field has been set.

### GetDescription

`func (o *MentalHealthData) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *MentalHealthData) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *MentalHealthData) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *MentalHealthData) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *MentalHealthData) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *MentalHealthData) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *MentalHealthData) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *MentalHealthData) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *MentalHealthData) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *MentalHealthData) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *MentalHealthData) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *MentalHealthData) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetGenre

`func (o *MentalHealthData) GetGenre() []string`

GetGenre returns the Genre field if non-nil, zero value otherwise.

### GetGenreOk

`func (o *MentalHealthData) GetGenreOk() (*[]string, bool)`

GetGenreOk returns a tuple with the Genre field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGenre

`func (o *MentalHealthData) SetGenre(v []string)`

SetGenre sets Genre field to given value.

### HasGenre

`func (o *MentalHealthData) HasGenre() bool`

HasGenre returns a boolean if a field has been set.

### GetKeywords

`func (o *MentalHealthData) GetKeywords() LivewellAboutAlternateName`

GetKeywords returns the Keywords field if non-nil, zero value otherwise.

### GetKeywordsOk

`func (o *MentalHealthData) GetKeywordsOk() (*LivewellAboutAlternateName, bool)`

GetKeywordsOk returns a tuple with the Keywords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeywords

`func (o *MentalHealthData) SetKeywords(v LivewellAboutAlternateName)`

SetKeywords sets Keywords field to given value.

### HasKeywords

`func (o *MentalHealthData) HasKeywords() bool`

HasKeywords returns a boolean if a field has been set.

### SetKeywordsNil

`func (o *MentalHealthData) SetKeywordsNil(b bool)`

 SetKeywordsNil sets the value for Keywords to be an explicit nil

### UnsetKeywords
`func (o *MentalHealthData) UnsetKeywords()`

UnsetKeywords ensures that no value is present for Keywords, not even an explicit nil
### GetDateModified

`func (o *MentalHealthData) GetDateModified() time.Time`

GetDateModified returns the DateModified field if non-nil, zero value otherwise.

### GetDateModifiedOk

`func (o *MentalHealthData) GetDateModifiedOk() (*time.Time, bool)`

GetDateModifiedOk returns a tuple with the DateModified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateModified

`func (o *MentalHealthData) SetDateModified(v time.Time)`

SetDateModified sets DateModified field to given value.

### HasDateModified

`func (o *MentalHealthData) HasDateModified() bool`

HasDateModified returns a boolean if a field has been set.

### SetDateModifiedNil

`func (o *MentalHealthData) SetDateModifiedNil(b bool)`

 SetDateModifiedNil sets the value for DateModified to be an explicit nil

### UnsetDateModified
`func (o *MentalHealthData) UnsetDateModified()`

UnsetDateModified ensures that no value is present for DateModified, not even an explicit nil
### GetLastReviewed

`func (o *MentalHealthData) GetLastReviewed() []string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *MentalHealthData) GetLastReviewedOk() (*[]string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *MentalHealthData) SetLastReviewed(v []string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *MentalHealthData) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### SetLastReviewedNil

`func (o *MentalHealthData) SetLastReviewedNil(b bool)`

 SetLastReviewedNil sets the value for LastReviewed to be an explicit nil

### UnsetLastReviewed
`func (o *MentalHealthData) UnsetLastReviewed()`

UnsetLastReviewed ensures that no value is present for LastReviewed, not even an explicit nil
### GetHasPart

`func (o *MentalHealthData) GetHasPart() []MentalHealthHealthTopicContent`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *MentalHealthData) GetHasPartOk() (*[]MentalHealthHealthTopicContent, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *MentalHealthData) SetHasPart(v []MentalHealthHealthTopicContent)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *MentalHealthData) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### GetBreadcrumb

`func (o *MentalHealthData) GetBreadcrumb() MentalHealthBreadcrumb`

GetBreadcrumb returns the Breadcrumb field if non-nil, zero value otherwise.

### GetBreadcrumbOk

`func (o *MentalHealthData) GetBreadcrumbOk() (*MentalHealthBreadcrumb, bool)`

GetBreadcrumbOk returns a tuple with the Breadcrumb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBreadcrumb

`func (o *MentalHealthData) SetBreadcrumb(v MentalHealthBreadcrumb)`

SetBreadcrumb sets Breadcrumb field to given value.

### HasBreadcrumb

`func (o *MentalHealthData) HasBreadcrumb() bool`

HasBreadcrumb returns a boolean if a field has been set.

### GetRelatedLink

`func (o *MentalHealthData) GetRelatedLink() []MentalHealthRelatedLink`

GetRelatedLink returns the RelatedLink field if non-nil, zero value otherwise.

### GetRelatedLinkOk

`func (o *MentalHealthData) GetRelatedLinkOk() (*[]MentalHealthRelatedLink, bool)`

GetRelatedLinkOk returns a tuple with the RelatedLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelatedLink

`func (o *MentalHealthData) SetRelatedLink(v []MentalHealthRelatedLink)`

SetRelatedLink sets RelatedLink field to given value.

### HasRelatedLink

`func (o *MentalHealthData) HasRelatedLink() bool`

HasRelatedLink returns a boolean if a field has been set.

### SetRelatedLinkNil

`func (o *MentalHealthData) SetRelatedLinkNil(b bool)`

 SetRelatedLinkNil sets the value for RelatedLink to be an explicit nil

### UnsetRelatedLink
`func (o *MentalHealthData) UnsetRelatedLink()`

UnsetRelatedLink ensures that no value is present for RelatedLink, not even an explicit nil
### GetHeadline

`func (o *MentalHealthData) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *MentalHealthData) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *MentalHealthData) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *MentalHealthData) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *MentalHealthData) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *MentalHealthData) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetContentSubTypes

`func (o *MentalHealthData) GetContentSubTypes() []string`

GetContentSubTypes returns the ContentSubTypes field if non-nil, zero value otherwise.

### GetContentSubTypesOk

`func (o *MentalHealthData) GetContentSubTypesOk() (*[]string, bool)`

GetContentSubTypesOk returns a tuple with the ContentSubTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentSubTypes

`func (o *MentalHealthData) SetContentSubTypes(v []string)`

SetContentSubTypes sets ContentSubTypes field to given value.

### HasContentSubTypes

`func (o *MentalHealthData) HasContentSubTypes() bool`

HasContentSubTypes returns a boolean if a field has been set.

### GetMainEntityOfPage

`func (o *MentalHealthData) GetMainEntityOfPage() []MentalHealthContentElementMainEntityOfPageInner`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *MentalHealthData) GetMainEntityOfPageOk() (*[]MentalHealthContentElementMainEntityOfPageInner, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *MentalHealthData) SetMainEntityOfPage(v []MentalHealthContentElementMainEntityOfPageInner)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *MentalHealthData) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetExpanderGroups

`func (o *MentalHealthData) GetExpanderGroups() []MentalHealthExpanderGroup`

GetExpanderGroups returns the ExpanderGroups field if non-nil, zero value otherwise.

### GetExpanderGroupsOk

`func (o *MentalHealthData) GetExpanderGroupsOk() (*[]MentalHealthExpanderGroup, bool)`

GetExpanderGroupsOk returns a tuple with the ExpanderGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpanderGroups

`func (o *MentalHealthData) SetExpanderGroups(v []MentalHealthExpanderGroup)`

SetExpanderGroups sets ExpanderGroups field to given value.

### HasExpanderGroups

`func (o *MentalHealthData) HasExpanderGroups() bool`

HasExpanderGroups returns a boolean if a field has been set.

### SetExpanderGroupsNil

`func (o *MentalHealthData) SetExpanderGroupsNil(b bool)`

 SetExpanderGroupsNil sets the value for ExpanderGroups to be an explicit nil

### UnsetExpanderGroups
`func (o *MentalHealthData) UnsetExpanderGroups()`

UnsetExpanderGroups ensures that no value is present for ExpanderGroups, not even an explicit nil
### GetWebpage

`func (o *MentalHealthData) GetWebpage() string`

GetWebpage returns the Webpage field if non-nil, zero value otherwise.

### GetWebpageOk

`func (o *MentalHealthData) GetWebpageOk() (*string, bool)`

GetWebpageOk returns a tuple with the Webpage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebpage

`func (o *MentalHealthData) SetWebpage(v string)`

SetWebpage sets Webpage field to given value.

### HasWebpage

`func (o *MentalHealthData) HasWebpage() bool`

HasWebpage returns a boolean if a field has been set.

### SetWebpageNil

`func (o *MentalHealthData) SetWebpageNil(b bool)`

 SetWebpageNil sets the value for Webpage to be an explicit nil

### UnsetWebpage
`func (o *MentalHealthData) UnsetWebpage()`

UnsetWebpage ensures that no value is present for Webpage, not even an explicit nil
### GetId

`func (o *MentalHealthData) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *MentalHealthData) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *MentalHealthData) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *MentalHealthData) HasId() bool`

HasId returns a boolean if a field has been set.

### SetIdNil

`func (o *MentalHealthData) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *MentalHealthData) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetRouteMapping

`func (o *MentalHealthData) GetRouteMapping() string`

GetRouteMapping returns the RouteMapping field if non-nil, zero value otherwise.

### GetRouteMappingOk

`func (o *MentalHealthData) GetRouteMappingOk() (*string, bool)`

GetRouteMappingOk returns a tuple with the RouteMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteMapping

`func (o *MentalHealthData) SetRouteMapping(v string)`

SetRouteMapping sets RouteMapping field to given value.

### HasRouteMapping

`func (o *MentalHealthData) HasRouteMapping() bool`

HasRouteMapping returns a boolean if a field has been set.

### SetRouteMappingNil

`func (o *MentalHealthData) SetRouteMappingNil(b bool)`

 SetRouteMappingNil sets the value for RouteMapping to be an explicit nil

### UnsetRouteMapping
`func (o *MentalHealthData) UnsetRouteMapping()`

UnsetRouteMapping ensures that no value is present for RouteMapping, not even an explicit nil
### GetRedirect

`func (o *MentalHealthData) GetRedirect() string`

GetRedirect returns the Redirect field if non-nil, zero value otherwise.

### GetRedirectOk

`func (o *MentalHealthData) GetRedirectOk() (*string, bool)`

GetRedirectOk returns a tuple with the Redirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedirect

`func (o *MentalHealthData) SetRedirect(v string)`

SetRedirect sets Redirect field to given value.

### HasRedirect

`func (o *MentalHealthData) HasRedirect() bool`

HasRedirect returns a boolean if a field has been set.

### SetRedirectNil

`func (o *MentalHealthData) SetRedirectNil(b bool)`

 SetRedirectNil sets the value for Redirect to be an explicit nil

### UnsetRedirect
`func (o *MentalHealthData) UnsetRedirect()`

UnsetRedirect ensures that no value is present for Redirect, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


