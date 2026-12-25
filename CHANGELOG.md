# Changelog

## 4.4.3

### Correção

- A lista que você não informa deixa de ir como `[]`. Antes, `new WebhookUpdateRequest().active(true)` enviava também `"events":[]`, e o webhook ficava sem nenhum evento. Para esvaziar uma lista, informe `List.of()`.
- Uma lista ou um mapa que a API não devolveu vem como `null`, e não mais vazio. Confira antes de percorrer.
- A defesa de uma infração chega com acentos e símbolos. Antes, `“`, `€` e outros viravam `?`. O envio sem arquivo deixa de dar `NullPointerException`.
- Os exemplos da pasta `docs` compilam.

## 4.4.2

- Sem mudança nesta linguagem.

## 4.4.1

- Sem mudança nesta linguagem.

## 4.4.0

### Novo

- Avisos de lote de saques: `WebhookEventType` ganha `WITHDRAW_BATCH_ITEM_REFUSED`, enviado quando um item do lote é recusado e não vira saque, e `WITHDRAW_BATCH_FINISHED`, enviado quando todos os itens foram processados ou recusados.
- Modelos `WithdrawBatchItemRefusedEvent`, com o motivo da recusa em `refusal`, e `WithdrawBatchFinishedEvent`, com a quantidade e o valor de cada situação em `summary`. São só modelos, para tipar o corpo que a PayZu envia ao seu endpoint: o SDK não chama essas rotas.
- `transactionId`, `transaction` e `processedAt` não entram em `WithdrawBatchItemRefusedEvent`, porque são sempre nulos nesse aviso.

## 4.3.0

### Sandbox

- O endereço do sandbox passa a ser `https://api.pix.sandbox.payzu.dev/v1`. O token de teste é gerado no painel Web, em **Desenvolvedores** › **Credenciais**, com **Sandbox** selecionado. O endereço anterior, `https://pix.sandbox.payzu.dev/v1`, foi desligado, e os tokens dele não valem no novo.

### Outras mudanças

- A versão que o pacote informa no próprio código volta a ser a publicada. Na 4.1.0 e na 4.2.0, aparecia 4.0.0.

## 4.2.0

### Novo

- CNPJ alfanumérico: `generatedDocument` de `PostPixRequest` (`POST /pix`), o filtro `document` de `GET /user/deposit-pending` e `GET /user/transactions` e o `cnpj` da allowlist (`GET /user/whitelist/cnpj`) passam a aceitar o formato `[0-9A-Z]{12}` + 2 dígitos. Python, PHP e Ruby deixam de recusar esse CNPJ antes de chamar a API.
- `ServiceFee` de `GET /user` traz as taxas da transferência interna: `internalTransferInFixed`, `internalTransferInPercent`, `internalTransferInMinimum`, `internalTransferOutFixed`, `internalTransferOutPercent` e `internalTransferOutMinimum`.
- `POST /pix` e `POST /withdraw` documentam a resposta 429 (limite de requisições).

## 4.1.0

- Sem mudança nesta linguagem.

## 4.0.0

### Mudanças incompatíveis

- `getUserDict` (`GET /user/dict`) sai de `KeysAndDICTApi` em todas as linguagens, porque a API não tem mais essa rota e responde 404. Use `getPixKey` (`GET /pix/key`), que devolve o titular com agência e conta.
- `GetUser200Response` não traz mais `role`, nem o enum e os acessores dele. Quem lia o campo precisa tirar a leitura.
- `ReportJobAccepted`, a resposta de `POST /user/report`, troca `storageExpiresAt` por `expiresAt`, o mesmo nome da consulta do relatório. Leia `expiresAt`.
- `GET /user/infractions/{id}/defenses` devolve `DefenseListItem[]` no lugar de `Defense[]`. Os campos são os mesmos, mas os anexos da listagem não trazem `url`; para baixar um anexo, consulte a defesa por `GET /user/infractions/{infractionId}/defenses/{defenseId}`. No Node.js, `payzu.infractions.defenses()` passa a declarar `DefenseListItem[]`.
- `PostPixRequest.expiresIn` passa a ser inteiro, com mínimo de 60 segundos (Go `int32`, Java `Integer`, PHP `int`, Ruby `Integer`, Python `int`). Envie segundos inteiros; Python, PHP e Ruby recusam valor abaixo de 60 antes de chamar a API.
- `QRCodeReadResponse.createdAt` passa a ser texto em todas as linguagens (era data: Go `time.Time`, Java `OffsetDateTime`, PHP `\DateTime`, Ruby `Time`, Python `datetime`, Node.js `Date`), porque o horário pode vir sem fuso no QR Code. Quem usava o valor como data precisa convertê-lo.

### Novo

- `GET /user/pix-keys` (`AccountApi.getUserPixKeys`): chave Pix de recebimento da conta, com o titular e a instituição.
- `AllowlistApi`, com os CNPJs (`GET /user/whitelist/cnpj`) e as chaves Pix (`GET /user/whitelist/pix-key`) autorizados na conta, com filtros por período e situação e paginação por cursor.
- Modelos dos eventos de webhook, para tipar o corpo que a PayZu envia ao seu endpoint: `TransactionPendingEvent`, `TransactionCompletedEvent`, `TransactionCanceledEvent`, `TransactionExpiredEvent`, `TransactionWaitingForRefundEvent`, `TransactionRefundedEvent`, `TransactionErrorEvent` e `InfractionChangedEvent` (com `InfractionChangedData`). São só modelos: o SDK não chama essas rotas.
- Valores novos de enum: `Transaction.method` aceita `BANK_SLIP` e `TED`; `Refund.reason` e `Transaction.refundReason` aceitam `DENY_COMPANY_DEPOSIT` e `ADMIN_REQUEST`.

### Outras mudanças

- Respostas de erro documentadas com `ApiError`: 403 nas consultas, 409 nos saques, 410 na leitura de QR Code e no saque por QR Code e 424 no estorno. O `POST /internal-transfer` deixa de documentar o 404.
- O sandbox `https://pix.sandbox.payzu.dev/v1` entra como segundo servidor da configuração em Go, PHP, Python e Ruby. Em Java e Node.js, o endereço do sandbox se informa na configuração do cliente. O padrão continua `https://api.pix.payzu.com.br/v1`.
- Os filtros `amountMin` e `amountMax` de infrações passam a ter mínimo de 0,01, conferido antes da chamada em Python, PHP e Ruby.
- `url` de `WebhookCreateRequest` e `WebhookUpdateRequest` passa a exigir `http://` ou `https://`, conferido antes da chamada em Python, PHP e Ruby.
- As descrições do código gerado e da documentação de cada linguagem passam a ser em português.
- Jackson 2.21.7.
