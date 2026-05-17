# Design Patterns em Java — Guia Técnico Completo

Ebook técnico sobre Design Patterns em Java com foco em estudo profissional, arquitetura backend, engenharia de software, padrões clássicos, padrões modernos, sistemas distribuídos, cloud-native, concorrência e anti-patterns.

---

## Sobre este Ebook

Este material foi escrito para profissionais que precisam usar design patterns como ferramentas de desenho e decisão arquitetural, e não como catálogo decorativo. O objetivo é conectar os padrões clássicos da literatura com o uso real em Java moderno, sistemas backend, microsserviços, programação reativa, cloud-native e refatoração de código legado.

Ao longo dos capítulos, o foco recai sobre o problema que cada padrão tenta resolver, o custo de adotá-lo, os riscos de uso inadequado e a forma como recursos de Java 21 podem simplificar ou refinar implementações tradicionais.

## Público-alvo

- Engenheiros backend e software engineers que trabalham com Java.
- Tech leads e arquitetos de software.
- Profissionais que atuam com refatoração, revisão de design e evolução arquitetural.
- Desenvolvedores que querem sair de exemplos acadêmicos e entender aplicação prática dos padrões.

## Tecnologias e Referências de Base

| Tema | Referência principal |
|---|---|
| Linguagem dos exemplos | Java 21 |
| Paradigma OO | Classes, interfaces, herança, composição |
| Recursos modernos | Records, sealed classes, pattern matching, streams |
| Concorrência | CompletableFuture, Virtual Threads, Fork/Join |
| Reatividade | Reactor, Flux, Mono |
| Arquitetura distribuída | Microsserviços, EIPs, padrões cloud-native |

## Como Usar o Material

1. Leia os capítulos em ordem se o objetivo for formação completa.
2. Se o objetivo for decisão arquitetural, priorize padrões de arquitetura, microsserviços, concorrência, EIPs, anti-patterns e estudo de casos.
3. Use os capítulos de GoF como base conceitual e os capítulos modernos como refinamento prático.
4. Reutilize os diagramas ASCII como mapa mental para revisões e discussões técnicas.

## Sumário

| Capítulo | Título | Tópicos Principais |
|---|---|---|
| [01](capitulos/01-introducao-design-patterns.md) | Introdução a Design Patterns | Conceito, GoF, benefícios, riscos, SOLID e princípios |
| [02](capitulos/02-padroes-criacionais.md) | Padrões Criacionais | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| [03](capitulos/03-padroes-estruturais.md) | Padrões Estruturais | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| [04](capitulos/04-padroes-comportamentais.md) | Padrões Comportamentais | Chain, Command, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |
| [05](capitulos/05-padroes-modernos-java.md) | Padrões Modernos em Java | Imutabilidade, records, sealed classes, streams, Optional, pattern matching |
| [06](capitulos/06-padroes-de-arquitetura.md) | Padrões de Arquitetura | MVC, MVP, MVVM, Hexagonal, Clean, Onion, CQRS, Event Sourcing |
| [07](capitulos/07-padroes-para-microsservicos.md) | Padrões para Microsserviços | API Gateway, Circuit Breaker, Retry, Bulkhead, Saga, Outbox, Strangler Fig |
| [08](capitulos/08-padroes-reativos.md) | Padrões Reativos | Publisher/Subscriber, backpressure, Reactor, Flux, Mono, event loop |
| [09](capitulos/09-padroes-cloud-native.md) | Padrões Cloud-Native | Sidecar, Ambassador, Adapter, configuração externa, health checks, observabilidade |
| [10](capitulos/10-padroes-de-concorrencia-java.md) | Padrões de Concorrência em Java | Thread Pool, Future, CompletableFuture, Virtual Threads, Actor Model, Fork/Join |
| [11](capitulos/11-padroes-de-integracao-eips.md) | Padrões de Integração (EIPs) | Router, Aggregator, Splitter, Retry, DLC, integração resiliente |
| [12](capitulos/12-anti-patterns.md) | Anti-Patterns | God Object, Spaghetti Code, Lava Flow, Golden Hammer, Overengineering |
| [13](capitulos/13-como-escolher-o-padrao-certo.md) | Como Escolher o Padrão Certo | Checklist, trade-offs, custo vs benefício |
| [14](capitulos/14-estudos-de-caso-reais.md) | Estudos de Caso Reais | Refatoração, arquitetura limpa, microserviços, performance, diagnóstico |
| [15](capitulos/15-referencias-bibliograficas.md) | Referências Bibliográficas | Livros, documentação oficial e leituras complementares |

## Pré-Requisitos para os Exemplos

- Java 21 instalado.
- Familiaridade com orientação a objetos e APIs centrais da JDK.
- Noções de arquitetura backend, HTTP, mensageria e sistemas distribuídos para capítulos avançados.

## Estrutura do Repositório

```text
ebook-design-patterns/
├── README.md
└── capitulos/
    ├── 01-introducao-design-patterns.md
    ├── 02-padroes-criacionais.md
    ├── 03-padroes-estruturais.md
    ├── 04-padroes-comportamentais.md
    ├── 05-padroes-modernos-java.md
    ├── 06-padroes-de-arquitetura.md
    ├── 07-padroes-para-microsservicos.md
    ├── 08-padroes-reativos.md
    ├── 09-padroes-cloud-native.md
    ├── 10-padroes-de-concorrencia-java.md
    ├── 11-padroes-de-integracao-eips.md
    ├── 12-anti-patterns.md
    ├── 13-como-escolher-o-padrao-certo.md
    ├── 14-estudos-de-caso-reais.md
    └── 15-referencias-bibliograficas.md
```

## Objetivo Final

Ao final da leitura, o leitor deve ser capaz de reconhecer problemas recorrentes de design, selecionar padrões com critério, evitar anti-patterns, relacionar padrões clássicos a arquiteturas modernas e usar Java 21 como ferramenta de implementação clara e segura.

## Publicação no Git

```bash
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/camarguinho/ebook-design-patterns.git
git push -u origin main
```