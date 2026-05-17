# Capítulo 14 – Estudos de Caso Reais

[← Capítulo anterior: Como Escolher o Padrão Certo](13-como-escolher-o-padrao-certo.md) | [Índice](../README.md) | [Próximo capítulo: Referências Bibliográficas →](15-referencias-bibliograficas.md)

---

## 14.1 Refatoração de código legado

Em sistemas legados, o primeiro ganho raramente vem de introduzir muitos patterns novos. Normalmente ele vem de identificar pontos de dor: classes inchadas, dependências circulares, fluxos condicionais repetidos e integrações acopladas demais.

## 14.2 Transformação para arquitetura limpa

Uma transformação gradual costuma seguir esta ordem:

1. isolar regras de negócio
2. reduzir dependência direta de framework
3. introduzir portas para integrações relevantes
4. mover infraestrutura para adaptadores

## 14.3 Aplicação de padrões em microserviços

Exemplo comum:

- API Gateway na borda
- Outbox entre banco e eventos
- Circuit Breaker para dependências remotas
- Saga para coordenação distribuída

## 14.4 Uso de padrões para melhorar performance

Alguns patterns ajudam diretamente em performance ou previsibilidade operacional:

- Flyweight reduz memória repetida
- Bulkhead protege recursos críticos
- Thread Pool estabiliza execução concorrente
- Cache via Proxy/Decorator pode reduzir chamadas caras

## 14.5 Como diagnosticar problemas de design

```text
Sintoma observado
   |
   +--> classe cresce demais? -> revisar SRP / God Object
   +--> muitos ifs de algoritmo? -> avaliar Strategy / State
   +--> integrações espalhadas? -> avaliar Facade / Ports & Adapters
   +--> dependência remota instável? -> avaliar Retry / Circuit Breaker
   +--> fluxo distribuído inconsistente? -> avaliar Outbox / Saga
```

## 14.6 Caso resumido: checkout legado

Antes:

- controller falando com banco, gateway, estoque e mensageria
- regras de desconto embutidas em `if/else`
- falhas remotas derrubando toda a operação

Depois:

- use case isolado por porta
- `Strategy` para desconto
- `Facade` para simplificar integração interna
- `Outbox` para evento de pedido criado
- `Circuit Breaker` no gateway de pagamento

## 14.7 Resumo do capítulo

Estudos de caso mostram que patterns têm valor quando aparecem como resposta disciplinada a problemas observáveis. Refatorar bem significa introduzir estrutura suficiente para recuperar clareza e evolutividade, sem trocar um caos simples por um caos sofisticado.

---

[← Capítulo anterior: Como Escolher o Padrão Certo](13-como-escolher-o-padrao-certo.md) | [Índice](../README.md) | [Próximo capítulo: Referências Bibliográficas →](15-referencias-bibliograficas.md)