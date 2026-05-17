# Capítulo 05 – Padrões Modernos em Java

[← Capítulo anterior: Padrões Comportamentais](04-padroes-comportamentais.md) | [Índice](../README.md) | [Próximo capítulo: Padrões de Arquitetura →](06-padroes-de-arquitetura.md)

---

## 5.1 Imutabilidade

Imutabilidade não é um pattern formal do catálogo GoF, mas é um padrão moderno de desenho essencial para reduzir bugs, simplificar concorrência e tornar fluxos de transformação mais previsíveis.

```java
record Money(String currency, long cents) {
    Money add(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("currency mismatch");
        }
        return new Money(currency, cents + other.cents);
    }
}
```

## 5.2 Records como DTOs

Records são extremamente adequados para DTOs, comandos, eventos e respostas HTTP quando a intenção principal é representar dados imutáveis com semântica clara.

```java
record CreateOrderRequest(String customerId, long amountInCents) {}
record OrderCreatedResponse(String orderId, String status) {}
```

## 5.3 Sealed classes para hierarquias controladas

Sealed classes são úteis quando a hierarquia deve ser explicitamente fechada e conhecida.

```java
sealed interface PaymentResult permits Approved, Rejected, Pending {}
record Approved(String authorizationCode) implements PaymentResult {}
record Rejected(String reason) implements PaymentResult {}
record Pending(String queueId) implements PaymentResult {}
```

## 5.4 Optional como padrão de ausência explícita

`Optional` ajuda a explicitar ausência de valor em APIs de leitura, evitando parte dos `nulls` acidentais.

```java
import java.util.Map;
import java.util.Optional;

class FeatureFlags {
    private final Map<String, Boolean> flags;

    FeatureFlags(Map<String, Boolean> flags) {
        this.flags = flags;
    }

    Optional<Boolean> find(String name) {
        return Optional.ofNullable(flags.get(name));
    }
}
```

## 5.5 Streams e pipelines funcionais

Streams favorecem um estilo declarativo para transformação de dados e composição de etapas.

```java
import java.util.List;

record Order(String id, long amountInCents, boolean paid) {}

class OrderQueries {
    List<String> highValuePaidOrders(List<Order> orders) {
        return orders.stream()
            .filter(Order::paid)
            .filter(order -> order.amountInCents() > 10_000)
            .map(Order::id)
            .toList();
    }
}
```

## 5.6 Pattern Matching no Java 21

Pattern matching reduz boilerplate em inspeção de tipos e torna mais seguras algumas formas de branching.

```java
class PaymentResultFormatter {
    String format(PaymentResult result) {
        return switch (result) {
            case Approved approved -> "approved:" + approved.authorizationCode();
            case Rejected rejected -> "rejected:" + rejected.reason();
            case Pending pending -> "pending:" + pending.queueId();
        };
    }
}
```

## 5.7 Quando isso substitui patterns clássicos

Recursos modernos não eliminam a necessidade de patterns, mas reduzem cerimônia em vários cenários:

- `record` simplifica DTO, Value Object e resultados de operação.
- `sealed` ajuda a modelar State, Visitor e Strategy com menos risco de extensão indevida.
- `switch` com pattern matching reduz ruído em hierarquias controladas.
- streams reduzem loops acidentais em pipelines de transformação.

## 5.8 Resumo do capítulo

Java moderno não invalida os patterns clássicos. Ele muda a ergonomia da implementação. O profissional forte usa recursos da linguagem para simplificar desenho, sem confundir sintaxe nova com arquitetura automaticamente boa.

---

[← Capítulo anterior: Padrões Comportamentais](04-padroes-comportamentais.md) | [Índice](../README.md) | [Próximo capítulo: Padrões de Arquitetura →](06-padroes-de-arquitetura.md)