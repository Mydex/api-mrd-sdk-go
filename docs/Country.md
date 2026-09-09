# Country

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | [**CountryName**](CountryName.md) |  | 
**Cca2** | **NullableString** |  | 
**Cca3** | **NullableString** |  | 
**Ccn3** | **NullableString** |  | 
**Independent** | **NullableInt32** | Whether the country is independent. The current database response serializes this as 0 or 1. | 
**Status** | **NullableString** |  | 
**UnMember** | **NullableInt32** | Whether the country is a United Nations member. The current database response serializes this as 0 or 1. | 
**Capital** | **[]string** |  | 
**AltSpellings** | **[]string** |  | 
**Region** | **NullableString** |  | 
**Subregion** | **NullableString** |  | 
**Languages** | **map[string]string** | Language codes mapped to language names. | 
**Landlocked** | **NullableInt32** | Whether the country is landlocked. The current database response serializes this as 0 or 1. | 
**Area** | **NullableFloat64** |  | 
**Demonyms** | [**map[string]CountryDemonym**](CountryDemonym.md) |  | 
**Translations** | [**map[string]CountryTranslation**](CountryTranslation.md) |  | 
**Flag** | **NullableString** |  | 
**Maps** | [**CountryMaps**](CountryMaps.md) |  | 
**Population** | **NullableInt64** |  | 
**Gini** | **map[string]float64** | Gini coefficient values keyed by year. Countries without Gini data return an empty object. | 
**Fifa** | **NullableString** | FIFA country code. The source may also return an empty string. | 
**Car** | [**CountryCar**](CountryCar.md) |  | 
**Timezones** | **[]string** |  | 
**Continents** | **[]string** |  | 
**Flags** | [**CountryFlags**](CountryFlags.md) |  | 
**CoatOfArms** | [**CountryCoatOfArms**](CountryCoatOfArms.md) |  | 
**StartOfWeek** | **NullableString** |  | 
**CapitalInfo** | [**CountryCapitalInfo**](CountryCapitalInfo.md) |  | 
**PostalCode** | [**CountryPostalCode**](CountryPostalCode.md) |  | 
**Currencies** | [**map[string]CountryCurrency**](CountryCurrency.md) |  | 
**Idd** | [**CountryIdd**](CountryIdd.md) |  | 

## Methods

### NewCountry

`func NewCountry(name CountryName, cca2 NullableString, cca3 NullableString, ccn3 NullableString, independent NullableInt32, status NullableString, unMember NullableInt32, capital []string, altSpellings []string, region NullableString, subregion NullableString, languages map[string]string, landlocked NullableInt32, area NullableFloat64, demonyms map[string]CountryDemonym, translations map[string]CountryTranslation, flag NullableString, maps CountryMaps, population NullableInt64, gini map[string]float64, fifa NullableString, car CountryCar, timezones []string, continents []string, flags CountryFlags, coatOfArms CountryCoatOfArms, startOfWeek NullableString, capitalInfo CountryCapitalInfo, postalCode CountryPostalCode, currencies map[string]CountryCurrency, idd CountryIdd, ) *Country`

NewCountry instantiates a new Country object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCountryWithDefaults

`func NewCountryWithDefaults() *Country`

NewCountryWithDefaults instantiates a new Country object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *Country) GetName() CountryName`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Country) GetNameOk() (*CountryName, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Country) SetName(v CountryName)`

SetName sets Name field to given value.


### GetCca2

`func (o *Country) GetCca2() string`

GetCca2 returns the Cca2 field if non-nil, zero value otherwise.

### GetCca2Ok

`func (o *Country) GetCca2Ok() (*string, bool)`

GetCca2Ok returns a tuple with the Cca2 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCca2

`func (o *Country) SetCca2(v string)`

SetCca2 sets Cca2 field to given value.


### SetCca2Nil

`func (o *Country) SetCca2Nil(b bool)`

 SetCca2Nil sets the value for Cca2 to be an explicit nil

### UnsetCca2
`func (o *Country) UnsetCca2()`

UnsetCca2 ensures that no value is present for Cca2, not even an explicit nil
### GetCca3

`func (o *Country) GetCca3() string`

GetCca3 returns the Cca3 field if non-nil, zero value otherwise.

### GetCca3Ok

`func (o *Country) GetCca3Ok() (*string, bool)`

GetCca3Ok returns a tuple with the Cca3 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCca3

`func (o *Country) SetCca3(v string)`

SetCca3 sets Cca3 field to given value.


### SetCca3Nil

`func (o *Country) SetCca3Nil(b bool)`

 SetCca3Nil sets the value for Cca3 to be an explicit nil

### UnsetCca3
`func (o *Country) UnsetCca3()`

UnsetCca3 ensures that no value is present for Cca3, not even an explicit nil
### GetCcn3

`func (o *Country) GetCcn3() string`

GetCcn3 returns the Ccn3 field if non-nil, zero value otherwise.

### GetCcn3Ok

`func (o *Country) GetCcn3Ok() (*string, bool)`

GetCcn3Ok returns a tuple with the Ccn3 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCcn3

`func (o *Country) SetCcn3(v string)`

SetCcn3 sets Ccn3 field to given value.


### SetCcn3Nil

`func (o *Country) SetCcn3Nil(b bool)`

 SetCcn3Nil sets the value for Ccn3 to be an explicit nil

### UnsetCcn3
`func (o *Country) UnsetCcn3()`

UnsetCcn3 ensures that no value is present for Ccn3, not even an explicit nil
### GetIndependent

`func (o *Country) GetIndependent() int32`

GetIndependent returns the Independent field if non-nil, zero value otherwise.

### GetIndependentOk

`func (o *Country) GetIndependentOk() (*int32, bool)`

GetIndependentOk returns a tuple with the Independent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndependent

`func (o *Country) SetIndependent(v int32)`

SetIndependent sets Independent field to given value.


### SetIndependentNil

`func (o *Country) SetIndependentNil(b bool)`

 SetIndependentNil sets the value for Independent to be an explicit nil

### UnsetIndependent
`func (o *Country) UnsetIndependent()`

UnsetIndependent ensures that no value is present for Independent, not even an explicit nil
### GetStatus

`func (o *Country) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *Country) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *Country) SetStatus(v string)`

SetStatus sets Status field to given value.


### SetStatusNil

`func (o *Country) SetStatusNil(b bool)`

 SetStatusNil sets the value for Status to be an explicit nil

### UnsetStatus
`func (o *Country) UnsetStatus()`

UnsetStatus ensures that no value is present for Status, not even an explicit nil
### GetUnMember

`func (o *Country) GetUnMember() int32`

GetUnMember returns the UnMember field if non-nil, zero value otherwise.

### GetUnMemberOk

`func (o *Country) GetUnMemberOk() (*int32, bool)`

GetUnMemberOk returns a tuple with the UnMember field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUnMember

`func (o *Country) SetUnMember(v int32)`

SetUnMember sets UnMember field to given value.


### SetUnMemberNil

`func (o *Country) SetUnMemberNil(b bool)`

 SetUnMemberNil sets the value for UnMember to be an explicit nil

### UnsetUnMember
`func (o *Country) UnsetUnMember()`

UnsetUnMember ensures that no value is present for UnMember, not even an explicit nil
### GetCapital

`func (o *Country) GetCapital() []string`

GetCapital returns the Capital field if non-nil, zero value otherwise.

### GetCapitalOk

`func (o *Country) GetCapitalOk() (*[]string, bool)`

GetCapitalOk returns a tuple with the Capital field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapital

`func (o *Country) SetCapital(v []string)`

SetCapital sets Capital field to given value.


### GetAltSpellings

`func (o *Country) GetAltSpellings() []string`

GetAltSpellings returns the AltSpellings field if non-nil, zero value otherwise.

### GetAltSpellingsOk

`func (o *Country) GetAltSpellingsOk() (*[]string, bool)`

GetAltSpellingsOk returns a tuple with the AltSpellings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAltSpellings

`func (o *Country) SetAltSpellings(v []string)`

SetAltSpellings sets AltSpellings field to given value.


### GetRegion

`func (o *Country) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *Country) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *Country) SetRegion(v string)`

SetRegion sets Region field to given value.


### SetRegionNil

`func (o *Country) SetRegionNil(b bool)`

 SetRegionNil sets the value for Region to be an explicit nil

### UnsetRegion
`func (o *Country) UnsetRegion()`

UnsetRegion ensures that no value is present for Region, not even an explicit nil
### GetSubregion

`func (o *Country) GetSubregion() string`

GetSubregion returns the Subregion field if non-nil, zero value otherwise.

### GetSubregionOk

`func (o *Country) GetSubregionOk() (*string, bool)`

GetSubregionOk returns a tuple with the Subregion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubregion

`func (o *Country) SetSubregion(v string)`

SetSubregion sets Subregion field to given value.


### SetSubregionNil

`func (o *Country) SetSubregionNil(b bool)`

 SetSubregionNil sets the value for Subregion to be an explicit nil

### UnsetSubregion
`func (o *Country) UnsetSubregion()`

UnsetSubregion ensures that no value is present for Subregion, not even an explicit nil
### GetLanguages

`func (o *Country) GetLanguages() map[string]string`

GetLanguages returns the Languages field if non-nil, zero value otherwise.

### GetLanguagesOk

`func (o *Country) GetLanguagesOk() (*map[string]string, bool)`

GetLanguagesOk returns a tuple with the Languages field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLanguages

`func (o *Country) SetLanguages(v map[string]string)`

SetLanguages sets Languages field to given value.


### GetLandlocked

`func (o *Country) GetLandlocked() int32`

GetLandlocked returns the Landlocked field if non-nil, zero value otherwise.

### GetLandlockedOk

`func (o *Country) GetLandlockedOk() (*int32, bool)`

GetLandlockedOk returns a tuple with the Landlocked field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLandlocked

`func (o *Country) SetLandlocked(v int32)`

SetLandlocked sets Landlocked field to given value.


### SetLandlockedNil

`func (o *Country) SetLandlockedNil(b bool)`

 SetLandlockedNil sets the value for Landlocked to be an explicit nil

### UnsetLandlocked
`func (o *Country) UnsetLandlocked()`

UnsetLandlocked ensures that no value is present for Landlocked, not even an explicit nil
### GetArea

`func (o *Country) GetArea() float64`

GetArea returns the Area field if non-nil, zero value otherwise.

### GetAreaOk

`func (o *Country) GetAreaOk() (*float64, bool)`

GetAreaOk returns a tuple with the Area field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetArea

`func (o *Country) SetArea(v float64)`

SetArea sets Area field to given value.


### SetAreaNil

`func (o *Country) SetAreaNil(b bool)`

 SetAreaNil sets the value for Area to be an explicit nil

### UnsetArea
`func (o *Country) UnsetArea()`

UnsetArea ensures that no value is present for Area, not even an explicit nil
### GetDemonyms

`func (o *Country) GetDemonyms() map[string]CountryDemonym`

GetDemonyms returns the Demonyms field if non-nil, zero value otherwise.

### GetDemonymsOk

`func (o *Country) GetDemonymsOk() (*map[string]CountryDemonym, bool)`

GetDemonymsOk returns a tuple with the Demonyms field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDemonyms

`func (o *Country) SetDemonyms(v map[string]CountryDemonym)`

SetDemonyms sets Demonyms field to given value.


### GetTranslations

`func (o *Country) GetTranslations() map[string]CountryTranslation`

GetTranslations returns the Translations field if non-nil, zero value otherwise.

### GetTranslationsOk

`func (o *Country) GetTranslationsOk() (*map[string]CountryTranslation, bool)`

GetTranslationsOk returns a tuple with the Translations field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTranslations

`func (o *Country) SetTranslations(v map[string]CountryTranslation)`

SetTranslations sets Translations field to given value.


### GetFlag

`func (o *Country) GetFlag() string`

GetFlag returns the Flag field if non-nil, zero value otherwise.

### GetFlagOk

`func (o *Country) GetFlagOk() (*string, bool)`

GetFlagOk returns a tuple with the Flag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlag

`func (o *Country) SetFlag(v string)`

SetFlag sets Flag field to given value.


### SetFlagNil

`func (o *Country) SetFlagNil(b bool)`

 SetFlagNil sets the value for Flag to be an explicit nil

### UnsetFlag
`func (o *Country) UnsetFlag()`

UnsetFlag ensures that no value is present for Flag, not even an explicit nil
### GetMaps

`func (o *Country) GetMaps() CountryMaps`

GetMaps returns the Maps field if non-nil, zero value otherwise.

### GetMapsOk

`func (o *Country) GetMapsOk() (*CountryMaps, bool)`

GetMapsOk returns a tuple with the Maps field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaps

`func (o *Country) SetMaps(v CountryMaps)`

SetMaps sets Maps field to given value.


### GetPopulation

`func (o *Country) GetPopulation() int64`

GetPopulation returns the Population field if non-nil, zero value otherwise.

### GetPopulationOk

`func (o *Country) GetPopulationOk() (*int64, bool)`

GetPopulationOk returns a tuple with the Population field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPopulation

`func (o *Country) SetPopulation(v int64)`

SetPopulation sets Population field to given value.


### SetPopulationNil

`func (o *Country) SetPopulationNil(b bool)`

 SetPopulationNil sets the value for Population to be an explicit nil

### UnsetPopulation
`func (o *Country) UnsetPopulation()`

UnsetPopulation ensures that no value is present for Population, not even an explicit nil
### GetGini

`func (o *Country) GetGini() map[string]float64`

GetGini returns the Gini field if non-nil, zero value otherwise.

### GetGiniOk

`func (o *Country) GetGiniOk() (*map[string]float64, bool)`

GetGiniOk returns a tuple with the Gini field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGini

`func (o *Country) SetGini(v map[string]float64)`

SetGini sets Gini field to given value.


### GetFifa

`func (o *Country) GetFifa() string`

GetFifa returns the Fifa field if non-nil, zero value otherwise.

### GetFifaOk

`func (o *Country) GetFifaOk() (*string, bool)`

GetFifaOk returns a tuple with the Fifa field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFifa

`func (o *Country) SetFifa(v string)`

SetFifa sets Fifa field to given value.


### SetFifaNil

`func (o *Country) SetFifaNil(b bool)`

 SetFifaNil sets the value for Fifa to be an explicit nil

### UnsetFifa
`func (o *Country) UnsetFifa()`

UnsetFifa ensures that no value is present for Fifa, not even an explicit nil
### GetCar

`func (o *Country) GetCar() CountryCar`

GetCar returns the Car field if non-nil, zero value otherwise.

### GetCarOk

`func (o *Country) GetCarOk() (*CountryCar, bool)`

GetCarOk returns a tuple with the Car field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCar

`func (o *Country) SetCar(v CountryCar)`

SetCar sets Car field to given value.


### GetTimezones

`func (o *Country) GetTimezones() []string`

GetTimezones returns the Timezones field if non-nil, zero value otherwise.

### GetTimezonesOk

`func (o *Country) GetTimezonesOk() (*[]string, bool)`

GetTimezonesOk returns a tuple with the Timezones field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimezones

`func (o *Country) SetTimezones(v []string)`

SetTimezones sets Timezones field to given value.


### GetContinents

`func (o *Country) GetContinents() []string`

GetContinents returns the Continents field if non-nil, zero value otherwise.

### GetContinentsOk

`func (o *Country) GetContinentsOk() (*[]string, bool)`

GetContinentsOk returns a tuple with the Continents field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContinents

`func (o *Country) SetContinents(v []string)`

SetContinents sets Continents field to given value.


### GetFlags

`func (o *Country) GetFlags() CountryFlags`

GetFlags returns the Flags field if non-nil, zero value otherwise.

### GetFlagsOk

`func (o *Country) GetFlagsOk() (*CountryFlags, bool)`

GetFlagsOk returns a tuple with the Flags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFlags

`func (o *Country) SetFlags(v CountryFlags)`

SetFlags sets Flags field to given value.


### GetCoatOfArms

`func (o *Country) GetCoatOfArms() CountryCoatOfArms`

GetCoatOfArms returns the CoatOfArms field if non-nil, zero value otherwise.

### GetCoatOfArmsOk

`func (o *Country) GetCoatOfArmsOk() (*CountryCoatOfArms, bool)`

GetCoatOfArmsOk returns a tuple with the CoatOfArms field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCoatOfArms

`func (o *Country) SetCoatOfArms(v CountryCoatOfArms)`

SetCoatOfArms sets CoatOfArms field to given value.


### GetStartOfWeek

`func (o *Country) GetStartOfWeek() string`

GetStartOfWeek returns the StartOfWeek field if non-nil, zero value otherwise.

### GetStartOfWeekOk

`func (o *Country) GetStartOfWeekOk() (*string, bool)`

GetStartOfWeekOk returns a tuple with the StartOfWeek field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartOfWeek

`func (o *Country) SetStartOfWeek(v string)`

SetStartOfWeek sets StartOfWeek field to given value.


### SetStartOfWeekNil

`func (o *Country) SetStartOfWeekNil(b bool)`

 SetStartOfWeekNil sets the value for StartOfWeek to be an explicit nil

### UnsetStartOfWeek
`func (o *Country) UnsetStartOfWeek()`

UnsetStartOfWeek ensures that no value is present for StartOfWeek, not even an explicit nil
### GetCapitalInfo

`func (o *Country) GetCapitalInfo() CountryCapitalInfo`

GetCapitalInfo returns the CapitalInfo field if non-nil, zero value otherwise.

### GetCapitalInfoOk

`func (o *Country) GetCapitalInfoOk() (*CountryCapitalInfo, bool)`

GetCapitalInfoOk returns a tuple with the CapitalInfo field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapitalInfo

`func (o *Country) SetCapitalInfo(v CountryCapitalInfo)`

SetCapitalInfo sets CapitalInfo field to given value.


### GetPostalCode

`func (o *Country) GetPostalCode() CountryPostalCode`

GetPostalCode returns the PostalCode field if non-nil, zero value otherwise.

### GetPostalCodeOk

`func (o *Country) GetPostalCodeOk() (*CountryPostalCode, bool)`

GetPostalCodeOk returns a tuple with the PostalCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPostalCode

`func (o *Country) SetPostalCode(v CountryPostalCode)`

SetPostalCode sets PostalCode field to given value.


### GetCurrencies

`func (o *Country) GetCurrencies() map[string]CountryCurrency`

GetCurrencies returns the Currencies field if non-nil, zero value otherwise.

### GetCurrenciesOk

`func (o *Country) GetCurrenciesOk() (*map[string]CountryCurrency, bool)`

GetCurrenciesOk returns a tuple with the Currencies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrencies

`func (o *Country) SetCurrencies(v map[string]CountryCurrency)`

SetCurrencies sets Currencies field to given value.


### GetIdd

`func (o *Country) GetIdd() CountryIdd`

GetIdd returns the Idd field if non-nil, zero value otherwise.

### GetIddOk

`func (o *Country) GetIddOk() (*CountryIdd, bool)`

GetIddOk returns a tuple with the Idd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdd

`func (o *Country) SetIdd(v CountryIdd)`

SetIdd sets Idd field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


