```java
Transfer transfer = Transfer.pixAddressKeyCreator()
                .setPixAddressKey("CHAVE")
                .setValue(Money.create(new BigDecimal(0.01)))
                .setDescription("teste")
                .setPixAddressKeyType(PixAddressKeyType.CPF)
                .create();
```