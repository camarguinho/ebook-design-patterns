# Capítulo 13 – Como Escolher o Padrão Certo

[← Capítulo anterior: Anti-Patterns](12-anti-patterns.md) | [Índice](../README.md) | [Próximo capítulo: Estudos de Caso Reais →](14-estudos-de-caso-reais.md)

---

## 13.1 Checklist de decisão

Antes de aplicar um pattern, vale responder:

1. O problema recorrente está claro?
2. A variação é real ou hipotética?
3. O padrão reduz acoplamento ou apenas move complexidade?
4. O time entende o custo da solução?
5. Existe alternativa mais simples?

## 13.2 Trade-offs

Todo pattern troca uma forma de complexidade por outra.

| Padrão | Ganho | Custo |
|---|---|---|
| Strategy | Variação limpa de algoritmos | Mais abstrações |
| Decorator | Composição flexível | Cadeias mais difíceis de rastrear |
| Factory | Criação controlada | Oculta demais a instanciação se usada em excesso |
| CQRS | Separação forte de leitura/escrita | Mais modelos e sincronização |
| Saga | Consistência distribuída controlada | Compensações e observabilidade mais difíceis |

## 13.3 Complexidade vs benefício

O ponto central é proporção. Se o benefício esperado é pequeno e o custo estrutural é alto, o padrão provavelmente está sendo usado cedo demais.

## 13.4 Exemplo de escolha errada

Problema simples:

```java
class TaxService {
    long calculate(long amountInCents) {
        return amountInCents / 10;
    }
}
```

Solução exagerada:

```java
interface TaxStrategy {
    long calculate(long amountInCents);
}

class DefaultTaxStrategy implements TaxStrategy {
    public long calculate(long amountInCents) {
        return amountInCents / 10;
    }
}

class TaxStrategyFactory {
    TaxStrategy create() {
        return new DefaultTaxStrategy();
    }
}
```

Sem variação real, o padrão apenas aumentou ruído.

## 13.5 Exemplo de correção

Se depois surgirem políticas tributárias realmente diferentes por país, categoria ou regime fiscal, então `Strategy` passa a fazer sentido. O pattern deve entrar quando a variação se tornar estruturalmente relevante.

## 13.6 Resumo do capítulo

Escolher o padrão certo é menos sobre lembrar catálogos e mais sobre julgar contexto, risco, custo cognitivo e taxa esperada de mudança. O melhor design raramente é o mais “sofisticado”; normalmente é o mais proporcional ao problema real.

---

[← Capítulo anterior: Anti-Patterns](12-anti-patterns.md) | [Índice](../README.md) | [Próximo capítulo: Estudos de Caso Reais →](14-estudos-de-caso-reais.md)