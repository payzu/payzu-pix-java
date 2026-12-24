

# RefundRequest

Só aceita amount, description e clientReference; outro campo é recusado com 400.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**amount** | **BigDecimal** | Valor a devolver, em reais, com no máximo 2 casas decimais. |  [optional] |
|**description** | **String** | Descrição livre da devolução. |  [optional] |
|**clientReference** | **String** | Chave de idempotência. |  [optional] |



