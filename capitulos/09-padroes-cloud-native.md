# Capítulo 09 – Padrões Cloud-Native

[← Capítulo anterior: Padrões Reativos](08-padroes-reativos.md) | [Índice](../README.md) | [Próximo capítulo: Padrões de Concorrência em Java →](10-padroes-de-concorrencia-java.md)

---

## 9.1 Sidecar

Sidecar adiciona um componente auxiliar ao lado da aplicação principal para prover capacidades transversais como proxy, observabilidade, segurança ou sincronização.

## 9.2 Ambassador

Ambassador atua como representante de saída para comunicação com serviços externos, simplificando configuração e políticas de rede.

## 9.3 Adapter

No contexto cloud-native, adapter costuma significar um componente que traduz protocolos, formatos ou expectativas entre aplicações e plataforma.

## 9.4 Configuração externa

Externalizar configuração evita rebuild para cada ambiente e reduz acoplamento do binário ao runtime específico.

## 9.5 Health checks

Health checks são padrões operacionais de confiabilidade. Eles comunicam prontidão e liveness para orquestradores e plataformas.

## 9.6 Observabilidade como pattern

Observabilidade não é apenas ferramenta. É um padrão de desenho operacional: logs, métricas e traces são tratados como parte do sistema desde o início.

## 9.7 Arquitetura cloud-native

```text
+-------------------------------+
| Pod / Workload                |
|   +-----------------------+   |
|   | App Container         |   |
|   +-----------------------+   |
|   | Sidecar / Proxy       |   |
|   +-----------------------+   |
+-------------------------------+
            |
            v
  Config / Metrics / Tracing / Health
```

## 9.8 Exemplo conceitual em Java

```java
record HealthStatus(String status, String component) {}

class HealthEndpoint {
    HealthStatus readiness() {
        return new HealthStatus("UP", "orders-api");
    }
}
```

## 9.9 Resumo do capítulo

Padrões cloud-native deslocam parte importante do design para o ambiente operacional. O sistema passa a ser pensado junto com configuração, saúde, telemetria, proxies, políticas de rede e ciclo de vida da plataforma.

---

[← Capítulo anterior: Padrões Reativos](08-padroes-reativos.md) | [Índice](../README.md) | [Próximo capítulo: Padrões de Concorrência em Java →](10-padroes-de-concorrencia-java.md)