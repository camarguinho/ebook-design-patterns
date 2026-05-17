# Capítulo 10 – Padrões de Concorrência em Java

[← Capítulo anterior: Padrões Cloud-Native](09-padroes-cloud-native.md) | [Índice](../README.md) | [Próximo capítulo: Padrões de Integração (EIPs) →](11-padroes-de-integracao-eips.md)

---

## 10.1 Thread Pool

Thread Pool gerencia reutilização de threads para evitar custo de criação descontrolada e melhorar previsibilidade de execução.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

class NotificationExecutor {
    private final ExecutorService executor = Executors.newFixedThreadPool(4);

    void submit(Runnable task) {
        executor.submit(task);
    }
}
```

## 10.2 Future e CompletableFuture

`Future` representa resultado futuro; `CompletableFuture` amplia isso com composição, transformação e encadeamento assíncrono.

```java
import java.util.concurrent.CompletableFuture;

class AsyncPricingService {
    CompletableFuture<Long> price() {
        return CompletableFuture.supplyAsync(() -> 15_000L)
            .thenApply(amount -> amount - 500);
    }
}
```

## 10.3 Virtual Threads

Virtual Threads em Java 21 reduzem o custo de concorrência orientada a muitas tarefas bloqueantes.

```java
import java.util.concurrent.Executors;

class VirtualThreadExample {
    void run() throws Exception {
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            executor.submit(() -> "done").get();
        }
    }
}
```

## 10.4 Actor Model

Actor Model organiza concorrência por isolamento de estado e troca de mensagens, evitando parte dos problemas clássicos de memória compartilhada.

## 10.5 Fork/Join

Fork/Join divide tarefas em subtarefas paralelas e depois combina os resultados, útil em workloads CPU-bound divisíveis.

## 10.6 Imutabilidade como estratégia

Imutabilidade continua sendo um dos patterns mais eficazes para reduzir risco concorrente, porque diminui a necessidade de sincronização compartilhada.

## 10.7 Fluxo concorrente

```text
Task submitted
   |
   +--> executor decide worker
   +--> task executes
   +--> future completed
   +--> caller composes next stage
```

## 10.8 Quando usar

| Padrão | Melhor uso |
|---|---|
| Thread Pool | Carga controlada com reuso de workers |
| CompletableFuture | Composição assíncrona de tarefas |
| Virtual Threads | Muitas operações bloqueantes independentes |
| Actor Model | Isolamento por mensagens |
| Fork/Join | Processamento paralelo divisível |
| Imutabilidade | Segurança concorrente por desenho |

## 10.9 Resumo do capítulo

Padrões de concorrência existem para controlar custo, previsibilidade e segurança de execução paralela. Em Java 21, Virtual Threads ampliam opções, mas não eliminam a necessidade de escolher corretamente entre I/O bloqueante, paralelismo CPU-bound, composição assíncrona e isolamento de estado.

---

[← Capítulo anterior: Padrões Cloud-Native](09-padroes-cloud-native.md) | [Índice](../README.md) | [Próximo capítulo: Padrões de Integração (EIPs) →](11-padroes-de-integracao-eips.md)