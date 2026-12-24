# PayZu Pix for Java: guide for AI agents

Official Java SDK for the PayZu Pix API, for code that runs on a server: charges, withdrawals, transfers, refunds, reports, infractions and webhooks.

## Install

`br.com.payzu:payzu-pix` on Maven Central, for Java 11 or later.

```kotlin
implementation("br.com.payzu:payzu-pix:4.2.0")
```

The user creates the token at https://web.payzu.com.br/developers/credentials, one for each environment. Read it from `PAYZU_TOKEN`. Never write it in the code and never send it to a browser or an app.

| Environment | Address |
|---|---|
| Production, the default | `https://api.pix.payzu.com.br/v1` |
| Sandbox | `https://api.pix.sandbox.payzu.dev/v1` |

Always write the sandbox address by hand, as below.

## First charge

```java
import br.com.payzu.pix.ApiClient;
import br.com.payzu.pix.api.PixOperationsApi;
import br.com.payzu.pix.model.PostPixRequest;
import java.math.BigDecimal;

var token = System.getenv("PAYZU_TOKEN");
var client = new ApiClient();
client.updateBaseUri("https://api.pix.sandbox.payzu.dev/v1");
client.setRequestInterceptor(request -> request.header("Authorization", "Bearer " + token));

var charge = new PixOperationsApi(client).postPix(
    new PostPixRequest().amount(new BigDecimal("10.00")).clientReference("order-1234"));

System.out.println(charge.getId() + " " + charge.getQrCodeText());
```

In the sandbox the cents of a charge decide the result: `10.00` is paid in about 10 seconds, `10.02` expires, `10.03` stays pending.

## Classes

In the package `br.com.payzu.pix.api`:

| Operation | Class |
|---|---|
| Charge, read, QR Code, receipt | `PixOperationsApi` |
| Withdraw, pay a QR Code | `WithdrawalsApi` |
| Look up a Pix key, read a QR Code | `KeysAndDictApi` |
| Refund | `RefundsApi` |
| Transfer to another PayZu account | `InternalTransferApi` |
| Profile and balance | `AccountApi` |
| Transactions, statement, files | `ReportsApi` |
| MED infractions and defenses | `InfractionsApi` |
| Webhooks | `WebhooksApi` |
| Callbacks and their secret | `CallbacksApi` |

Every method is in the README and in `docs`.

## Rules for the code you write

1. **Amounts are decimals in BRL**: `99.9` is R$ 99,90. Never cents.
2. **Send `clientReference` in every charge, withdrawal, transfer and refund.** Save it with the order before the call. To repeat after a timeout, send the same value: nothing is done twice. The other calls, such as the creation of a webhook, have no such protection: read before repeating.
3. **Created is not paid.** Release the order only when the status is `COMPLETED`, from the callback or from a read.
4. **Check the signature of every callback** before trusting it, on the raw body: https://docs.payzu.com.br/docs/pix/assinatura-dos-callbacks.md
5. **Answer the callback with 2xx in up to five seconds** and accept the same one more than once.
6. **Look up the key before a withdrawal** and show who receives. Withdrawals need the IP of the server registered in the account.
7. **Do not turn on debug output in production.** It prints the request.
8. **Accept a status you do not know.** The API may gain new values, and the SDK reads them without failing.

## Errors

A refused call throws `ApiException`. Read `errorCode` in `getResponseBody()`, which is JSON, and decide by it, not by the message.

| Code | What to do |
|---|---|
| `PZV001` | Fix the fields in `details`. |
| `PZA100` | The token is wrong or belongs to the other environment. |
| `PZA200` | The token has no permission for this operation. |
| `PZA203`, `PZA205` | Register the IP of the server. |
| `PZC210` | This reference was used with other data, or the refund with it was canceled. Read the operation. |
| `PZG429` | Wait `retryAfterSeconds` and repeat. |
| Status 424, temporary | Wait and repeat with the same reference. |
| `PZI101` | Stop. Repeating does not help. |

Every code: https://docs.payzu.com.br/docs/pix/catalogo-de-erros.md

## Read more

- Pix in one file: https://docs.payzu.com.br/pix/llms-full.txt
- OpenAPI: https://docs.payzu.com.br/openapi/pix.json
- Any page of the documentation as Markdown: add `.md` to its address
- To act on an account without writing code, use the MCP server: https://github.com/payzu/payzu-pix-mcp
- Support: https://suporte.payzu.com.br

## Working on this code

- Everything is generated from the OpenAPI. Do not edit it.
- This repository receives one release at a time and does not take issues or pull requests.
