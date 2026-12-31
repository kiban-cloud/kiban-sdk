# Kiban.Workfloo.Model.ControllerWorkflooModelExecute

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IdWorkflooDefinition** | **string** |  | 
**CallbackSecret** | **string** | Opcional, de 32 a 256 caracteres. Con él, cada aviso al callbackUrl llega firmado en la cabecera X-Kiban-Signature: \&quot;sha256&#x3D;\&quot; seguido del HMAC-SHA256 en hexadecimal de X-Kiban-Timestamp, un punto y el cuerpo tal como llegó, con este secreto como llave. Descarta los avisos cuyo X-Kiban-Timestamp tenga más de 5 minutos. Sin secreto, el aviso llega sin firma. | [optional] 
**CallbackUrl** | **string** | URL https a la que se avisa cada cambio de estado de la ejecución, con el mismo cuerpo que regresa GET /api/v1/workfloo/status/{id}. | [optional] 
**CallbackXApiKey** | **string** | Opcional. Viaja tal cual en la cabecera x-api-key de cada aviso al callbackUrl. | [optional] 
**Document** | **Dictionary&lt;string, Object&gt;** |  | [optional] 
**Form** | **Dictionary&lt;string, Object&gt;** |  | [optional] 
**ScenarioId** | **string** |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

