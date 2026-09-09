# AlissService

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** |  | 
**Name** | **string** |  | 
**Description** | Pointer to **NullableString** |  | [optional] 
**DescriptionFormatted** | Pointer to **NullableString** |  | [optional] 
**Url** | Pointer to **NullableString** |  | [optional] 
**ReferralUrl** | Pointer to **NullableString** |  | [optional] 
**Phone** | Pointer to **NullableString** |  | [optional] 
**Email** | Pointer to **NullableString** |  | [optional] 
**Facebook** | Pointer to **NullableString** |  | [optional] 
**Twitter** | Pointer to **NullableString** |  | [optional] 
**Instagram** | Pointer to **NullableString** |  | [optional] 
**Summary** | Pointer to **NullableString** |  | [optional] 
**Slug** | Pointer to **string** |  | [optional] 
**IsClaimed** | Pointer to **bool** |  | [optional] 
**IsDeprioritised** | Pointer to **bool** |  | [optional] 
**LastUpdated** | Pointer to **NullableString** |  | [optional] 
**LastReviewed** | Pointer to **NullableString** |  | [optional] 
**LocationScore** | Pointer to **NullableFloat64** |  | [optional] 
**Organisation** | Pointer to [**AlissOrganisation**](AlissOrganisation.md) |  | [optional] 
**Categories** | Pointer to [**[]AlissNamedSlugItem**](AlissNamedSlugItem.md) |  | [optional] 
**ServiceAreas** | Pointer to [**[]AlissServiceArea**](AlissServiceArea.md) |  | [optional] 
**Locations** | Pointer to [**[]AlissLocation**](AlissLocation.md) |  | [optional] 
**AccessibilityFeatures** | Pointer to [**[]AlissAccessibilityFeature**](AlissAccessibilityFeature.md) |  | [optional] 
**CommunityGroups** | Pointer to [**[]AlissCommunityGroup**](AlissCommunityGroup.md) |  | [optional] 

## Methods

### NewAlissService

`func NewAlissService(id string, name string, ) *AlissService`

NewAlissService instantiates a new AlissService object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAlissServiceWithDefaults

`func NewAlissServiceWithDefaults() *AlissService`

NewAlissServiceWithDefaults instantiates a new AlissService object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *AlissService) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AlissService) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AlissService) SetId(v string)`

SetId sets Id field to given value.


### GetName

`func (o *AlissService) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AlissService) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AlissService) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *AlissService) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AlissService) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AlissService) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *AlissService) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### SetDescriptionNil

`func (o *AlissService) SetDescriptionNil(b bool)`

 SetDescriptionNil sets the value for Description to be an explicit nil

### UnsetDescription
`func (o *AlissService) UnsetDescription()`

UnsetDescription ensures that no value is present for Description, not even an explicit nil
### GetDescriptionFormatted

`func (o *AlissService) GetDescriptionFormatted() string`

GetDescriptionFormatted returns the DescriptionFormatted field if non-nil, zero value otherwise.

### GetDescriptionFormattedOk

`func (o *AlissService) GetDescriptionFormattedOk() (*string, bool)`

GetDescriptionFormattedOk returns a tuple with the DescriptionFormatted field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescriptionFormatted

`func (o *AlissService) SetDescriptionFormatted(v string)`

SetDescriptionFormatted sets DescriptionFormatted field to given value.

### HasDescriptionFormatted

`func (o *AlissService) HasDescriptionFormatted() bool`

HasDescriptionFormatted returns a boolean if a field has been set.

### SetDescriptionFormattedNil

`func (o *AlissService) SetDescriptionFormattedNil(b bool)`

 SetDescriptionFormattedNil sets the value for DescriptionFormatted to be an explicit nil

### UnsetDescriptionFormatted
`func (o *AlissService) UnsetDescriptionFormatted()`

UnsetDescriptionFormatted ensures that no value is present for DescriptionFormatted, not even an explicit nil
### GetUrl

`func (o *AlissService) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *AlissService) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *AlissService) SetUrl(v string)`

SetUrl sets Url field to given value.

### HasUrl

`func (o *AlissService) HasUrl() bool`

HasUrl returns a boolean if a field has been set.

### SetUrlNil

`func (o *AlissService) SetUrlNil(b bool)`

 SetUrlNil sets the value for Url to be an explicit nil

### UnsetUrl
`func (o *AlissService) UnsetUrl()`

UnsetUrl ensures that no value is present for Url, not even an explicit nil
### GetReferralUrl

`func (o *AlissService) GetReferralUrl() string`

GetReferralUrl returns the ReferralUrl field if non-nil, zero value otherwise.

### GetReferralUrlOk

`func (o *AlissService) GetReferralUrlOk() (*string, bool)`

GetReferralUrlOk returns a tuple with the ReferralUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReferralUrl

`func (o *AlissService) SetReferralUrl(v string)`

SetReferralUrl sets ReferralUrl field to given value.

### HasReferralUrl

`func (o *AlissService) HasReferralUrl() bool`

HasReferralUrl returns a boolean if a field has been set.

### SetReferralUrlNil

`func (o *AlissService) SetReferralUrlNil(b bool)`

 SetReferralUrlNil sets the value for ReferralUrl to be an explicit nil

### UnsetReferralUrl
`func (o *AlissService) UnsetReferralUrl()`

UnsetReferralUrl ensures that no value is present for ReferralUrl, not even an explicit nil
### GetPhone

`func (o *AlissService) GetPhone() string`

GetPhone returns the Phone field if non-nil, zero value otherwise.

### GetPhoneOk

`func (o *AlissService) GetPhoneOk() (*string, bool)`

GetPhoneOk returns a tuple with the Phone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhone

`func (o *AlissService) SetPhone(v string)`

SetPhone sets Phone field to given value.

### HasPhone

`func (o *AlissService) HasPhone() bool`

HasPhone returns a boolean if a field has been set.

### SetPhoneNil

`func (o *AlissService) SetPhoneNil(b bool)`

 SetPhoneNil sets the value for Phone to be an explicit nil

### UnsetPhone
`func (o *AlissService) UnsetPhone()`

UnsetPhone ensures that no value is present for Phone, not even an explicit nil
### GetEmail

`func (o *AlissService) GetEmail() string`

GetEmail returns the Email field if non-nil, zero value otherwise.

### GetEmailOk

`func (o *AlissService) GetEmailOk() (*string, bool)`

GetEmailOk returns a tuple with the Email field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEmail

`func (o *AlissService) SetEmail(v string)`

SetEmail sets Email field to given value.

### HasEmail

`func (o *AlissService) HasEmail() bool`

HasEmail returns a boolean if a field has been set.

### SetEmailNil

`func (o *AlissService) SetEmailNil(b bool)`

 SetEmailNil sets the value for Email to be an explicit nil

### UnsetEmail
`func (o *AlissService) UnsetEmail()`

UnsetEmail ensures that no value is present for Email, not even an explicit nil
### GetFacebook

`func (o *AlissService) GetFacebook() string`

GetFacebook returns the Facebook field if non-nil, zero value otherwise.

### GetFacebookOk

`func (o *AlissService) GetFacebookOk() (*string, bool)`

GetFacebookOk returns a tuple with the Facebook field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFacebook

`func (o *AlissService) SetFacebook(v string)`

SetFacebook sets Facebook field to given value.

### HasFacebook

`func (o *AlissService) HasFacebook() bool`

HasFacebook returns a boolean if a field has been set.

### SetFacebookNil

`func (o *AlissService) SetFacebookNil(b bool)`

 SetFacebookNil sets the value for Facebook to be an explicit nil

### UnsetFacebook
`func (o *AlissService) UnsetFacebook()`

UnsetFacebook ensures that no value is present for Facebook, not even an explicit nil
### GetTwitter

`func (o *AlissService) GetTwitter() string`

GetTwitter returns the Twitter field if non-nil, zero value otherwise.

### GetTwitterOk

`func (o *AlissService) GetTwitterOk() (*string, bool)`

GetTwitterOk returns a tuple with the Twitter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTwitter

`func (o *AlissService) SetTwitter(v string)`

SetTwitter sets Twitter field to given value.

### HasTwitter

`func (o *AlissService) HasTwitter() bool`

HasTwitter returns a boolean if a field has been set.

### SetTwitterNil

`func (o *AlissService) SetTwitterNil(b bool)`

 SetTwitterNil sets the value for Twitter to be an explicit nil

### UnsetTwitter
`func (o *AlissService) UnsetTwitter()`

UnsetTwitter ensures that no value is present for Twitter, not even an explicit nil
### GetInstagram

`func (o *AlissService) GetInstagram() string`

GetInstagram returns the Instagram field if non-nil, zero value otherwise.

### GetInstagramOk

`func (o *AlissService) GetInstagramOk() (*string, bool)`

GetInstagramOk returns a tuple with the Instagram field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInstagram

`func (o *AlissService) SetInstagram(v string)`

SetInstagram sets Instagram field to given value.

### HasInstagram

`func (o *AlissService) HasInstagram() bool`

HasInstagram returns a boolean if a field has been set.

### SetInstagramNil

`func (o *AlissService) SetInstagramNil(b bool)`

 SetInstagramNil sets the value for Instagram to be an explicit nil

### UnsetInstagram
`func (o *AlissService) UnsetInstagram()`

UnsetInstagram ensures that no value is present for Instagram, not even an explicit nil
### GetSummary

`func (o *AlissService) GetSummary() string`

GetSummary returns the Summary field if non-nil, zero value otherwise.

### GetSummaryOk

`func (o *AlissService) GetSummaryOk() (*string, bool)`

GetSummaryOk returns a tuple with the Summary field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSummary

`func (o *AlissService) SetSummary(v string)`

SetSummary sets Summary field to given value.

### HasSummary

`func (o *AlissService) HasSummary() bool`

HasSummary returns a boolean if a field has been set.

### SetSummaryNil

`func (o *AlissService) SetSummaryNil(b bool)`

 SetSummaryNil sets the value for Summary to be an explicit nil

### UnsetSummary
`func (o *AlissService) UnsetSummary()`

UnsetSummary ensures that no value is present for Summary, not even an explicit nil
### GetSlug

`func (o *AlissService) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *AlissService) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *AlissService) SetSlug(v string)`

SetSlug sets Slug field to given value.

### HasSlug

`func (o *AlissService) HasSlug() bool`

HasSlug returns a boolean if a field has been set.

### GetIsClaimed

`func (o *AlissService) GetIsClaimed() bool`

GetIsClaimed returns the IsClaimed field if non-nil, zero value otherwise.

### GetIsClaimedOk

`func (o *AlissService) GetIsClaimedOk() (*bool, bool)`

GetIsClaimedOk returns a tuple with the IsClaimed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsClaimed

`func (o *AlissService) SetIsClaimed(v bool)`

SetIsClaimed sets IsClaimed field to given value.

### HasIsClaimed

`func (o *AlissService) HasIsClaimed() bool`

HasIsClaimed returns a boolean if a field has been set.

### GetIsDeprioritised

`func (o *AlissService) GetIsDeprioritised() bool`

GetIsDeprioritised returns the IsDeprioritised field if non-nil, zero value otherwise.

### GetIsDeprioritisedOk

`func (o *AlissService) GetIsDeprioritisedOk() (*bool, bool)`

GetIsDeprioritisedOk returns a tuple with the IsDeprioritised field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDeprioritised

`func (o *AlissService) SetIsDeprioritised(v bool)`

SetIsDeprioritised sets IsDeprioritised field to given value.

### HasIsDeprioritised

`func (o *AlissService) HasIsDeprioritised() bool`

HasIsDeprioritised returns a boolean if a field has been set.

### GetLastUpdated

`func (o *AlissService) GetLastUpdated() string`

GetLastUpdated returns the LastUpdated field if non-nil, zero value otherwise.

### GetLastUpdatedOk

`func (o *AlissService) GetLastUpdatedOk() (*string, bool)`

GetLastUpdatedOk returns a tuple with the LastUpdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdated

`func (o *AlissService) SetLastUpdated(v string)`

SetLastUpdated sets LastUpdated field to given value.

### HasLastUpdated

`func (o *AlissService) HasLastUpdated() bool`

HasLastUpdated returns a boolean if a field has been set.

### SetLastUpdatedNil

`func (o *AlissService) SetLastUpdatedNil(b bool)`

 SetLastUpdatedNil sets the value for LastUpdated to be an explicit nil

### UnsetLastUpdated
`func (o *AlissService) UnsetLastUpdated()`

UnsetLastUpdated ensures that no value is present for LastUpdated, not even an explicit nil
### GetLastReviewed

`func (o *AlissService) GetLastReviewed() string`

GetLastReviewed returns the LastReviewed field if non-nil, zero value otherwise.

### GetLastReviewedOk

`func (o *AlissService) GetLastReviewedOk() (*string, bool)`

GetLastReviewedOk returns a tuple with the LastReviewed field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastReviewed

`func (o *AlissService) SetLastReviewed(v string)`

SetLastReviewed sets LastReviewed field to given value.

### HasLastReviewed

`func (o *AlissService) HasLastReviewed() bool`

HasLastReviewed returns a boolean if a field has been set.

### SetLastReviewedNil

`func (o *AlissService) SetLastReviewedNil(b bool)`

 SetLastReviewedNil sets the value for LastReviewed to be an explicit nil

### UnsetLastReviewed
`func (o *AlissService) UnsetLastReviewed()`

UnsetLastReviewed ensures that no value is present for LastReviewed, not even an explicit nil
### GetLocationScore

`func (o *AlissService) GetLocationScore() float64`

GetLocationScore returns the LocationScore field if non-nil, zero value otherwise.

### GetLocationScoreOk

`func (o *AlissService) GetLocationScoreOk() (*float64, bool)`

GetLocationScoreOk returns a tuple with the LocationScore field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocationScore

`func (o *AlissService) SetLocationScore(v float64)`

SetLocationScore sets LocationScore field to given value.

### HasLocationScore

`func (o *AlissService) HasLocationScore() bool`

HasLocationScore returns a boolean if a field has been set.

### SetLocationScoreNil

`func (o *AlissService) SetLocationScoreNil(b bool)`

 SetLocationScoreNil sets the value for LocationScore to be an explicit nil

### UnsetLocationScore
`func (o *AlissService) UnsetLocationScore()`

UnsetLocationScore ensures that no value is present for LocationScore, not even an explicit nil
### GetOrganisation

`func (o *AlissService) GetOrganisation() AlissOrganisation`

GetOrganisation returns the Organisation field if non-nil, zero value otherwise.

### GetOrganisationOk

`func (o *AlissService) GetOrganisationOk() (*AlissOrganisation, bool)`

GetOrganisationOk returns a tuple with the Organisation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganisation

`func (o *AlissService) SetOrganisation(v AlissOrganisation)`

SetOrganisation sets Organisation field to given value.

### HasOrganisation

`func (o *AlissService) HasOrganisation() bool`

HasOrganisation returns a boolean if a field has been set.

### GetCategories

`func (o *AlissService) GetCategories() []AlissNamedSlugItem`

GetCategories returns the Categories field if non-nil, zero value otherwise.

### GetCategoriesOk

`func (o *AlissService) GetCategoriesOk() (*[]AlissNamedSlugItem, bool)`

GetCategoriesOk returns a tuple with the Categories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategories

`func (o *AlissService) SetCategories(v []AlissNamedSlugItem)`

SetCategories sets Categories field to given value.

### HasCategories

`func (o *AlissService) HasCategories() bool`

HasCategories returns a boolean if a field has been set.

### GetServiceAreas

`func (o *AlissService) GetServiceAreas() []AlissServiceArea`

GetServiceAreas returns the ServiceAreas field if non-nil, zero value otherwise.

### GetServiceAreasOk

`func (o *AlissService) GetServiceAreasOk() (*[]AlissServiceArea, bool)`

GetServiceAreasOk returns a tuple with the ServiceAreas field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceAreas

`func (o *AlissService) SetServiceAreas(v []AlissServiceArea)`

SetServiceAreas sets ServiceAreas field to given value.

### HasServiceAreas

`func (o *AlissService) HasServiceAreas() bool`

HasServiceAreas returns a boolean if a field has been set.

### GetLocations

`func (o *AlissService) GetLocations() []AlissLocation`

GetLocations returns the Locations field if non-nil, zero value otherwise.

### GetLocationsOk

`func (o *AlissService) GetLocationsOk() (*[]AlissLocation, bool)`

GetLocationsOk returns a tuple with the Locations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocations

`func (o *AlissService) SetLocations(v []AlissLocation)`

SetLocations sets Locations field to given value.

### HasLocations

`func (o *AlissService) HasLocations() bool`

HasLocations returns a boolean if a field has been set.

### GetAccessibilityFeatures

`func (o *AlissService) GetAccessibilityFeatures() []AlissAccessibilityFeature`

GetAccessibilityFeatures returns the AccessibilityFeatures field if non-nil, zero value otherwise.

### GetAccessibilityFeaturesOk

`func (o *AlissService) GetAccessibilityFeaturesOk() (*[]AlissAccessibilityFeature, bool)`

GetAccessibilityFeaturesOk returns a tuple with the AccessibilityFeatures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessibilityFeatures

`func (o *AlissService) SetAccessibilityFeatures(v []AlissAccessibilityFeature)`

SetAccessibilityFeatures sets AccessibilityFeatures field to given value.

### HasAccessibilityFeatures

`func (o *AlissService) HasAccessibilityFeatures() bool`

HasAccessibilityFeatures returns a boolean if a field has been set.

### GetCommunityGroups

`func (o *AlissService) GetCommunityGroups() []AlissCommunityGroup`

GetCommunityGroups returns the CommunityGroups field if non-nil, zero value otherwise.

### GetCommunityGroupsOk

`func (o *AlissService) GetCommunityGroupsOk() (*[]AlissCommunityGroup, bool)`

GetCommunityGroupsOk returns a tuple with the CommunityGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommunityGroups

`func (o *AlissService) SetCommunityGroups(v []AlissCommunityGroup)`

SetCommunityGroups sets CommunityGroups field to given value.

### HasCommunityGroups

`func (o *AlissService) HasCommunityGroups() bool`

HasCommunityGroups returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


