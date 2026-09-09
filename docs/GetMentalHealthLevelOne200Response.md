# GetMentalHealthLevelOne200Response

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
**Message** | **string** |  | 
**IndexOfMentalHealthRoutes** | **string** |  | 

## Methods

### NewGetMentalHealthLevelOne200Response

`func NewGetMentalHealthLevelOne200Response(message string, indexOfMentalHealthRoutes string, ) *GetMentalHealthLevelOne200Response`

NewGetMentalHealthLevelOne200Response instantiates a new GetMentalHealthLevelOne200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetMentalHealthLevelOne200ResponseWithDefaults

`func NewGetMentalHealthLevelOne200ResponseWithDefaults() *GetMentalHealthLevelOne200Response`

NewGetMentalHealthLevelOne200ResponseWithDefaults instantiates a new GetMentalHealthLevelOne200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *GetMentalHealthLevelOne200Response) GetContext() string`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *GetMentalHealthLevelOne200Response) GetContextOk() (*string, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *GetMentalHealthLevelOne200Response) SetContext(v string)`

SetContext sets Context field to given value.

### HasContext

`func (o *GetMentalHealthLevelOne200Response) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetType

`func (o *GetMentalHealthLevelOne200Response) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *GetMentalHealthLevelOne200Response) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *GetMentalHealthLevelOne200Response) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *GetMentalHealthLevelOne200Response) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *GetMentalHealthLevelOne200Response) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetMentalHealthLevelOne200Response) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetMentalHealthLevelOne200Response) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetMentalHealthLevelOne200Response) HasName() bool`

HasName returns a boolean if a field has been set.

### GetCopyrightHolder

`func (o *GetMentalHealthLevelOne200Response) GetCopyrightHolder() MentalHealthCopyrightHolder`

GetCopyrightHolder returns the CopyrightHolder field if non-nil, zero value otherwise.

### GetCopyrightHolderOk

`func (o *GetMentalHealthLevelOne200Response) GetCopyrightHolderOk() (*MentalHealthCopyrightHolder, bool)`

GetCopyrightHolderOk returns a tuple with the CopyrightHolder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCopyrightHolder

`func (o *GetMentalHealthLevelOne200Response) SetCopyrightHolder(v MentalHealthCopyrightHolder)`

SetCopyrightHolder sets CopyrightHolder field to given value.

### HasCopyrightHolder

`func (o *GetMentalHealthLevelOne200Response) HasCopyrightHolder() bool`

HasCopyrightHolder returns a boolean if a field has been set.

### GetLicense

`func (o *GetMentalHealthLevelOne200Response) GetLicense() string`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *GetMentalHealthLevelOne200Response) GetLicenseOk() (*string, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *GetMentalHealthLevelOne200Response) SetLicense(v string)`

SetLicense sets License field to given value.

### HasLicense

`func (o *GetMentalHealthLevelOne200Response) HasLicense() bool`

HasLicense returns a boolean if a field has been set.

### GetAuthor

`func (o *GetMentalHealthLevelOne200Response) GetAuthor() MentalHealthAuthor`

GetAuthor returns the Author field if non-nil, zero value otherwise.

### GetAuthorOk

`func (o *GetMentalHealthLevelOne200Response) GetAuthorOk() (*MentalHealthAuthor, bool)`

GetAuthorOk returns a tuple with the Author field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthor

`func (o *GetMentalHealthLevelOne200Response) SetAuthor(v MentalHealthAuthor)`

SetAuthor sets Author field to given value.

### HasAuthor

`func (o *GetMentalHealthLevelOne200Response) HasAuthor() bool`

HasAuthor returns a boolean if a field has been set.

### GetAbout

`func (o *GetMentalHealthLevelOne200Response) GetAbout() MentalHealthAbout`

GetAbout returns the About field if non-nil, zero value otherwise.

### GetAboutOk

`func (o *GetMentalHealthLevelOne200Response) GetAboutOk() (*MentalHealthAbout, bool)`

GetAboutOk returns a tuple with the About field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAbout

`func (o *GetMentalHealthLevelOne200Response) SetAbout(v MentalHealthAbout)`

SetAbout sets About field to given value.

### HasAbout

`func (o *GetMentalHealthLevelOne200Response) HasAbout() bool`

HasAbout returns a boolean if a field has been set.

### GetDescription

`func (o *GetMentalHealthLevelOne200Response) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *GetMentalHealthLevelOne200Response) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *GetMentalHealthLevelOne200Response) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *GetMentalHealthLevelOne200Response) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *GetMentalHealthLevelOne200Response) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *GetMentalHealthLevelOne200Response) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *GetMentalHealthLevelOne200Response) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *GetMentalHealthLevelOne200Response) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *GetMentalHealthLevelOne200Response) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *GetMentalHealthLevelOne200Response) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *GetMentalHealthLevelOne200Response) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *GetMentalHealthLevelOne200Response) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetGenre

`func (o *GetMentalHealthLevelOne200Response) GetGenre() []string`

GetGenre returns the Genre field if non-nil, zero value otherwise.

### GetGenreOk

`func (o *GetMentalHealthLevelOne200Response) GetGenreOk() (*[]string, bool)`

GetGenreOk returns a tuple with the Genre field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGenre

`func (o *GetMentalHealthLevelOne200Response) SetGenre(v []string)`

SetGenre sets Genre field to given value.

### HasGenre

`func (o *GetMentalHealthLevelOne200Response) HasGenre() bool`

HasGenre returns a boolean if a field has been set.

### GetKeywords

`func (o *GetMentalHealthLevelOne200Response) GetKeywords() LivewellAboutAlternateName`

GetKeywords returns the Keywords field if non-nil, zero value otherwise.

### GetKeywordsOk

`func (o *GetMentalHealthLevelOne200Response) GetKeywordsOk() (*LivewellAboutAlternateName, bool)`

GetKeywordsOk returns a tuple with the Keywords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeywords

`func (o *GetMentalHealthLevelOne200Response) SetKeywords(v LivewellAboutAlternateName)`

SetKeywords sets Keywords field to given value.

### HasKeywords

`func (o *GetMentalHealthLevelOne200Response) HasKeywords() bool`

HasKeywords returns a boolean if a field has been set.

### SetKeywordsNil

`func (o *GetMentalHealthLevelOne200Response) SetKeywordsNil(b bool)`

 SetKeywordsNil sets the value for Keywords to be an explicit nil

### UnsetKeywords
`func (o *GetMentalHealthLevelOne200Response) UnsetKeywords()`

UnsetKeywords ensures that no value is present for Keywords, not even an explicit nil
### GetDateModified

`func (o *GetMentalHealthLevelOne200Response) GetDateModified() time.Time`

GetDateModified returns the DateModified field if non-nil, zero value otherwise.

### GetDateModifiedOk

`func (o *GetMentalHealthLevelOne200Response) GetDateModifiedOk() (*time.Time, bool)`

GetDateModifiedOk returns a tuple with the DateModified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateModified

`func (o *GetMentalHealthLevelOne200Response) SetDateModified(v time.Time)`

SetDateModified sets DateModified field to given value.

### HasDateModified

`func (o *GetMentalHealthLevelOne200Response) HasDateModified() bool`

HasDateModified returns a boolean if a field has been set.

### SetDateModifiedNil

`func (o *GetMentalHealthLevelOne200Response) SetDateModifiedNil(b bool)`

 SetDateModifiedNil sets the value for DateModified to be an explicit nil

### UnsetDateModified
`func (o *GetMentalHealthLevelOne200Response) UnsetDateModified()`

UnsetDateModified ensures that no value is present for DateModified, not even an explicit nil
### GetLastReviewed

`func (o *GetMentalHealthLevelOne200Response) GetLastReviewed() []string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *GetMentalHealthLevelOne200Response) GetLastReviewedOk() (*[]string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *GetMentalHealthLevelOne200Response) SetLastReviewed(v []string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *GetMentalHealthLevelOne200Response) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### SetLastReviewedNil

`func (o *GetMentalHealthLevelOne200Response) SetLastReviewedNil(b bool)`

 SetLastReviewedNil sets the value for LastReviewed to be an explicit nil

### UnsetLastReviewed
`func (o *GetMentalHealthLevelOne200Response) UnsetLastReviewed()`

UnsetLastReviewed ensures that no value is present for LastReviewed, not even an explicit nil
### GetHasPart

`func (o *GetMentalHealthLevelOne200Response) GetHasPart() []MentalHealthHealthTopicContent`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *GetMentalHealthLevelOne200Response) GetHasPartOk() (*[]MentalHealthHealthTopicContent, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *GetMentalHealthLevelOne200Response) SetHasPart(v []MentalHealthHealthTopicContent)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *GetMentalHealthLevelOne200Response) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### GetBreadcrumb

`func (o *GetMentalHealthLevelOne200Response) GetBreadcrumb() MentalHealthBreadcrumb`

GetBreadcrumb returns the Breadcrumb field if non-nil, zero value otherwise.

### GetBreadcrumbOk

`func (o *GetMentalHealthLevelOne200Response) GetBreadcrumbOk() (*MentalHealthBreadcrumb, bool)`

GetBreadcrumbOk returns a tuple with the Breadcrumb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBreadcrumb

`func (o *GetMentalHealthLevelOne200Response) SetBreadcrumb(v MentalHealthBreadcrumb)`

SetBreadcrumb sets Breadcrumb field to given value.

### HasBreadcrumb

`func (o *GetMentalHealthLevelOne200Response) HasBreadcrumb() bool`

HasBreadcrumb returns a boolean if a field has been set.

### GetRelatedLink

`func (o *GetMentalHealthLevelOne200Response) GetRelatedLink() []MentalHealthRelatedLink`

GetRelatedLink returns the RelatedLink field if non-nil, zero value otherwise.

### GetRelatedLinkOk

`func (o *GetMentalHealthLevelOne200Response) GetRelatedLinkOk() (*[]MentalHealthRelatedLink, bool)`

GetRelatedLinkOk returns a tuple with the RelatedLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelatedLink

`func (o *GetMentalHealthLevelOne200Response) SetRelatedLink(v []MentalHealthRelatedLink)`

SetRelatedLink sets RelatedLink field to given value.

### HasRelatedLink

`func (o *GetMentalHealthLevelOne200Response) HasRelatedLink() bool`

HasRelatedLink returns a boolean if a field has been set.

### SetRelatedLinkNil

`func (o *GetMentalHealthLevelOne200Response) SetRelatedLinkNil(b bool)`

 SetRelatedLinkNil sets the value for RelatedLink to be an explicit nil

### UnsetRelatedLink
`func (o *GetMentalHealthLevelOne200Response) UnsetRelatedLink()`

UnsetRelatedLink ensures that no value is present for RelatedLink, not even an explicit nil
### GetHeadline

`func (o *GetMentalHealthLevelOne200Response) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *GetMentalHealthLevelOne200Response) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *GetMentalHealthLevelOne200Response) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *GetMentalHealthLevelOne200Response) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *GetMentalHealthLevelOne200Response) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *GetMentalHealthLevelOne200Response) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetContentSubTypes

`func (o *GetMentalHealthLevelOne200Response) GetContentSubTypes() []string`

GetContentSubTypes returns the ContentSubTypes field if non-nil, zero value otherwise.

### GetContentSubTypesOk

`func (o *GetMentalHealthLevelOne200Response) GetContentSubTypesOk() (*[]string, bool)`

GetContentSubTypesOk returns a tuple with the ContentSubTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentSubTypes

`func (o *GetMentalHealthLevelOne200Response) SetContentSubTypes(v []string)`

SetContentSubTypes sets ContentSubTypes field to given value.

### HasContentSubTypes

`func (o *GetMentalHealthLevelOne200Response) HasContentSubTypes() bool`

HasContentSubTypes returns a boolean if a field has been set.

### GetMainEntityOfPage

`func (o *GetMentalHealthLevelOne200Response) GetMainEntityOfPage() []MentalHealthContentElementMainEntityOfPageInner`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *GetMentalHealthLevelOne200Response) GetMainEntityOfPageOk() (*[]MentalHealthContentElementMainEntityOfPageInner, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *GetMentalHealthLevelOne200Response) SetMainEntityOfPage(v []MentalHealthContentElementMainEntityOfPageInner)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *GetMentalHealthLevelOne200Response) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetExpanderGroups

`func (o *GetMentalHealthLevelOne200Response) GetExpanderGroups() []MentalHealthExpanderGroup`

GetExpanderGroups returns the ExpanderGroups field if non-nil, zero value otherwise.

### GetExpanderGroupsOk

`func (o *GetMentalHealthLevelOne200Response) GetExpanderGroupsOk() (*[]MentalHealthExpanderGroup, bool)`

GetExpanderGroupsOk returns a tuple with the ExpanderGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpanderGroups

`func (o *GetMentalHealthLevelOne200Response) SetExpanderGroups(v []MentalHealthExpanderGroup)`

SetExpanderGroups sets ExpanderGroups field to given value.

### HasExpanderGroups

`func (o *GetMentalHealthLevelOne200Response) HasExpanderGroups() bool`

HasExpanderGroups returns a boolean if a field has been set.

### SetExpanderGroupsNil

`func (o *GetMentalHealthLevelOne200Response) SetExpanderGroupsNil(b bool)`

 SetExpanderGroupsNil sets the value for ExpanderGroups to be an explicit nil

### UnsetExpanderGroups
`func (o *GetMentalHealthLevelOne200Response) UnsetExpanderGroups()`

UnsetExpanderGroups ensures that no value is present for ExpanderGroups, not even an explicit nil
### GetWebpage

`func (o *GetMentalHealthLevelOne200Response) GetWebpage() string`

GetWebpage returns the Webpage field if non-nil, zero value otherwise.

### GetWebpageOk

`func (o *GetMentalHealthLevelOne200Response) GetWebpageOk() (*string, bool)`

GetWebpageOk returns a tuple with the Webpage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebpage

`func (o *GetMentalHealthLevelOne200Response) SetWebpage(v string)`

SetWebpage sets Webpage field to given value.

### HasWebpage

`func (o *GetMentalHealthLevelOne200Response) HasWebpage() bool`

HasWebpage returns a boolean if a field has been set.

### SetWebpageNil

`func (o *GetMentalHealthLevelOne200Response) SetWebpageNil(b bool)`

 SetWebpageNil sets the value for Webpage to be an explicit nil

### UnsetWebpage
`func (o *GetMentalHealthLevelOne200Response) UnsetWebpage()`

UnsetWebpage ensures that no value is present for Webpage, not even an explicit nil
### GetId

`func (o *GetMentalHealthLevelOne200Response) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetMentalHealthLevelOne200Response) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetMentalHealthLevelOne200Response) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *GetMentalHealthLevelOne200Response) HasId() bool`

HasId returns a boolean if a field has been set.

### SetIdNil

`func (o *GetMentalHealthLevelOne200Response) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *GetMentalHealthLevelOne200Response) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetRouteMapping

`func (o *GetMentalHealthLevelOne200Response) GetRouteMapping() string`

GetRouteMapping returns the RouteMapping field if non-nil, zero value otherwise.

### GetRouteMappingOk

`func (o *GetMentalHealthLevelOne200Response) GetRouteMappingOk() (*string, bool)`

GetRouteMappingOk returns a tuple with the RouteMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteMapping

`func (o *GetMentalHealthLevelOne200Response) SetRouteMapping(v string)`

SetRouteMapping sets RouteMapping field to given value.

### HasRouteMapping

`func (o *GetMentalHealthLevelOne200Response) HasRouteMapping() bool`

HasRouteMapping returns a boolean if a field has been set.

### SetRouteMappingNil

`func (o *GetMentalHealthLevelOne200Response) SetRouteMappingNil(b bool)`

 SetRouteMappingNil sets the value for RouteMapping to be an explicit nil

### UnsetRouteMapping
`func (o *GetMentalHealthLevelOne200Response) UnsetRouteMapping()`

UnsetRouteMapping ensures that no value is present for RouteMapping, not even an explicit nil
### GetRedirect

`func (o *GetMentalHealthLevelOne200Response) GetRedirect() string`

GetRedirect returns the Redirect field if non-nil, zero value otherwise.

### GetRedirectOk

`func (o *GetMentalHealthLevelOne200Response) GetRedirectOk() (*string, bool)`

GetRedirectOk returns a tuple with the Redirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedirect

`func (o *GetMentalHealthLevelOne200Response) SetRedirect(v string)`

SetRedirect sets Redirect field to given value.

### HasRedirect

`func (o *GetMentalHealthLevelOne200Response) HasRedirect() bool`

HasRedirect returns a boolean if a field has been set.

### SetRedirectNil

`func (o *GetMentalHealthLevelOne200Response) SetRedirectNil(b bool)`

 SetRedirectNil sets the value for Redirect to be an explicit nil

### UnsetRedirect
`func (o *GetMentalHealthLevelOne200Response) UnsetRedirect()`

UnsetRedirect ensures that no value is present for Redirect, not even an explicit nil
### GetMessage

`func (o *GetMentalHealthLevelOne200Response) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *GetMentalHealthLevelOne200Response) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *GetMentalHealthLevelOne200Response) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetIndexOfMentalHealthRoutes

`func (o *GetMentalHealthLevelOne200Response) GetIndexOfMentalHealthRoutes() string`

GetIndexOfMentalHealthRoutes returns the IndexOfMentalHealthRoutes field if non-nil, zero value otherwise.

### GetIndexOfMentalHealthRoutesOk

`func (o *GetMentalHealthLevelOne200Response) GetIndexOfMentalHealthRoutesOk() (*string, bool)`

GetIndexOfMentalHealthRoutesOk returns a tuple with the IndexOfMentalHealthRoutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndexOfMentalHealthRoutes

`func (o *GetMentalHealthLevelOne200Response) SetIndexOfMentalHealthRoutes(v string)`

SetIndexOfMentalHealthRoutes sets IndexOfMentalHealthRoutes field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


