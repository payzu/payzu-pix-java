

# WithdrawBatchItemRefusedEvent

O item do lote como está no momento do envio.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Identificador do item na PayZu. |  |
|**batchId** | **String** | Identificador do lote. É o &#x60;id&#x60; do aviso &#x60;WITHDRAW_BATCH_FINISHED&#x60;. |  |
|**position** | **Integer** | Posição do item no lote. |  |
|**clientReference** | **String** | Referência do item. |  |
|**amount** | **BigDecimal** | Valor do item, em reais. |  |
|**pixKey** | **String** | Chave Pix de destino. |  |
|**pixType** | [**PixTypeEnum**](#PixTypeEnum) | Tipo da chave: &#x60;cpf&#x60;, &#x60;cnpj&#x60;, &#x60;email&#x60;, &#x60;phone&#x60; ou &#x60;evp&#x60; (chave aleatória). |  |
|**description** | **String** | Descrição informada no item. |  |
|**virtualAccount** | **String** | A subconta virtual informada no item. |  |
|**status** | [**StatusEnum**](#StatusEnum) | &#x60;REFUSED&#x60;: o item foi recusado e não virou saque. |  |
|**refusal** | [**WithdrawBatchItemRefusedEventRefusal**](WithdrawBatchItemRefusedEventRefusal.md) |  |  |
|**createdAt** | **OffsetDateTime** | Data da criação do item, em ISO 8601. |  |
|**queuedAt** | **OffsetDateTime** | Data da entrada na fila de processamento. |  |
|**refusedAt** | **OffsetDateTime** | Data da recusa. |  |
|**updatedAt** | **OffsetDateTime** | Data da última atualização do item. |  |



## Enum: PixTypeEnum

| Name | Value |
|---- | -----|
| CPF | &quot;cpf&quot; |
| CNPJ | &quot;cnpj&quot; |
| EMAIL | &quot;email&quot; |
| PHONE | &quot;phone&quot; |
| EVP | &quot;evp&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| REFUSED | &quot;REFUSED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



