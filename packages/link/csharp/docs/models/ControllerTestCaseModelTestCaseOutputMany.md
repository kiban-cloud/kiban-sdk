# Kiban.Link.Model.ControllerTestCaseModelTestCaseOutputMany

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CreatedAt** | **string** |  | [optional] 
**Default** | **bool** | Default marca el caso que sandbox responde cuando no se indica testCaseId. | [optional] 
**HttpCode** | **int** | HttpCode es el código HTTP con el que sandbox responde este caso (200: la consulta sale bien). | [optional] 
**Id** | **string** |  | [optional] 
**Matchers** | [**List&lt;DomainTestCaseModelTestCaseMatcher&gt;**](DomainTestCaseModelTestCaseMatcher.md) | Matchers son los datos de la consulta con los que el caso responde sin mandar su id. | [optional] 
**ModifiedAt** | **string** |  | [optional] 
**Name** | **string** |  | [optional] 
**Origin** | **string** |  | [optional] 
**Service** | **string** |  | [optional] 
**Status** | **string** | Status es el status de la respuesta de sandbox con este caso; vacío equivale a SUCCESS. | [optional] 
**SubService** | **string** |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

