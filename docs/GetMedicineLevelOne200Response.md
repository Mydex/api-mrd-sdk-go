# GetMedicineLevelOne200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Context** | Pointer to **string** |  | [optional] 
**Type** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**CopyrightHolder** | Pointer to [**MedicineCopyrightHolder**](MedicineCopyrightHolder.md) |  | [optional] 
**License** | Pointer to **string** |  | [optional] 
**Author** | Pointer to [**MedicineAuthor**](MedicineAuthor.md) |  | [optional] 
**About** | Pointer to [**MedicineAbout**](MedicineAbout.md) |  | [optional] 
**Description** | Pointer to **NullableString** |  | [optional] 
**Url** | Pointer to **NullableString** |  | [optional] 
**Genre** | Pointer to **[]string** |  | [optional] 
**Keywords** | Pointer to [**NullableLivewellAboutAlternateName**](LivewellAboutAlternateName.md) |  | [optional] 
**DateModified** | Pointer to **NullableTime** |  | [optional] 
**LastReviewed** | Pointer to **[]string** |  | [optional] 
**HasPart** | Pointer to [**[]MedicineHealthTopicContent**](MedicineHealthTopicContent.md) |  | [optional] 
**Breadcrumb** | Pointer to [**MedicineBreadcrumb**](MedicineBreadcrumb.md) |  | [optional] 
**RelatedLink** | Pointer to [**[]MedicineRelatedLink**](MedicineRelatedLink.md) |  | [optional] 
**Headline** | Pointer to **NullableString** |  | [optional] 
**ContentSubTypes** | Pointer to **[]string** |  | [optional] 
**MainEntityOfPage** | Pointer to [**[]MedicineContentElement**](MedicineContentElement.md) |  | [optional] 
**Webpage** | Pointer to **NullableString** |  | [optional] 
**Id** | Pointer to **NullableInt32** |  | [optional] 
**RouteMapping** | Pointer to **NullableString** |  | [optional] 
**Redirect** | Pointer to **NullableString** |  | [optional] 
**Message** | **string** |  | 
**IndexOfMedicinesRoutes** | **string** |  | 

## Methods

### NewGetMedicineLevelOne200Response

`func NewGetMedicineLevelOne200Response(message string, indexOfMedicinesRoutes string, ) *GetMedicineLevelOne200Response`

NewGetMedicineLevelOne200Response instantiates a new GetMedicineLevelOne200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewGetMedicineLevelOne200ResponseWithDefaults

`func NewGetMedicineLevelOne200ResponseWithDefaults() *GetMedicineLevelOne200Response`

NewGetMedicineLevelOne200ResponseWithDefaults instantiates a new GetMedicineLevelOne200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContext

`func (o *GetMedicineLevelOne200Response) GetContext() string`

GetContext returns the Context field if non-nil, zero value otherwise.

### GetContextOk

`func (o *GetMedicineLevelOne200Response) GetContextOk() (*string, bool)`

GetContextOk returns a tuple with the Context field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContext

`func (o *GetMedicineLevelOne200Response) SetContext(v string)`

SetContext sets Context field to given value.

### HasContext

`func (o *GetMedicineLevelOne200Response) HasContext() bool`

HasContext returns a boolean if a field has been set.

### GetType

`func (o *GetMedicineLevelOne200Response) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *GetMedicineLevelOne200Response) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *GetMedicineLevelOne200Response) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *GetMedicineLevelOne200Response) HasType() bool`

HasType returns a boolean if a field has been set.

### GetName

`func (o *GetMedicineLevelOne200Response) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *GetMedicineLevelOne200Response) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *GetMedicineLevelOne200Response) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *GetMedicineLevelOne200Response) HasName() bool`

HasName returns a boolean if a field has been set.

### GetCopyrightHolder

`func (o *GetMedicineLevelOne200Response) GetCopyrightHolder() MedicineCopyrightHolder`

GetCopyrightHolder returns the CopyrightHolder field if non-nil, zero value otherwise.

### GetCopyrightHolderOk

`func (o *GetMedicineLevelOne200Response) GetCopyrightHolderOk() (*MedicineCopyrightHolder, bool)`

GetCopyrightHolderOk returns a tuple with the CopyrightHolder field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCopyrightHolder

`func (o *GetMedicineLevelOne200Response) SetCopyrightHolder(v MedicineCopyrightHolder)`

SetCopyrightHolder sets CopyrightHolder field to given value.

### HasCopyrightHolder

`func (o *GetMedicineLevelOne200Response) HasCopyrightHolder() bool`

HasCopyrightHolder returns a boolean if a field has been set.

### GetLicense

`func (o *GetMedicineLevelOne200Response) GetLicense() string`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *GetMedicineLevelOne200Response) GetLicenseOk() (*string, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *GetMedicineLevelOne200Response) SetLicense(v string)`

SetLicense sets License field to given value.

### HasLicense

`func (o *GetMedicineLevelOne200Response) HasLicense() bool`

HasLicense returns a boolean if a field has been set.

### GetAuthor

`func (o *GetMedicineLevelOne200Response) GetAuthor() MedicineAuthor`

GetAuthor returns the Author field if non-nil, zero value otherwise.

### GetAuthorOk

`func (o *GetMedicineLevelOne200Response) GetAuthorOk() (*MedicineAuthor, bool)`

GetAuthorOk returns a tuple with the Author field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAuthor

`func (o *GetMedicineLevelOne200Response) SetAuthor(v MedicineAuthor)`

SetAuthor sets Author field to given value.

### HasAuthor

`func (o *GetMedicineLevelOne200Response) HasAuthor() bool`

HasAuthor returns a boolean if a field has been set.

### GetAbout

`func (o *GetMedicineLevelOne200Response) GetAbout() MedicineAbout`

GetAbout returns the About field if non-nil, zero value otherwise.

### GetAboutOk

`func (o *GetMedicineLevelOne200Response) GetAboutOk() (*MedicineAbout, bool)`

GetAboutOk returns a tuple with the About field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAbout

`func (o *GetMedicineLevelOne200Response) SetAbout(v MedicineAbout)`

SetAbout sets About field to given value.

### HasAbout

`func (o *GetMedicineLevelOne200Response) HasAbout() bool`

HasAbout returns a boolean if a field has been set.

### GetDescription

`func (o *GetMedicineLevelOne200Response) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *GetMedicineLevelOne200Response) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *GetMedicineLevelOne200Response) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *GetMedicineLevelOne200Response) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *GetMedicineLevelOne200Response) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *GetMedicineLevelOne200Response) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetUrl

`func (o *GetMedicineLevelOne200Response) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *GetMedicineLevelOne200Response) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *GetMedicineLevelOne200Response) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *GetMedicineLevelOne200Response) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *GetMedicineLevelOne200Response) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *GetMedicineLevelOne200Response) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetGenre

`func (o *GetMedicineLevelOne200Response) GetGenre() []string`

GetGenre returns the Genre field if non-nil, zero value otherwise.

### GetGenreOk

`func (o *GetMedicineLevelOne200Response) GetGenreOk() (*[]string, bool)`

GetGenreOk returns a tuple with the Genre field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGenre

`func (o *GetMedicineLevelOne200Response) SetGenre(v []string)`

SetGenre sets Genre field to given value.

### HasGenre

`func (o *GetMedicineLevelOne200Response) HasGenre() bool`

HasGenre returns a boolean if a field has been set.

### GetKeywords

`func (o *GetMedicineLevelOne200Response) GetKeywords() LivewellAboutAlternateName`

GetKeywords returns the Keywords field if non-nil, zero value otherwise.

### GetKeywordsOk

`func (o *GetMedicineLevelOne200Response) GetKeywordsOk() (*LivewellAboutAlternateName, bool)`

GetKeywordsOk returns a tuple with the Keywords field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKeywords

`func (o *GetMedicineLevelOne200Response) SetKeywords(v LivewellAboutAlternateName)`

SetKeywords sets Keywords field to given value.

### HasKeywords

`func (o *GetMedicineLevelOne200Response) HasKeywords() bool`

HasKeywords returns a boolean if a field has been set.

### SetKeywordsNil

`func (o *GetMedicineLevelOne200Response) SetKeywordsNil(b bool)`

 SetKeywordsNil sets the value for Keywords to be an explicit nil

### UnsetKeywords
`func (o *GetMedicineLevelOne200Response) UnsetKeywords()`

UnsetKeywords ensures that no value is present for Keywords, not even an explicit nil
### GetDateModified

`func (o *GetMedicineLevelOne200Response) GetDateModified() time.Time`

GetDateModified returns the DateModified field if non-nil, zero value otherwise.

### GetDateModifiedOk

`func (o *GetMedicineLevelOne200Response) GetDateModifiedOk() (*time.Time, bool)`

GetDateModifiedOk returns a tuple with the DateModified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDateModified

`func (o *GetMedicineLevelOne200Response) SetDateModified(v time.Time)`

SetDateModified sets DateModified field to given value.

### HasDateModified

`func (o *GetMedicineLevelOne200Response) HasDateModified() bool`

HasDateModified returns a boolean if a field has been set.

### SetDateModifiedNil

`func (o *GetMedicineLevelOne200Response) SetDateModifiedNil(b bool)`

 SetDateModifiedNil sets the value for DateModified to be an explicit nil

### UnsetDateModified
`func (o *GetMedicineLevelOne200Response) UnsetDateModified()`

UnsetDateModified ensures that no value is present for DateModified, not even an explicit nil
### GetLastReviewed

`func (o *GetMedicineLevelOne200Response) GetLastReviewed() []string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *GetMedicineLevelOne200Response) GetLastReviewedOk() (*[]string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *GetMedicineLevelOne200Response) SetLastReviewed(v []string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *GetMedicineLevelOne200Response) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### SetLastReviewedNil

`func (o *GetMedicineLevelOne200Response) SetLastReviewedNil(b bool)`

 SetLastReviewedNil sets the value for LastReviewed to be an explicit nil

### UnsetLastReviewed
`func (o *GetMedicineLevelOne200Response) UnsetLastReviewed()`

UnsetLastReviewed ensures that no value is present for LastReviewed, not even an explicit nil
### GetHasPart

`func (o *GetMedicineLevelOne200Response) GetHasPart() []MedicineHealthTopicContent`

GetHasPart returns the HasPart field if non-nil, zero value otherwise.

### GetHasPartOk

`func (o *GetMedicineLevelOne200Response) GetHasPartOk() (*[]MedicineHealthTopicContent, bool)`

GetHasPartOk returns a tuple with the HasPart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHasPart

`func (o *GetMedicineLevelOne200Response) SetHasPart(v []MedicineHealthTopicContent)`

SetHasPart sets HasPart field to given value.

### HasHasPart

`func (o *GetMedicineLevelOne200Response) HasHasPart() bool`

HasHasPart returns a boolean if a field has been set.

### GetBreadcrumb

`func (o *GetMedicineLevelOne200Response) GetBreadcrumb() MedicineBreadcrumb`

GetBreadcrumb returns the Breadcrumb field if non-nil, zero value otherwise.

### GetBreadcrumbOk

`func (o *GetMedicineLevelOne200Response) GetBreadcrumbOk() (*MedicineBreadcrumb, bool)`

GetBreadcrumbOk returns a tuple with the Breadcrumb field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBreadcrumb

`func (o *GetMedicineLevelOne200Response) SetBreadcrumb(v MedicineBreadcrumb)`

SetBreadcrumb sets Breadcrumb field to given value.

### HasBreadcrumb

`func (o *GetMedicineLevelOne200Response) HasBreadcrumb() bool`

HasBreadcrumb returns a boolean if a field has been set.

### GetRelatedLink

`func (o *GetMedicineLevelOne200Response) GetRelatedLink() []MedicineRelatedLink`

GetRelatedLink returns the RelatedLink field if non-nil, zero value otherwise.

### GetRelatedLinkOk

`func (o *GetMedicineLevelOne200Response) GetRelatedLinkOk() (*[]MedicineRelatedLink, bool)`

GetRelatedLinkOk returns a tuple with the RelatedLink field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRelatedLink

`func (o *GetMedicineLevelOne200Response) SetRelatedLink(v []MedicineRelatedLink)`

SetRelatedLink sets RelatedLink field to given value.

### HasRelatedLink

`func (o *GetMedicineLevelOne200Response) HasRelatedLink() bool`

HasRelatedLink returns a boolean if a field has been set.

### SetRelatedLinkNil

`func (o *GetMedicineLevelOne200Response) SetRelatedLinkNil(b bool)`

 SetRelatedLinkNil sets the value for RelatedLink to be an explicit nil

### UnsetRelatedLink
`func (o *GetMedicineLevelOne200Response) UnsetRelatedLink()`

UnsetRelatedLink ensures that no value is present for RelatedLink, not even an explicit nil
### GetHeadline

`func (o *GetMedicineLevelOne200Response) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *GetMedicineLevelOne200Response) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *GetMedicineLevelOne200Response) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *GetMedicineLevelOne200Response) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### SetHeadlineNil

`func (o *GetMedicineLevelOne200Response) SetHeadlineNil(b bool)`

 SetHeadlineNil sets the value for Headline to be an explicit nil

### UnsetHeadline
`func (o *GetMedicineLevelOne200Response) UnsetHeadline()`

UnsetHeadline ensures that no value is present for Headline, not even an explicit nil
### GetContentSubTypes

`func (o *GetMedicineLevelOne200Response) GetContentSubTypes() []string`

GetContentSubTypes returns the ContentSubTypes field if non-nil, zero value otherwise.

### GetContentSubTypesOk

`func (o *GetMedicineLevelOne200Response) GetContentSubTypesOk() (*[]string, bool)`

GetContentSubTypesOk returns a tuple with the ContentSubTypes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContentSubTypes

`func (o *GetMedicineLevelOne200Response) SetContentSubTypes(v []string)`

SetContentSubTypes sets ContentSubTypes field to given value.

### HasContentSubTypes

`func (o *GetMedicineLevelOne200Response) HasContentSubTypes() bool`

HasContentSubTypes returns a boolean if a field has been set.

### GetMainEntityOfPage

`func (o *GetMedicineLevelOne200Response) GetMainEntityOfPage() []MedicineContentElement`

GetMainEntityOfPage returns the MainEntityOfPage field if non-nil, zero value otherwise.

### GetMainEntityOfPageOk

`func (o *GetMedicineLevelOne200Response) GetMainEntityOfPageOk() (*[]MedicineContentElement, bool)`

GetMainEntityOfPageOk returns a tuple with the MainEntityOfPage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMainEntityOfPage

`func (o *GetMedicineLevelOne200Response) SetMainEntityOfPage(v []MedicineContentElement)`

SetMainEntityOfPage sets MainEntityOfPage field to given value.

### HasMainEntityOfPage

`func (o *GetMedicineLevelOne200Response) HasMainEntityOfPage() bool`

HasMainEntityOfPage returns a boolean if a field has been set.

### GetWebpage

`func (o *GetMedicineLevelOne200Response) GetWebpage() string`

GetWebpage returns the Webpage field if non-nil, zero value otherwise.

### GetWebpageOk

`func (o *GetMedicineLevelOne200Response) GetWebpageOk() (*string, bool)`

GetWebpageOk returns a tuple with the Webpage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWebpage

`func (o *GetMedicineLevelOne200Response) SetWebpage(v string)`

SetWebpage sets Webpage field to given value.

### HasWebpage

`func (o *GetMedicineLevelOne200Response) HasWebpage() bool`

HasWebpage returns a boolean if a field has been set.

### SetWebpageNil

`func (o *GetMedicineLevelOne200Response) SetWebpageNil(b bool)`

 SetWebpageNil sets the value for Webpage to be an explicit nil

### UnsetWebpage
`func (o *GetMedicineLevelOne200Response) UnsetWebpage()`

UnsetWebpage ensures that no value is present for Webpage, not even an explicit nil
### GetId

`func (o *GetMedicineLevelOne200Response) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *GetMedicineLevelOne200Response) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *GetMedicineLevelOne200Response) SetId(v int32)`

SetId sets Id field to given value.

### HasId

`func (o *GetMedicineLevelOne200Response) HasId() bool`

HasId returns a boolean if a field has been set.

### SetIdNil

`func (o *GetMedicineLevelOne200Response) SetIdNil(b bool)`

 SetIdNil sets the value for Id to be an explicit nil

### UnsetId
`func (o *GetMedicineLevelOne200Response) UnsetId()`

UnsetId ensures that no value is present for Id, not even an explicit nil
### GetRouteMapping

`func (o *GetMedicineLevelOne200Response) GetRouteMapping() string`

GetRouteMapping returns the RouteMapping field if non-nil, zero value otherwise.

### GetRouteMappingOk

`func (o *GetMedicineLevelOne200Response) GetRouteMappingOk() (*string, bool)`

GetRouteMappingOk returns a tuple with the RouteMapping field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRouteMapping

`func (o *GetMedicineLevelOne200Response) SetRouteMapping(v string)`

SetRouteMapping sets RouteMapping field to given value.

### HasRouteMapping

`func (o *GetMedicineLevelOne200Response) HasRouteMapping() bool`

HasRouteMapping returns a boolean if a field has been set.

### SetRouteMappingNil

`func (o *GetMedicineLevelOne200Response) SetRouteMappingNil(b bool)`

 SetRouteMappingNil sets the value for RouteMapping to be an explicit nil

### UnsetRouteMapping
`func (o *GetMedicineLevelOne200Response) UnsetRouteMapping()`

UnsetRouteMapping ensures that no value is present for RouteMapping, not even an explicit nil
### GetRedirect

`func (o *GetMedicineLevelOne200Response) GetRedirect() string`

GetRedirect returns the Redirect field if non-nil, zero value otherwise.

### GetRedirectOk

`func (o *GetMedicineLevelOne200Response) GetRedirectOk() (*string, bool)`

GetRedirectOk returns a tuple with the Redirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRedirect

`func (o *GetMedicineLevelOne200Response) SetRedirect(v string)`

SetRedirect sets Redirect field to given value.

### HasRedirect

`func (o *GetMedicineLevelOne200Response) HasRedirect() bool`

HasRedirect returns a boolean if a field has been set.

### SetRedirectNil

`func (o *GetMedicineLevelOne200Response) SetRedirectNil(b bool)`

 SetRedirectNil sets the value for Redirect to be an explicit nil

### UnsetRedirect
`func (o *GetMedicineLevelOne200Response) UnsetRedirect()`

UnsetRedirect ensures that no value is present for Redirect, not even an explicit nil
### GetMessage

`func (o *GetMedicineLevelOne200Response) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *GetMedicineLevelOne200Response) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *GetMedicineLevelOne200Response) SetMessage(v string)`

SetMessage sets Message field to given value.


### GetIndexOfMedicinesRoutes

`func (o *GetMedicineLevelOne200Response) GetIndexOfMedicinesRoutes() string`

GetIndexOfMedicinesRoutes returns the IndexOfMedicinesRoutes field if non-nil, zero value otherwise.

### GetIndexOfMedicinesRoutesOk

`func (o *GetMedicineLevelOne200Response) GetIndexOfMedicinesRoutesOk() (*string, bool)`

GetIndexOfMedicinesRoutesOk returns a tuple with the IndexOfMedicinesRoutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndexOfMedicinesRoutes

`func (o *GetMedicineLevelOne200Response) SetIndexOfMedicinesRoutes(v string)`

SetIndexOfMedicinesRoutes sets IndexOfMedicinesRoutes field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


