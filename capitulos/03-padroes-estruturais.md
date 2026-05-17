# Capítulo 03 – Padrões Estruturais

[← Capítulo anterior: Padrões Criacionais](02-padroes-criacionais.md) | [Índice](../README.md) | [Próximo capítulo: Padrões Comportamentais →](04-padroes-comportamentais.md)

---

## 3.1 Visão geral

Padrões estruturais lidam com composição de objetos e adaptação de interfaces. Eles ajudam quando o problema não está em criar objetos, mas em conectá-los de forma flexível e sustentável.

## 3.2 Adapter

Adapter converte uma interface incompatível em outra esperada pelo cliente.

```java
interface PaymentProcessor {
    String charge(long amountInCents);
}

class LegacyGateway {
    String executePayment(double amountInCurrency) {
        return "paid:" + amountInCurrency;
    }
}

class LegacyGatewayAdapter implements PaymentProcessor {
    private final LegacyGateway gateway;

    LegacyGatewayAdapter(LegacyGateway gateway) {
        this.gateway = gateway;
    }

    public String charge(long amountInCents) {
        return gateway.executePayment(amountInCents / 100.0);
    }
}
```

## 3.3 Bridge

Bridge separa abstração de implementação para permitir variação independente dos dois lados.

```java
interface MessageSender {
    String send(String message);
}

record EmailSender() implements MessageSender {
    public String send(String message) { return "email:" + message; }
}

record SlackSender() implements MessageSender {
    public String send(String message) { return "slack:" + message; }
}

abstract class Alert {
    protected final MessageSender sender;

    Alert(MessageSender sender) {
        this.sender = sender;
    }

    abstract String trigger(String content);
}

class SecurityAlert extends Alert {
    SecurityAlert(MessageSender sender) {
        super(sender);
    }

    String trigger(String content) {
        return sender.send("security:" + content);
    }
}
```

## 3.4 Composite

Composite trata objetos individuais e composições de objetos de forma uniforme.

```java
import java.util.List;

sealed interface PricingNode permits ProductItem, Bundle {
    long price();
}

record ProductItem(long price) implements PricingNode {}

record Bundle(List<PricingNode> items) implements PricingNode {
    public long price() {
        return items.stream().mapToLong(PricingNode::price).sum();
    }
}
```

## 3.5 Decorator

Decorator adiciona comportamento sem alterar a implementação original nem explodir a hierarquia por herança.

```java
interface ReportService {
    String generate();
}

record BaseReportService() implements ReportService {
    public String generate() { return "report"; }
}

record AuditDecorator(ReportService delegate) implements ReportService {
    public String generate() { return "audit(" + delegate.generate() + ")"; }
}

record CacheDecorator(ReportService delegate) implements ReportService {
    public String generate() { return "cache(" + delegate.generate() + ")"; }
}
```

## 3.6 Facade

Facade simplifica acesso a um subsistema mais complexo.

```java
class InventoryClient { boolean reserve(String sku) { return true; } }
class PaymentClient { boolean authorize(String paymentId) { return true; } }
class ShippingClient { String schedule(String orderId) { return "shipment-created"; } }

class CheckoutFacade {
    private final InventoryClient inventoryClient = new InventoryClient();
    private final PaymentClient paymentClient = new PaymentClient();
    private final ShippingClient shippingClient = new ShippingClient();

    String checkout(String orderId, String sku, String paymentId) {
        if (!inventoryClient.reserve(sku)) return "inventory-failed";
        if (!paymentClient.authorize(paymentId)) return "payment-failed";
        return shippingClient.schedule(orderId);
    }
}
```

## 3.7 Flyweight

Flyweight compartilha estado intrínseco para reduzir consumo de memória quando há grande quantidade de objetos similares.

## 3.8 Proxy

Proxy controla acesso a outro objeto, acrescentando lazy loading, segurança, cache, observabilidade ou proteção.

```java
interface CustomerDirectory {
    String findById(String id);
}

record RemoteCustomerDirectory() implements CustomerDirectory {
    public String findById(String id) { return "remote-customer:" + id; }
}

class LoggingProxy implements CustomerDirectory {
    private final CustomerDirectory delegate;

    LoggingProxy(CustomerDirectory delegate) {
        this.delegate = delegate;
    }

    public String findById(String id) {
        return "log->" + delegate.findById(id);
    }
}
```

## 3.9 Composição de objetos

```text
Cliente
  |
  +--> Facade
  |      +--> subsistema A
  |      +--> subsistema B
  |
  +--> Decorator
  |      +--> componente base
  |
  +--> Adapter
         +--> sistema legado
```

## 3.10 Quando usar cada um

| Padrão | Melhor uso |
|---|---|
| Adapter | Integrar APIs incompatíveis |
| Bridge | Variar abstração e implementação separadamente |
| Composite | Estruturas em árvore ou agregados hierárquicos |
| Decorator | Acrescentar comportamento combinável |
| Facade | Simplificar subsistemas complexos |
| Flyweight | Compartilhar estado repetido em massa |
| Proxy | Controlar acesso e comportamento transversal |

## 3.11 Resumo do capítulo

Padrões estruturais ajudam a compor sistemas sem endurecer acoplamento. O bom uso deles aparece quando a composição melhora clareza e modularidade; o mau uso cria camadas extras que só escondem fluxo sem reduzir complexidade real.

---

[← Capítulo anterior: Padrões Criacionais](02-padroes-criacionais.md) | [Índice](../README.md) | [Próximo capítulo: Padrões Comportamentais →](04-padroes-comportamentais.md)