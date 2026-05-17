# Capítulo 02 – Padrões Criacionais

[← Capítulo anterior: Introdução a Design Patterns](01-introducao-design-patterns.md) | [Índice](../README.md) | [Próximo capítulo: Padrões Estruturais →](03-padroes-estruturais.md)

---

## 2.1 Visão geral

Padrões criacionais tratam do problema de criação de objetos. Eles aparecem quando a forma de instanciar algo deixa de ser trivial e começa a carregar regras, variações, dependências ou garantias de ciclo de vida.

```text
Cliente
  |
  +--> precisa de um objeto pronto para uso
          |
          +--> Factory / Builder / Prototype / Singleton
```

## 2.2 Singleton

Singleton tenta garantir uma única instância global de um componente. É útil em casos específicos, mas frequentemente vira atalho para estado global escondido.

Versão segura e idiomática em Java:

```java
enum AppConfig {
    INSTANCE;

    private final String region = "sa-east-1";

    public String region() {
        return region;
    }
}
```

Versão perigosa:

```java
class BrokenSingleton {
    private static BrokenSingleton instance;

    private BrokenSingleton() {
    }

    static BrokenSingleton getInstance() {
        if (instance == null) {
            instance = new BrokenSingleton();
        }
        return instance;
    }
}
```

Problemas da versão perigosa:

- não é thread-safe
- cria acoplamento global
- dificulta testes
- tende a acumular responsabilidades demais

## 2.3 Factory Method

Factory Method delega a criação a um método especializado, permitindo variar o tipo concreto produzido sem poluir o cliente com `new` espalhado.

```java
sealed interface Notification permits EmailNotification, SmsNotification {
    String send(String target, String message);
}

record EmailNotification() implements Notification {
    public String send(String target, String message) {
        return "email->" + target + ":" + message;
    }
}

record SmsNotification() implements Notification {
    public String send(String target, String message) {
        return "sms->" + target + ":" + message;
    }
}

abstract class NotificationCreator {
    abstract Notification create();

    String notifyTarget(String target, String message) {
        return create().send(target, message);
    }
}

class EmailNotificationCreator extends NotificationCreator {
    Notification create() {
        return new EmailNotification();
    }
}
```

## 2.4 Abstract Factory

Abstract Factory cria famílias de objetos relacionados, preservando coerência entre combinações.

```java
interface Button {
    String render();
}

interface Dialog {
    String open();
}

interface UiFactory {
    Button createButton();
    Dialog createDialog();
}

record DarkButton() implements Button {
    public String render() { return "dark-button"; }
}

record DarkDialog() implements Dialog {
    public String open() { return "dark-dialog"; }
}

class DarkUiFactory implements UiFactory {
    public Button createButton() { return new DarkButton(); }
    public Dialog createDialog() { return new DarkDialog(); }
}
```

## 2.5 Builder

Builder é útil quando a criação envolve muitos parâmetros, validações, defaults ou construção incremental.

```java
import java.time.Duration;
import java.util.Objects;

record HttpClientConfig(String baseUrl, Duration timeout, boolean retryEnabled, int maxConnections) {
    static Builder builder() {
        return new Builder();
    }

    static final class Builder {
        private String baseUrl;
        private Duration timeout = Duration.ofSeconds(2);
        private boolean retryEnabled = true;
        private int maxConnections = 50;

        Builder baseUrl(String baseUrl) {
            this.baseUrl = baseUrl;
            return this;
        }

        Builder timeout(Duration timeout) {
            this.timeout = timeout;
            return this;
        }

        Builder retryEnabled(boolean retryEnabled) {
            this.retryEnabled = retryEnabled;
            return this;
        }

        Builder maxConnections(int maxConnections) {
            this.maxConnections = maxConnections;
            return this;
        }

        HttpClientConfig build() {
            return new HttpClientConfig(Objects.requireNonNull(baseUrl), timeout, retryEnabled, maxConnections);
        }
    }
}
```

## 2.6 Prototype

Prototype cria novos objetos a partir de cópias de objetos existentes. É útil quando construir do zero custa caro ou quando uma configuração base deve ser reaproveitada.

```java
record QueryTemplate(String select, String from, String whereClause) {
    QueryTemplate copyWithWhere(String newWhereClause) {
        return new QueryTemplate(select, from, newWhereClause);
    }
}
```

## 2.7 Quando usar cada um

| Padrão | Melhor uso |
|---|---|
| Singleton | Recursos realmente únicos e sem estado acidental complexo |
| Factory Method | Variar tipo criado por extensão controlada |
| Abstract Factory | Produzir famílias coerentes de objetos |
| Builder | Construção com muitos parâmetros, defaults e validação |
| Prototype | Reuso de configuração base via cópia |

## 2.8 Fluxo de criação

```text
Cliente
  |
  +--> Factory decide tipo concreto
  +--> Builder monta objeto complexo
  +--> Prototype copia base existente
  +--> Singleton controla unicidade
```

## 2.9 Resumo do capítulo

Padrões criacionais existem para controlar complexidade de criação. Eles são valiosos quando a instanciação carrega regras relevantes. Quando usados sem essa necessidade, apenas escondem `new` atrás de mais camadas do que o problema realmente pede.

---

[← Capítulo anterior: Introdução a Design Patterns](01-introducao-design-patterns.md) | [Índice](../README.md) | [Próximo capítulo: Padrões Estruturais →](03-padroes-estruturais.md)