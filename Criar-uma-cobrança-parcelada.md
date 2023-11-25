Para criar uma cobrança parcelada, ao invés de enviar o parâmetro value, envie installmentCount
e installmentValue, que representam o número de parcelas e o valor da cada parcela respectivamente.

Use setInstallmentCount e setInstallmentValue para enviar os valores.
```java
Payment payment = Payment.creator()
                .setCustomer("cus_000072683114")
                .setBillingType(BillingType.PIX)
                .setDueDate(new Date())
                .setInstallmentCount(2)
                .setInstallmentValue(Money.create(50))
                .setDescription("Teste")
                .create();
```