```
Transfer transfer = Transfer.pixAddressKeyCreator()
                .setPixAddressKey("09414368965")
                .setValue(Money.create(new BigDecimal(0.01)))
                .setDescription("teste")
                .setPixAddressKeyType(PixAddressKeyType.CPF)
                .create();
```