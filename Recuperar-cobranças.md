Diferente da recuperação de uma cobrança específica, este método retorna uma lista paginada com todas as cobranças para os filtros informados.

```java
ResourceSet<Payment> paymentResourceSet = Payment.reader().read();
```
Filtros:

Exemplo filtrando pelo status da cobrança:
```java
ResourceSet<Payment> paymentResourceSet = Payment.reader()
                .setStatus(PaymentStatus.RECEIVED)
                .read();
```