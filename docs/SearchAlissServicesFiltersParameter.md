# SearchAlissServicesFiltersParameter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Services** | Pointer to [**[]AlissServicesFilter**](AlissServicesFilter.md) |  | [optional] 
**Organisations** | Pointer to [**[]AlissOrganisationsFilter**](AlissOrganisationsFilter.md) |  | [optional] 
**Categories** | Pointer to [**[]AlissCategoriesFilter**](AlissCategoriesFilter.md) |  | [optional] 
**ServiceAreas** | Pointer to [**[]AlissServiceAreasFilter**](AlissServiceAreasFilter.md) |  | [optional] 
**Locations** | Pointer to [**[]AlissLocationsFilter**](AlissLocationsFilter.md) |  | [optional] 
**AccessibilityFeatures** | Pointer to [**[]AlissAccessibilityFeaturesFilter**](AlissAccessibilityFeaturesFilter.md) |  | [optional] 
**CommunityGroups** | Pointer to [**[]AlissCommunityGroupsFilter**](AlissCommunityGroupsFilter.md) |  | [optional] 

## Methods

### NewSearchAlissServicesFiltersParameter

`func NewSearchAlissServicesFiltersParameter() *SearchAlissServicesFiltersParameter`

NewSearchAlissServicesFiltersParameter instantiates a new SearchAlissServicesFiltersParameter object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSearchAlissServicesFiltersParameterWithDefaults

`func NewSearchAlissServicesFiltersParameterWithDefaults() *SearchAlissServicesFiltersParameter`

NewSearchAlissServicesFiltersParameterWithDefaults instantiates a new SearchAlissServicesFiltersParameter object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetServices

`func (o *SearchAlissServicesFiltersParameter) GetServices() []AlissServicesFilter`

GetServices returns the Services field if non-nil, zero value otherwise.

### GetServicesOk

`func (o *SearchAlissServicesFiltersParameter) GetServicesOk() (*[]AlissServicesFilter, bool)`

GetServicesOk returns a tuple with the Services field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServices

`func (o *SearchAlissServicesFiltersParameter) SetServices(v []AlissServicesFilter)`

SetServices sets Services field to given value.

### HasServices

`func (o *SearchAlissServicesFiltersParameter) HasServices() bool`

HasServices returns a boolean if a field has been set.

### GetOrganisations

`func (o *SearchAlissServicesFiltersParameter) GetOrganisations() []AlissOrganisationsFilter`

GetOrganisations returns the Organisations field if non-nil, zero value otherwise.

### GetOrganisationsOk

`func (o *SearchAlissServicesFiltersParameter) GetOrganisationsOk() (*[]AlissOrganisationsFilter, bool)`

GetOrganisationsOk returns a tuple with the Organisations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrganisations

`func (o *SearchAlissServicesFiltersParameter) SetOrganisations(v []AlissOrganisationsFilter)`

SetOrganisations sets Organisations field to given value.

### HasOrganisations

`func (o *SearchAlissServicesFiltersParameter) HasOrganisations() bool`

HasOrganisations returns a boolean if a field has been set.

### GetCategories

`func (o *SearchAlissServicesFiltersParameter) GetCategories() []AlissCategoriesFilter`

GetCategories returns the Categories field if non-nil, zero value otherwise.

### GetCategoriesOk

`func (o *SearchAlissServicesFiltersParameter) GetCategoriesOk() (*[]AlissCategoriesFilter, bool)`

GetCategoriesOk returns a tuple with the Categories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategories

`func (o *SearchAlissServicesFiltersParameter) SetCategories(v []AlissCategoriesFilter)`

SetCategories sets Categories field to given value.

### HasCategories

`func (o *SearchAlissServicesFiltersParameter) HasCategories() bool`

HasCategories returns a boolean if a field has been set.

### GetServiceAreas

`func (o *SearchAlissServicesFiltersParameter) GetServiceAreas() []AlissServiceAreasFilter`

GetServiceAreas returns the ServiceAreas field if non-nil, zero value otherwise.

### GetServiceAreasOk

`func (o *SearchAlissServicesFiltersParameter) GetServiceAreasOk() (*[]AlissServiceAreasFilter, bool)`

GetServiceAreasOk returns a tuple with the ServiceAreas field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceAreas

`func (o *SearchAlissServicesFiltersParameter) SetServiceAreas(v []AlissServiceAreasFilter)`

SetServiceAreas sets ServiceAreas field to given value.

### HasServiceAreas

`func (o *SearchAlissServicesFiltersParameter) HasServiceAreas() bool`

HasServiceAreas returns a boolean if a field has been set.

### GetLocations

`func (o *SearchAlissServicesFiltersParameter) GetLocations() []AlissLocationsFilter`

GetLocations returns the Locations field if non-nil, zero value otherwise.

### GetLocationsOk

`func (o *SearchAlissServicesFiltersParameter) GetLocationsOk() (*[]AlissLocationsFilter, bool)`

GetLocationsOk returns a tuple with the Locations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocations

`func (o *SearchAlissServicesFiltersParameter) SetLocations(v []AlissLocationsFilter)`

SetLocations sets Locations field to given value.

### HasLocations

`func (o *SearchAlissServicesFiltersParameter) HasLocations() bool`

HasLocations returns a boolean if a field has been set.

### GetAccessibilityFeatures

`func (o *SearchAlissServicesFiltersParameter) GetAccessibilityFeatures() []AlissAccessibilityFeaturesFilter`

GetAccessibilityFeatures returns the AccessibilityFeatures field if non-nil, zero value otherwise.

### GetAccessibilityFeaturesOk

`func (o *SearchAlissServicesFiltersParameter) GetAccessibilityFeaturesOk() (*[]AlissAccessibilityFeaturesFilter, bool)`

GetAccessibilityFeaturesOk returns a tuple with the AccessibilityFeatures field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessibilityFeatures

`func (o *SearchAlissServicesFiltersParameter) SetAccessibilityFeatures(v []AlissAccessibilityFeaturesFilter)`

SetAccessibilityFeatures sets AccessibilityFeatures field to given value.

### HasAccessibilityFeatures

`func (o *SearchAlissServicesFiltersParameter) HasAccessibilityFeatures() bool`

HasAccessibilityFeatures returns a boolean if a field has been set.

### GetCommunityGroups

`func (o *SearchAlissServicesFiltersParameter) GetCommunityGroups() []AlissCommunityGroupsFilter`

GetCommunityGroups returns the CommunityGroups field if non-nil, zero value otherwise.

### GetCommunityGroupsOk

`func (o *SearchAlissServicesFiltersParameter) GetCommunityGroupsOk() (*[]AlissCommunityGroupsFilter, bool)`

GetCommunityGroupsOk returns a tuple with the CommunityGroups field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCommunityGroups

`func (o *SearchAlissServicesFiltersParameter) SetCommunityGroups(v []AlissCommunityGroupsFilter)`

SetCommunityGroups sets CommunityGroups field to given value.

### HasCommunityGroups

`func (o *SearchAlissServicesFiltersParameter) HasCommunityGroups() bool`

HasCommunityGroups returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


