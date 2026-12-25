

# WithdrawBatchFinishedEvent

O lote como está no momento do envio.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** | Identificador do lote na PayZu. |  |
|**clientReference** | **String** | Referência do lote. |  |
|**amount** | **BigDecimal** | Valor total do lote, em reais. |  |
|**status** | [**StatusEnum**](#StatusEnum) | &#x60;FINISHED&#x60;: todos os itens foram processados ou recusados. |  |
|**itemCount** | **Integer** | Quantidade de itens do lote. |  |
|**summary** | [**WithdrawBatchFinishedEventSummary**](WithdrawBatchFinishedEventSummary.md) |  |  |
|**createdAt** | **OffsetDateTime** | Data da criação do lote, em ISO 8601. |  |
|**queuedAt** | **OffsetDateTime** | Data da entrada na fila de processamento. |  |
|**pendingAt** | **OffsetDateTime** | Data do início do processamento. |  |
|**finishedAt** | **OffsetDateTime** | Data do fim do processamento. |  |
|**updatedAt** | **OffsetDateTime** | Data da última atualização do lote ou de um item dele. |  |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| FINISHED | &quot;FINISHED&quot; |
| UNKNOWN_DEFAULT_OPEN_API | &quot;unknown_default_open_api&quot; |



