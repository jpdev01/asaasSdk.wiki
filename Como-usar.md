### Usando o SDK
A maneira recomendada de usar o AWS SDK for Java em seu projeto é consumi-lo no Maven Central. (inclui todos os módulos presentes na API).
```xml
<dependency>
    <groupId>io.github.jpdev01</groupId>
    <artifactId>asaassdk</artifactId>
    <version>1.2-SNAPSHOT</version>
</dependency>
```

### Crie o cliente realizando a autenticação necessária.
A autenticação é feita através do fornecimento da sua API Key, podendo ser realizado da seguinte forma:
Produção:
```java
Asaas.init("$aact_.........");
```
Sandbox:
```java
Asaas.initSandbox("$aact_.........");
```
A partir disso, basta realizar as chamadas a API utilizando os outros métodos do SDK.
