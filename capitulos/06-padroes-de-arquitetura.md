# Capítulo 06 – Padrões de Arquitetura

[← Capítulo anterior: Padrões Modernos em Java](05-padroes-modernos-java.md) | [Índice](../README.md) | [Próximo capítulo: Padrões para Microsserviços →](07-padroes-para-microsservicos.md)

---

## 6.1 Visão geral

Padrões de arquitetura organizam fronteiras maiores do sistema: camadas, dependências, casos de uso, integração com interfaces externas e evolução do domínio.

## 6.2 MVC, MVP e MVVM

Esses padrões surgiram em contextos de interface, mas continuam úteis como base conceitual para separação entre apresentação, coordenação e estado.

| Padrão | Ideia central |
|---|---|
| MVC | Controller coordena Model e View |
| MVP | Presenter orquestra a View com menos acoplamento visual |
| MVVM | ViewModel expõe estado e comandos para binding |

## 6.3 Hexagonal Architecture

Hexagonal Architecture organiza o sistema ao redor do domínio e dos casos de uso, tratando UI, banco, mensageria e APIs externas como adaptadores periféricos.

```text
          +----------------------+
          |   Adapters Inbound   |
          | REST / CLI / Events  |
          +----------+-----------+
                     |
               +-----v-----+
               |  Ports    |
               | Use Cases |
               +-----+-----+
                     |
          +----------v-----------+
          |       Domain         |
          +----------+-----------+
                     |
          +----------v-----------+
          | Adapters Outbound    |
          | DB / HTTP / Queue    |
          +----------------------+
```

## 6.4 Clean Architecture

Clean Architecture também organiza dependências apontando para dentro. A regra principal é que políticas de negócio não dependem de frameworks ou detalhes de infraestrutura.

## 6.5 Onion Architecture

Onion Architecture enfatiza camadas concêntricas com o domínio no centro e dependências sempre apontando para o núcleo.

## 6.6 CQRS

CQRS separa modelos de leitura e escrita quando essa separação reduz atrito, aumenta clareza ou melhora escalabilidade.

```java
record CreateInvoiceCommand(String customerId, long amountInCents) {}
record InvoiceView(String invoiceId, String customerId, long amountInCents, String status) {}

class InvoiceCommandService {
    String handle(CreateInvoiceCommand command) {
        return "inv-" + command.customerId();
    }
}

class InvoiceQueryService {
    InvoiceView findById(String invoiceId) {
        return new InvoiceView(invoiceId, "cust-1", 50_000, "CREATED");
    }
}
```

## 6.7 Event Sourcing

Event Sourcing trata eventos como fonte primária da verdade, reconstruindo estado a partir do histórico quando necessário.

```java
import java.util.ArrayList;
import java.util.List;

sealed interface AccountEvent permits AccountOpened, MoneyDeposited {}
record AccountOpened(String accountId) implements AccountEvent {}
record MoneyDeposited(long amountInCents) implements AccountEvent {}

class AccountProjection {
    private long balance;

    void apply(AccountEvent event) {
        switch (event) {
            case AccountOpened ignored -> balance = 0;
            case MoneyDeposited deposited -> balance += deposited.amountInCents();
        }
    }

    long balance() {
        return balance;
    }
}
```

## 6.8 Exemplo de portas e adaptadores em Java

```java
interface LoadCustomerPort {
    Customer loadById(String customerId);
}

interface SaveOrderPort {
    void save(Order order);
}

record Customer(String id, String tier) {}
record Order(String id, String customerId, long amountInCents) {}

class CreateOrderUseCase {
    private final LoadCustomerPort loadCustomerPort;
    private final SaveOrderPort saveOrderPort;

    CreateOrderUseCase(LoadCustomerPort loadCustomerPort, SaveOrderPort saveOrderPort) {
        this.loadCustomerPort = loadCustomerPort;
        this.saveOrderPort = saveOrderPort;
    }

    void execute(String customerId, long amountInCents) {
        Customer customer = loadCustomerPort.loadById(customerId);
        saveOrderPort.save(new Order("ord-1", customer.id(), amountInCents));
    }
}
```

## 6.9 Resumo do capítulo

Padrões de arquitetura não existem para tornar diagramas mais bonitos. Eles servem para controlar dependências, isolar domínio, reduzir acoplamento com infraestrutura e criar sistemas mais evolutivos. O padrão correto depende do tipo de mudança que mais pressiona o sistema.

---

[← Capítulo anterior: Padrões Modernos em Java](05-padroes-modernos-java.md) | [Índice](../README.md) | [Próximo capítulo: Padrões para Microsserviços →](07-padroes-para-microsservicos.md)