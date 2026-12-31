

# ControllerTestCaseModelTestCaseOutputMany


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**createdAt** | **String** |  |  [optional] |
|**_default** | **Boolean** | Default marca el caso que sandbox responde cuando no se indica testCaseId. |  [optional] |
|**httpCode** | **Integer** | HttpCode es el código HTTP con el que sandbox responde este caso (200: la consulta sale bien). |  [optional] |
|**id** | **String** |  |  [optional] |
|**matchers** | [**List&lt;DomainTestCaseModelTestCaseMatcher&gt;**](DomainTestCaseModelTestCaseMatcher.md) | Matchers son los datos de la consulta con los que el caso responde sin mandar su id. |  [optional] |
|**modifiedAt** | **String** |  |  [optional] |
|**name** | **String** |  |  [optional] |
|**origin** | **String** |  |  [optional] |
|**service** | **String** |  |  [optional] |
|**status** | **String** | Status es el status de la respuesta de sandbox con este caso; vacío equivale a SUCCESS. |  [optional] |
|**subService** | **String** |  |  [optional] |



