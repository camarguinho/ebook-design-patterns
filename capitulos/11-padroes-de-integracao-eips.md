# Capítulo 11 – Padrões de Integração (EIPs)

[← Capítulo anterior: Padrões de Concorrência em Java](10-padroes-de-concorrencia-java.md) | [Índice](../README.md) | [Próximo capítulo: Anti-Patterns →](12-anti-patterns.md)

---

## 11.1 Message Router

Message Router decide para onde encaminhar uma mensagem com base em regras explícitas de roteamento.

## 11.2 Content-Based Router

Content-Based Router roteia com base no conteúdo da mensagem, não apenas no endpoint de origem.

```java
record Message(String type, String payload) {}

class Router {
    String route(Message message) {
        return switch (message.type()) {
            case "PAYMENT" -> "payment-queue";
            case "INVENTORY" -> "inventory-queue";
            default -> "dead-letter-queue";
        };
    }
}
```

## 11.3 Aggregator

Aggregator combina múltiplas mensagens correlacionadas em uma visão consolidada.

## 11.4 Splitter

Splitter divide uma mensagem composta em múltiplas mensagens menores para processamento independente.

## 11.5 Circuit Breaker e Retry

No contexto de integração, Circuit Breaker e Retry ajudam a conter falhas transitórias e impedir cascata operacional.

## 11.6 Dead Letter Channel

Dead Letter Channel isola mensagens que falham repetidamente ou não podem ser processadas com segurança.

## 11.7 Fluxo de integração

```text
Incoming Message
      |
      +--> Router ---> destination A
      |           \
      |            +--> destination B
      |
      +--> Splitter ---> parts ---> Aggregator ---> final result
      |
      +--> failure ---> Retry ---> Dead Letter Channel
```

## 11.8 Exemplo de splitter e aggregator

```java
import java.util.List;

record BatchOrder(List<String> orderIds) {}

class BatchSplitter {
    List<String> split(BatchOrder batchOrder) {
        return batchOrder.orderIds();
    }
}

class StatusAggregator {
    String aggregate(List<String> statuses) {
        return statuses.stream().allMatch("OK"::equals) ? "OK" : "PARTIAL_FAILURE";
    }
}
```

## 11.9 Resumo do capítulo

EIPs trazem disciplina para integração entre sistemas, filas, eventos e serviços. Eles são particularmente valiosos quando o sistema precisa rotear, decompor, combinar e isolar falhas de forma previsível.

---

[← Capítulo anterior: Padrões de Concorrência em Java](10-padroes-de-concorrencia-java.md) | [Índice](../README.md) | [Próximo capítulo: Anti-Patterns →](12-anti-patterns.md)