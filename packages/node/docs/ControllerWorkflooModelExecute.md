# ControllerWorkflooModelExecute


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**callbackSecret** | **string** | Opcional, de 32 a 256 caracteres. Con él, cada aviso al callbackUrl llega firmado en la cabecera X-Kiban-Signature: \&quot;sha256&#x3D;\&quot; seguido del HMAC-SHA256 en hexadecimal de X-Kiban-Timestamp, un punto y el cuerpo tal como llegó, con este secreto como llave. Descarta los avisos cuyo X-Kiban-Timestamp tenga más de 5 minutos. Sin secreto, el aviso llega sin firma. | [optional] [default to undefined]
**callbackUrl** | **string** | URL https a la que se avisa cada cambio de estado de la ejecución, con el mismo cuerpo que regresa GET /api/v1/workfloo/status/{id}. | [optional] [default to undefined]
**callbackXApiKey** | **string** | Opcional. Viaja tal cual en la cabecera x-api-key de cada aviso al callbackUrl. | [optional] [default to undefined]
**document** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**form** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**idWorkflooDefinition** | **string** |  | [default to undefined]
**scenarioId** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ControllerWorkflooModelExecute } from '@kiban/workfloo';

const instance: ControllerWorkflooModelExecute = {
    callbackSecret,
    callbackUrl,
    callbackXApiKey,
    document,
    form,
    idWorkflooDefinition,
    scenarioId,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
