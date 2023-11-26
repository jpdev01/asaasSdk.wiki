 ```java
PaymentLink updated = PaymentLink.updater(paymentLink.getId())
                .setName("name")
                .setBillingType(BillingType.PIX)
                .setChargeType(PaymentLinkChargeType.INSTALLMENT)
                .setEndDate(new Date())
                .setDueDateLimitDays(10)
                .setMaxInstallmentCount(2)
                .update();
```