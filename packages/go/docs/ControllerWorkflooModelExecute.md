# ControllerWorkflooModelExecute

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CallbackSecret** | Pointer to **string** | Opcional, de 32 a 256 caracteres. Con él, cada aviso al callbackUrl llega firmado en la cabecera X-Kiban-Signature: \&quot;sha256&#x3D;\&quot; seguido del HMAC-SHA256 en hexadecimal de X-Kiban-Timestamp, un punto y el cuerpo tal como llegó, con este secreto como llave. Descarta los avisos cuyo X-Kiban-Timestamp tenga más de 5 minutos. Sin secreto, el aviso llega sin firma. | [optional] 
**CallbackUrl** | Pointer to **string** | URL https a la que se avisa cada cambio de estado de la ejecución, con el mismo cuerpo que regresa GET /api/v1/workfloo/status/{id}. | [optional] 
**CallbackXApiKey** | Pointer to **string** | Opcional. Viaja tal cual en la cabecera x-api-key de cada aviso al callbackUrl. | [optional] 
**Document** | Pointer to **map[string]interface{}** |  | [optional] 
**Form** | Pointer to **map[string]interface{}** |  | [optional] 
**IdWorkflooDefinition** | **string** |  | 
**ScenarioId** | Pointer to **string** |  | [optional] 

## Methods

### NewControllerWorkflooModelExecute

`func NewControllerWorkflooModelExecute(idWorkflooDefinition string, ) *ControllerWorkflooModelExecute`

NewControllerWorkflooModelExecute instantiates a new ControllerWorkflooModelExecute object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewControllerWorkflooModelExecuteWithDefaults

`func NewControllerWorkflooModelExecuteWithDefaults() *ControllerWorkflooModelExecute`

NewControllerWorkflooModelExecuteWithDefaults instantiates a new ControllerWorkflooModelExecute object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCallbackSecret

`func (o *ControllerWorkflooModelExecute) GetCallbackSecret() string`

GetCallbackSecret returns the CallbackSecret field if non-nil, zero value otherwise.

### GetCallbackSecretOk

`func (o *ControllerWorkflooModelExecute) GetCallbackSecretOk() (*string, bool)`

GetCallbackSecretOk returns a tuple with the CallbackSecret field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCallbackSecret

`func (o *ControllerWorkflooModelExecute) SetCallbackSecret(v string)`

SetCallbackSecret sets CallbackSecret field to given value.

### HasCallbackSecret

`func (o *ControllerWorkflooModelExecute) HasCallbackSecret() bool`

HasCallbackSecret returns a boolean if a field has been set.

### GetCallbackUrl

`func (o *ControllerWorkflooModelExecute) GetCallbackUrl() string`

GetCallbackUrl returns the CallbackUrl field if non-nil, zero value otherwise.

### GetCallbackUrlOk

`func (o *ControllerWorkflooModelExecute) GetCallbackUrlOk() (*string, bool)`

GetCallbackUrlOk returns a tuple with the CallbackUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCallbackUrl

`func (o *ControllerWorkflooModelExecute) SetCallbackUrl(v string)`

SetCallbackUrl sets CallbackUrl field to given value.

### HasCallbackUrl

`func (o *ControllerWorkflooModelExecute) HasCallbackUrl() bool`

HasCallbackUrl returns a boolean if a field has been set.

### GetCallbackXApiKey

`func (o *ControllerWorkflooModelExecute) GetCallbackXApiKey() string`

GetCallbackXApiKey returns the CallbackXApiKey field if non-nil, zero value otherwise.

### GetCallbackXApiKeyOk

`func (o *ControllerWorkflooModelExecute) GetCallbackXApiKeyOk() (*string, bool)`

GetCallbackXApiKeyOk returns a tuple with the CallbackXApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCallbackXApiKey

`func (o *ControllerWorkflooModelExecute) SetCallbackXApiKey(v string)`

SetCallbackXApiKey sets CallbackXApiKey field to given value.

### HasCallbackXApiKey

`func (o *ControllerWorkflooModelExecute) HasCallbackXApiKey() bool`

HasCallbackXApiKey returns a boolean if a field has been set.

### GetDocument

`func (o *ControllerWorkflooModelExecute) GetDocument() map[string]interface{}`

GetDocument returns the Document field if non-nil, zero value otherwise.

### GetDocumentOk

`func (o *ControllerWorkflooModelExecute) GetDocumentOk() (*map[string]interface{}, bool)`

GetDocumentOk returns a tuple with the Document field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocument

`func (o *ControllerWorkflooModelExecute) SetDocument(v map[string]interface{})`

SetDocument sets Document field to given value.

### HasDocument

`func (o *ControllerWorkflooModelExecute) HasDocument() bool`

HasDocument returns a boolean if a field has been set.

### SetDocumentNil

`func (o *ControllerWorkflooModelExecute) SetDocumentNil(b bool)`

 SetDocumentNil sets the value for Document to be an explicit nil

### UnsetDocument
`func (o *ControllerWorkflooModelExecute) UnsetDocument()`

UnsetDocument ensures that no value is present for Document, not even an explicit nil
### GetForm

`func (o *ControllerWorkflooModelExecute) GetForm() map[string]interface{}`

GetForm returns the Form field if non-nil, zero value otherwise.

### GetFormOk

`func (o *ControllerWorkflooModelExecute) GetFormOk() (*map[string]interface{}, bool)`

GetFormOk returns a tuple with the Form field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetForm

`func (o *ControllerWorkflooModelExecute) SetForm(v map[string]interface{})`

SetForm sets Form field to given value.

### HasForm

`func (o *ControllerWorkflooModelExecute) HasForm() bool`

HasForm returns a boolean if a field has been set.

### SetFormNil

`func (o *ControllerWorkflooModelExecute) SetFormNil(b bool)`

 SetFormNil sets the value for Form to be an explicit nil

### UnsetForm
`func (o *ControllerWorkflooModelExecute) UnsetForm()`

UnsetForm ensures that no value is present for Form, not even an explicit nil
### GetIdWorkflooDefinition

`func (o *ControllerWorkflooModelExecute) GetIdWorkflooDefinition() string`

GetIdWorkflooDefinition returns the IdWorkflooDefinition field if non-nil, zero value otherwise.

### GetIdWorkflooDefinitionOk

`func (o *ControllerWorkflooModelExecute) GetIdWorkflooDefinitionOk() (*string, bool)`

GetIdWorkflooDefinitionOk returns a tuple with the IdWorkflooDefinition field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdWorkflooDefinition

`func (o *ControllerWorkflooModelExecute) SetIdWorkflooDefinition(v string)`

SetIdWorkflooDefinition sets IdWorkflooDefinition field to given value.


### GetScenarioId

`func (o *ControllerWorkflooModelExecute) GetScenarioId() string`

GetScenarioId returns the ScenarioId field if non-nil, zero value otherwise.

### GetScenarioIdOk

`func (o *ControllerWorkflooModelExecute) GetScenarioIdOk() (*string, bool)`

GetScenarioIdOk returns a tuple with the ScenarioId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetScenarioId

`func (o *ControllerWorkflooModelExecute) SetScenarioId(v string)`

SetScenarioId sets ScenarioId field to given value.

### HasScenarioId

`func (o *ControllerWorkflooModelExecute) HasScenarioId() bool`

HasScenarioId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


