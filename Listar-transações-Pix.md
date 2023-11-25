```java
ResourceSet<PixTransaction> pixTransactionResourceSet = PixTransaction.reader().read();
```

Utilização de filtros:
```java
ResourceSet<PixTransaction> pixTransactionResourceSet = PixTransaction.reader()
                .setType(PixTransactionType.DEBIT)
                .read();
```