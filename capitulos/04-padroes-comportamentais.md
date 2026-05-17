# Capítulo 04 – Padrões Comportamentais

[← Capítulo anterior: Padrões Estruturais](03-padroes-estruturais.md) | [Índice](../README.md) | [Próximo capítulo: Padrões Modernos em Java →](05-padroes-modernos-java.md)

---

## 4.1 Visão geral

Padrões comportamentais organizam colaboração entre objetos, fluxo de responsabilidade, troca de estado e encapsulamento de algoritmos.

## 4.2 Chain of Responsibility

Encadeia handlers até que um deles trate a requisição.

```java
interface Handler {
    boolean handle(String request);
}

record AuthHandler() implements Handler {
    public boolean handle(String request) { return request.startsWith("auth:"); }
}

record AuditHandler() implements Handler {
    public boolean handle(String request) { return request.startsWith("audit:"); }
}
```

## 4.3 Command

Encapsula uma ação como objeto, útil para filas, retries, auditoria e desfazer.

```java
interface Command {
    String execute();
}

record ApprovePaymentCommand(String paymentId) implements Command {
    public String execute() { return "approved:" + paymentId; }
}
```

## 4.4 Iterator

Fornece forma padronizada de percorrer coleções ou estruturas sem expor detalhes internos.

## 4.5 Mediator

Centraliza comunicação entre componentes para reduzir dependências diretas entre eles.

## 4.6 Memento

Captura e restaura estado interno sem expor a representação completa.

## 4.7 Observer

Modela publicação e notificação de eventos quando um estado muda.

```java
import java.util.ArrayList;
import java.util.List;

interface OrderListener {
    void onStatusChanged(String orderId, String status);
}

class OrderAggregate {
    private final List<OrderListener> listeners = new ArrayList<>();

    void register(OrderListener listener) {
        listeners.add(listener);
    }

    void markPaid(String orderId) {
        listeners.forEach(listener -> listener.onStatusChanged(orderId, "PAID"));
    }
}
```

## 4.8 State

Encapsula comportamento dependente de estado em objetos específicos.

## 4.9 Strategy

Encapsula algoritmos intercambiáveis atrás da mesma abstração.

```java
interface DiscountStrategy {
    long apply(long amountInCents);
}

record PremiumDiscount() implements DiscountStrategy {
    public long apply(long amountInCents) { return amountInCents - 2000; }
}

record NoDiscount() implements DiscountStrategy {
    public long apply(long amountInCents) { return amountInCents; }
}

class CheckoutService {
    long total(long subtotal, DiscountStrategy strategy) {
        return strategy.apply(subtotal);
    }
}
```

## 4.10 Template Method

Define o esqueleto de um algoritmo e deixa passos específicos para subclasses.

## 4.11 Visitor

Separa operações da estrutura de objetos visitados, útil quando a hierarquia é estável e as operações variam.

## 4.12 Fluxo de interação

```text
Cliente
  |
  +--> Strategy escolhe algoritmo
  +--> State muda comportamento por estado atual
  +--> Observer notifica interessados
  +--> Chain passa requisição adiante
```

## 4.13 Quando usar

| Padrão | Melhor uso |
|---|---|
| Chain of Responsibility | Pipelines de validação, filtros, handlers |
| Command | Filas, execução tardia, auditoria |
| Observer | Eventos de domínio e notificação |
| State | Regras dependentes de estado complexo |
| Strategy | Variação de algoritmos |
| Template Method | Fluxos estáveis com passos customizáveis |
| Visitor | Operações variadas sobre hierarquia estável |

## 4.14 Resumo do capítulo

Padrões comportamentais lidam com mudança, decisão e interação. Eles são especialmente úteis quando o problema central do design está na forma como os objetos colaboram, e não na forma como são criados ou compostos.

---

[← Capítulo anterior: Padrões Estruturais](03-padroes-estruturais.md) | [Índice](../README.md) | [Próximo capítulo: Padrões Modernos em Java →](05-padroes-modernos-java.md)