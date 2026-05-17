# Capítulo 12 – Anti-Patterns

[← Capítulo anterior: Padrões de Integração (EIPs)](11-padroes-de-integracao-eips.md) | [Índice](../README.md) | [Próximo capítulo: Como Escolher o Padrão Certo →](13-como-escolher-o-padrao-certo.md)

---

## 12.1 God Object

God Object concentra responsabilidades demais, conhece demais e controla demais. É uma violação recorrente de coesão e SRP.

## 12.2 Spaghetti Code

Spaghetti Code descreve código com fluxo confuso, dependências implícitas e pouca estrutura de colaboração previsível.

## 12.3 Lava Flow

Lava Flow aparece quando partes antigas, pouco compreendidas e temidas do sistema permanecem intocáveis, acumulando código morto ou irrelevante porque ninguém sabe o que quebrará ao removê-las.

## 12.4 Golden Hammer

Golden Hammer é o vício de aplicar sempre a mesma ferramenta ou padrão, independentemente do problema.

## 12.5 Overengineering

Overengineering é construir para complexidade imaginada, adicionando abstrações, extensibilidade e camadas antes que exista problema real que as justifique.

## 12.6 Singleton mal implementado

Singleton mal implementado é um anti-pattern clássico porque mistura estado global, acoplamento oculto e problemas de concorrência.

## 12.7 Como identificar

| Anti-pattern | Sinal típico |
|---|---|
| God Object | Classe com dezenas de métodos e múltiplos motivos de mudança |
| Spaghetti Code | Fluxo difícil de seguir, condicionais espalhadas |
| Lava Flow | Módulos “intocáveis” sem justificativa clara |
| Golden Hammer | Mesma solução aplicada a problemas distintos |
| Overengineering | Muita abstração com pouco uso real |

## 12.8 Exemplo realista

```java
class OrderManager {
    void validate() {}
    void persist() {}
    void notifyCustomer() {}
    void generateInvoice() {}
    void reserveInventory() {}
    void publishEvent() {}
    void retryFailedPayment() {}
    void exportCsv() {}
}
```

Esse tipo de classe é forte candidato a God Object porque mistura múltiplos casos de uso, integrações e responsabilidades transversais.

## 12.9 Como evitar

- Prefira responsabilidades pequenas e explícitas.
- Introduza abstração apenas quando a variação já for relevante.
- Revise acoplamento e tamanho das classes continuamente.
- Use patterns para resolver problemas reais, não para ornamentar o design.

## 12.10 Resumo do capítulo

Anti-patterns são valiosos porque mostram como o design se deteriora na prática. Reconhecê-los cedo é tão importante quanto conhecer os patterns positivos, porque grande parte da engenharia real é trabalho de correção, simplificação e contenção de complexidade ruim.

---

[← Capítulo anterior: Padrões de Integração (EIPs)](11-padroes-de-integracao-eips.md) | [Índice](../README.md) | [Próximo capítulo: Como Escolher o Padrão Certo →](13-como-escolher-o-padrao-certo.md)