

# ControllerWorkflooModelExecute


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**callbackSecret** | **String** | Opcional, de 32 a 256 caracteres. Con él, cada aviso al callbackUrl llega firmado en la cabecera X-Kiban-Signature: \&quot;sha256&#x3D;\&quot; seguido del HMAC-SHA256 en hexadecimal de X-Kiban-Timestamp, un punto y el cuerpo tal como llegó, con este secreto como llave. Descarta los avisos cuyo X-Kiban-Timestamp tenga más de 5 minutos. Sin secreto, el aviso llega sin firma. |  [optional] |
|**callbackUrl** | **String** | URL https a la que se avisa cada cambio de estado de la ejecución, con el mismo cuerpo que regresa GET /api/v1/workfloo/status/{id}. |  [optional] |
|**callbackXApiKey** | **String** | Opcional. Viaja tal cual en la cabecera x-api-key de cada aviso al callbackUrl. |  [optional] |
|**document** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**form** | **Map&lt;String, Object&gt;** |  |  [optional] |
|**idWorkflooDefinition** | **String** |  |  |
|**scenarioId** | **String** |  |  [optional] |



