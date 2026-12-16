# ControllerWorkflooModelExecute


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**callback_secret** | **str** | Opcional, de 32 a 256 caracteres. Con él, cada aviso al callbackUrl llega firmado en la cabecera X-Kiban-Signature: \&quot;sha256&#x3D;\&quot; seguido del HMAC-SHA256 en hexadecimal de X-Kiban-Timestamp, un punto y el cuerpo tal como llegó, con este secreto como llave. Descarta los avisos cuyo X-Kiban-Timestamp tenga más de 5 minutos. Sin secreto, el aviso llega sin firma. | [optional] 
**callback_url** | **str** | URL https a la que se avisa cada cambio de estado de la ejecución, con el mismo cuerpo que regresa GET /api/v1/workfloo/status/{id}. | [optional] 
**callback_x_api_key** | **str** | Opcional. Viaja tal cual en la cabecera x-api-key de cada aviso al callbackUrl. | [optional] 
**document** | **Dict[str, object]** |  | [optional] 
**form** | **Dict[str, object]** |  | [optional] 
**id_workfloo_definition** | **str** |  | 
**scenario_id** | **str** |  | [optional] 

## Example

```python
from kiban.workfloo.models.controller_workfloo_model_execute import ControllerWorkflooModelExecute

# TODO update the JSON string below
json = "{}"
# create an instance of ControllerWorkflooModelExecute from a JSON string
controller_workfloo_model_execute_instance = ControllerWorkflooModelExecute.from_json(json)
# print the JSON string representation of the object
print(ControllerWorkflooModelExecute.to_json())

# convert the object into a dict
controller_workfloo_model_execute_dict = controller_workfloo_model_execute_instance.to_dict()
# create an instance of ControllerWorkflooModelExecute from a dict
controller_workfloo_model_execute_from_dict = ControllerWorkflooModelExecute.from_dict(controller_workfloo_model_execute_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


