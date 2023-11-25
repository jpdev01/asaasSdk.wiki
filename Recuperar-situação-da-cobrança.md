Retorna a situação da cobrança.
```java
Payment.statusFetcher("ID").fetch()
```
Exemplo:
```java
PaymentStatusData paymentStatusData = Payment.statusFetcher("pay_9087711026766517").fetch();
```