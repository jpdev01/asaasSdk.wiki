```java
PixQrCode qrCode = PixQrCode
                .creator()
                .setAddressKey("SUA_CHAVE_PIX")
                .setDescription("teste")
                .setValue(new BigDecimal("0.01")).create();
```