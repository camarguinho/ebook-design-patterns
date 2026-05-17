# Capítulo 08 – Padrões Reativos

[← Capítulo anterior: Padrões para Microsserviços](07-padroes-para-microsservicos.md) | [Índice](../README.md) | [Próximo capítulo: Padrões Cloud-Native →](09-padroes-cloud-native.md)

---

## 8.1 Publisher/Subscriber

Publisher/Subscriber desacopla emissão e consumo de eventos. É base de muitos sistemas orientados a eventos e também do Reactive Streams.

## 8.2 Backpressure

Backpressure trata o desequilíbrio entre ritmo de produção e ritmo de consumo. Sem ele, produtores rápidos saturam consumidores lentos.

## 8.3 Reactor Patterns

No ecossistema Reactor, o fluxo costuma ser descrito em termos de pipeline declarativo, composição assíncrona e tratamento explícito de erro.

```java
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

class ReactiveOrderService {
    Mono<String> loadOrder(String id) {
        return Mono.just("order:" + id);
    }

    Flux<String> highPriorityOrders() {
        return Flux.just("ord-1", "ord-2", "ord-3")
            .filter(id -> !id.isBlank())
            .map(id -> "priority:" + id);
    }
}
```

## 8.4 Flux e Mono

| Tipo | Semântica |
|---|---|
| `Mono<T>` | zero ou um elemento |
| `Flux<T>` | zero a muitos elementos |

## 8.5 Event Loop

Event loop favorece execução orientada a eventos e minimiza bloqueios por thread dedicada a cada requisição.

## 8.6 Fluxo reativo

```text
Publisher --> operator(map/filter/flatMap) --> Subscriber
    |
    +--> demanda controlada por backpressure
```

## 8.7 Quando usar

- Alto volume com I/O não bloqueante.
- Pipelines de eventos e composição assíncrona.
- Integrações onde throughput e eficiência de recursos importam.

Quando evitar:

- Quando o problema é simples e o custo cognitivo da programação reativa supera o benefício.
- Quando o time não domina o modelo de execução e observabilidade do fluxo.

## 8.8 Resumo do capítulo

Padrões reativos lidam com fluxo, demanda e assincronia. Eles trazem ganhos reais quando o sistema precisa compor eventos, I/O não bloqueante e throughput alto, mas cobram disciplina forte de modelagem e debugging.

---

[← Capítulo anterior: Padrões para Microsserviços](07-padroes-para-microsservicos.md) | [Índice](../README.md) | [Próximo capítulo: Padrões Cloud-Native →](09-padroes-cloud-native.md)