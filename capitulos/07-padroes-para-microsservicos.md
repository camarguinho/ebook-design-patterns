# Capítulo 07 – Padrões para Microsserviços

[← Capítulo anterior: Padrões de Arquitetura](06-padroes-de-arquitetura.md) | [Índice](../README.md) | [Próximo capítulo: Padrões Reativos →](08-padroes-reativos.md)

---

## 7.1 API Gateway

API Gateway centraliza entrada, roteamento, autenticação, rate limiting e políticas transversais para múltiplos serviços.

## 7.2 Circuit Breaker

Circuit Breaker evita sobrecarga e cascata de falhas interrompendo chamadas para dependências degradadas.

```java
class PaymentGatewayClient {
    private int failures;
    private boolean open;

    String charge() {
        if (open) {
            return "fallback";
        }
        try {
            throw new RuntimeException("gateway unavailable");
        } catch (RuntimeException ex) {
            failures++;
            if (failures >= 3) {
                open = true;
            }
            return "fallback";
        }
    }
}
```

## 7.3 Retry

Retry tenta novamente falhas transitórias, mas precisa ser usado com limites, jitter e idempotência.

## 7.4 Bulkhead

Bulkhead isola recursos para que a degradação de uma parte do sistema não consuma toda a capacidade compartilhada.

## 7.5 Saga Pattern

Saga coordena transações distribuídas por meio de passos locais e compensações.

```text
Order Service -> Payment Service -> Inventory Service -> Shipping Service
      |               |                 |                    |
      +---------------+-----------------+--------------------+
             se falhar, aplicar compensacoes anteriores
```

## 7.6 Outbox Pattern

Outbox resolve a publicação confiável de eventos junto com uma transação local de banco.

## 7.7 Strangler Fig Pattern

Strangler Fig permite modernizar gradualmente um sistema legado, roteando partes do tráfego para novos componentes sem reescrever tudo de uma vez.

## 7.8 Fluxo entre microserviços

```text
Client
  |
  v
API Gateway
  |
  +--> Order Service ---event---> Inventory Service
  |           |
  |           +---event---> Payment Service
  |
  +--> fallback / retry / circuit breaker
```

## 7.9 Quando usar

| Padrão | Melhor uso |
|---|---|
| API Gateway | Entrada unificada e políticas transversais |
| Circuit Breaker | Dependências remotas frágeis |
| Retry | Falhas transitórias e idempotentes |
| Bulkhead | Isolamento de recursos críticos |
| Saga | Consistência entre transações locais distribuídas |
| Outbox | Banco + evento com consistência operacional |
| Strangler Fig | Modernização progressiva de legado |

## 7.10 Resumo do capítulo

Padrões de microsserviços existem para lidar com falhas parciais, latência, consistência e evolução independente. O problema central deixa de ser apenas organização de classes e passa a ser sobrevivência operacional do sistema distribuído.

---

[← Capítulo anterior: Padrões de Arquitetura](06-padroes-de-arquitetura.md) | [Índice](../README.md) | [Próximo capítulo: Padrões Reativos →](08-padroes-reativos.md)