```java
Payment.refunder(paymentId).setValue(new BigDecimal("valor")).create();
```
Exemplo estornando R$10 reais da a cobrança 266093389
```java
Payment.refunder(266093389L).setValue(new BigDecimal("10.0")).create();
```
Ou estorno completo:
```java
Payment.refunder(266093389L).create();
```