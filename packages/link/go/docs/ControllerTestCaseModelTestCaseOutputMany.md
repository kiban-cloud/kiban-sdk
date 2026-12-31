# ControllerTestCaseModelTestCaseOutputMany

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | Pointer to **string** |  | [optional] 
**Default** | Pointer to **bool** | Default marca el caso que sandbox responde cuando no se indica testCaseId. | [optional] 
**HttpCode** | Pointer to **int32** | HttpCode es el código HTTP con el que sandbox responde este caso (200: la consulta sale bien). | [optional] 
**Id** | Pointer to **string** |  | [optional] 
**Matchers** | Pointer to [**[]DomainTestCaseModelTestCaseMatcher**](DomainTestCaseModelTestCaseMatcher.md) | Matchers son los datos de la consulta con los que el caso responde sin mandar su id. | [optional] 
**ModifiedAt** | Pointer to **string** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Origin** | Pointer to **string** |  | [optional] 
**Service** | Pointer to **string** |  | [optional] 
**Status** | Pointer to **string** | Status es el status de la respuesta de sandbox con este caso; vacío equivale a SUCCESS. | [optional] 
**SubService** | Pointer to **string** |  | [optional] 

## Methods

### NewControllerTestCaseModelTestCaseOutputMany

`func NewControllerTestCaseModelTestCaseOutputMany() *ControllerTestCaseModelTestCaseOutputMany`

NewControllerTestCaseModelTestCaseOutputMany instantiates a new ControllerTestCaseModelTestCaseOutputMany object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewControllerTestCaseModelTestCaseOutputManyWithDefaults

`func NewControllerTestCaseModelTestCaseOutputManyWithDefaults() *ControllerTestCaseModelTestCaseOutputMany`

NewControllerTestCaseModelTestCaseOutputManyWithDefaults instantiates a new ControllerTestCaseModelTestCaseOutputMany object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCreatedAt

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *ControllerTestCaseModelTestCaseOutputMany) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *ControllerTestCaseModelTestCaseOutputMany) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetDefault

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetDefault() bool`

GetDefault returns the Default field if non-nil, zero value otherwise.

### GetDefaultOk

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetDefaultOk() (*bool, bool)`

GetDefaultOk returns a tuple with the Default field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDefault

`func (o *ControllerTestCaseModelTestCaseOutputMany) SetDefault(v bool)`

SetDefault sets Default field to given value.

### HasDefault

`func (o *ControllerTestCaseModelTestCaseOutputMany) HasDefault() bool`

HasDefault returns a boolean if a field has been set.

### GetHttpCode

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetHttpCode() int32`

GetHttpCode returns the HttpCode field if non-nil, zero value otherwise.

### GetHttpCodeOk

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetHttpCodeOk() (*int32, bool)`

GetHttpCodeOk returns a tuple with the HttpCode field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHttpCode

`func (o *ControllerTestCaseModelTestCaseOutputMany) SetHttpCode(v int32)`

SetHttpCode sets HttpCode field to given value.

### HasHttpCode

`func (o *ControllerTestCaseModelTestCaseOutputMany) HasHttpCode() bool`

HasHttpCode returns a boolean if a field has been set.

### GetId

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *ControllerTestCaseModelTestCaseOutputMany) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *ControllerTestCaseModelTestCaseOutputMany) HasId() bool`

HasId returns a boolean if a field has been set.

### GetMatchers

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetMatchers() []DomainTestCaseModelTestCaseMatcher`

GetMatchers returns the Matchers field if non-nil, zero value otherwise.

### GetMatchersOk

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetMatchersOk() (*[]DomainTestCaseModelTestCaseMatcher, bool)`

GetMatchersOk returns a tuple with the Matchers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMatchers

`func (o *ControllerTestCaseModelTestCaseOutputMany) SetMatchers(v []DomainTestCaseModelTestCaseMatcher)`

SetMatchers sets Matchers field to given value.

### HasMatchers

`func (o *ControllerTestCaseModelTestCaseOutputMany) HasMatchers() bool`

HasMatchers returns a boolean if a field has been set.

### SetMatchersNil

`func (o *ControllerTestCaseModelTestCaseOutputMany) SetMatchersNil(b bool)`

 SetMatchersNil sets the value for Matchers to be an explicit nil

### UnsetMatchers
`func (o *ControllerTestCaseModelTestCaseOutputMany) UnsetMatchers()`

UnsetMatchers ensures that no value is present for Matchers, not even an explicit nil
### GetModifiedAt

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetModifiedAt() string`

GetModifiedAt returns the ModifiedAt field if non-nil, zero value otherwise.

### GetModifiedAtOk

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetModifiedAtOk() (*string, bool)`

GetModifiedAtOk returns a tuple with the ModifiedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModifiedAt

`func (o *ControllerTestCaseModelTestCaseOutputMany) SetModifiedAt(v string)`

SetModifiedAt sets ModifiedAt field to given value.

### HasModifiedAt

`func (o *ControllerTestCaseModelTestCaseOutputMany) HasModifiedAt() bool`

HasModifiedAt returns a boolean if a field has been set.

### GetName

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ControllerTestCaseModelTestCaseOutputMany) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *ControllerTestCaseModelTestCaseOutputMany) HasName() bool`

HasName returns a boolean if a field has been set.

### GetOrigin

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetOrigin() string`

GetOrigin returns the Origin field if non-nil, zero value otherwise.

### GetOriginOk

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetOriginOk() (*string, bool)`

GetOriginOk returns a tuple with the Origin field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOrigin

`func (o *ControllerTestCaseModelTestCaseOutputMany) SetOrigin(v string)`

SetOrigin sets Origin field to given value.

### HasOrigin

`func (o *ControllerTestCaseModelTestCaseOutputMany) HasOrigin() bool`

HasOrigin returns a boolean if a field has been set.

### GetService

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetService() string`

GetService returns the Service field if non-nil, zero value otherwise.

### GetServiceOk

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetServiceOk() (*string, bool)`

GetServiceOk returns a tuple with the Service field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetService

`func (o *ControllerTestCaseModelTestCaseOutputMany) SetService(v string)`

SetService sets Service field to given value.

### HasService

`func (o *ControllerTestCaseModelTestCaseOutputMany) HasService() bool`

HasService returns a boolean if a field has been set.

### GetStatus

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *ControllerTestCaseModelTestCaseOutputMany) SetStatus(v string)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *ControllerTestCaseModelTestCaseOutputMany) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetSubService

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetSubService() string`

GetSubService returns the SubService field if non-nil, zero value otherwise.

### GetSubServiceOk

`func (o *ControllerTestCaseModelTestCaseOutputMany) GetSubServiceOk() (*string, bool)`

GetSubServiceOk returns a tuple with the SubService field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSubService

`func (o *ControllerTestCaseModelTestCaseOutputMany) SetSubService(v string)`

SetSubService sets SubService field to given value.

### HasSubService

`func (o *ControllerTestCaseModelTestCaseOutputMany) HasSubService() bool`

HasSubService returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


