# Capítulo 01 – Introdução a Design Patterns

[Índice](../README.md) | [Próximo capítulo: Padrões Criacionais →](02-padroes-criacionais.md)

---

## 1.1 O que são design patterns

Design patterns são soluções recorrentes para problemas recorrentes de design de software. Eles não são frameworks, bibliotecas nem receitas fixas. São estruturas de pensamento reutilizáveis que ajudam a organizar responsabilidades, reduzir acoplamento, ampliar extensibilidade e tornar o design mais compreensível para outras pessoas.

Um pattern descreve, em essência, quatro elementos:

1. o problema que aparece com frequência
2. o contexto em que esse problema emerge
3. a estrutura de solução proposta
4. os trade-offs envolvidos

Em Java, isso significa que padrões devem ser lidos menos como modelos rígidos de classe e mais como estratégias de composição entre objetos, abstrações e fluxos de colaboração.

## 1.2 Por que usar

Há boas razões para usar patterns:

- Capturar experiência acumulada de design.
- Dar vocabulário comum ao time.
- Reduzir retrabalho em problemas já bem conhecidos.
- Melhorar clareza arquitetural e coesão do código.
- Facilitar refatorações e evolução controlada.

O ganho real aparece quando o padrão melhora a qualidade da decisão. Aplicar um nome famoso a um código ruim não melhora o design.

## 1.3 Benefícios e riscos

| Aspecto | Benefícios | Riscos |
|---|---|---|
| Comunicação | Cria linguagem comum entre desenvolvedores | Pode virar jargão vazio |
| Evolução | Facilita extensão e substituição de comportamento | Pode aumentar indireção desnecessária |
| Reuso | Evita reinventar soluções conhecidas | Pode gerar overengineering |
| Manutenção | Separa melhor responsabilidades | Padrão mal escolhido piora legibilidade |
| Arquitetura | Ajuda a estruturar sistemas grandes | Uso dogmático congela design |

## 1.4 GoF e a tradição clássica

O livro *Design Patterns: Elements of Reusable Object-Oriented Software*, de Erich Gamma, Richard Helm, Ralph Johnson e John Vlissides, consolidou os padrões GoF em três grandes famílias:

- Criacionais
- Estruturais
- Comportamentais

Esses padrões nasceram em um contexto fortemente orientado a herança e frameworks OO clássicos. Em Java moderno, muitos continuam relevantes, mas frequentemente são implementados com mais composição, imutabilidade e recursos da linguagem que não existiam quando o catálogo foi formulado.

## 1.5 SOLID e princípios de design

Patterns não devem ser estudados isolados dos princípios de design. Em prática profissional, eles quase sempre aparecem como consequência de decisões guiadas por princípios como SOLID, composição sobre herança, encapsulamento de variação e baixo acoplamento.

| Princípio | Ideia central | Relação com patterns |
|---|---|---|
| SRP | Uma responsabilidade por unidade | Ajuda a isolar variações e políticas |
| OCP | Aberto para extensão, fechado para modificação | Base de Strategy, Decorator e Template Method |
| LSP | Subtipos devem preservar comportamento esperado | Relevante em hierarquias e Template Method |
| ISP | Interfaces pequenas e específicas | Ajuda em Adapter, Proxy e Ports/Adapters |
| DIP | Depender de abstrações | Fundamental para Factory, Strategy e arquitetura hexagonal |

## 1.6 Relação entre princípios e padrões

```text
Princípios de design
        |
        +--> baixo acoplamento
        +--> alta coesão
        +--> encapsular variação
        +--> compor comportamentos
                    |
                    v
             Design Patterns
                    |
     +--------------+---------------+
     |              |               |
 Criacionais   Estruturais   Comportamentais
```

O ponto central é este: princípios ajudam a diagnosticar o problema; patterns ajudam a organizar uma solução recorrente.

## 1.7 Exemplo simples de pattern orientado a problema

Sem um pattern claro, um código de cálculo pode crescer por condicionais espalhadas:

```java
class ShippingCostService {
    double calculate(String customerType, double weight) {
        if ("PREMIUM".equals(customerType)) {
            return weight * 0.8;
        }
        if ("BUSINESS".equals(customerType)) {
            return weight * 0.6;
        }
        return weight * 1.2;
    }
}
```

Esse tipo de desenho costuma evoluir para um caso natural de `Strategy`, porque há uma família de algoritmos de cálculo variando sob a mesma operação.

## 1.8 O que patterns não são

Há alguns erros clássicos de entendimento:

- Pattern não é sinônimo de classe abstrata.
- Pattern não é garantia de bom design.
- Pattern não deve ser aplicado porque "cai bem em entrevista".
- Pattern não substitui entendimento do domínio.

## 1.9 Modelo mental correto

Uma forma pragmática de estudar patterns é responder sempre às mesmas perguntas:

1. Que tipo de variação este padrão organiza?
2. Que acoplamento ele reduz?
3. Que custo estrutural ele adiciona?
4. Há uma alternativa mais simples?
5. O problema é real agora ou apenas imaginado?

## 1.10 Resumo do capítulo

Design patterns são instrumentos de decisão de design. Seu valor não está no nome, mas na capacidade de reduzir atrito arquitetural, organizar variações recorrentes e tornar o sistema mais evolutivo. O estudo sério de patterns exige conectá-los a princípios de design, contexto de negócio e trade-offs concretos.

---

[Índice](../README.md) | [Próximo capítulo: Padrões Criacionais →](02-padroes-criacionais.md)