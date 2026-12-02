# Atividade Elevador

Exercício de **Programação Orientada a Objetos em Java** sobre o funcionamento de um elevador. A classe `Elevador` guarda o estado do equipamento (andar atual, total de andares, capacidade e número de pessoas) e oferece operações para entrar, sair, subir e descer, respeitando os limites de cada uma.

## A classe `Elevador`

| Membro | Descrição |
| --- | --- |
| `andarAtual` (`int`) | Andar em que o elevador está, de 0 (térreo) até o total de andares |
| `totalAndares` (`int`) | Último andar do prédio |
| `capacidade` (`int`) | Número máximo de pessoas |
| `quantidadePessoas` (`int`) | Número de pessoas no elevador no momento |
| `inicializar(capacidade, totalAndares)` | Define a capacidade e o total de andares e leva o elevador ao térreo, vazio |
| `entrar()` | Adiciona uma pessoa, se houver espaço |
| `sair()` | Remove uma pessoa, se houver alguém no elevador |
| `subir()` | Sobe um andar, se não estiver no último |
| `descer()` | Desce um andar, se não estiver no térreo |
| Getters e setters | Leitura de todos os atributos e alteração da capacidade e do total de andares |

Cada operação verifica seu limite antes de agir. Quando o limite é atingido, o elevador não muda de estado e exibe uma mensagem:

| Situação | Mensagem exibida |
| --- | --- |
| `entrar()` com o elevador cheio | "Elevador cheio. Não é possível adicionar mais pessoas." |
| `sair()` com o elevador vazio | "O elevador está vazio." |
| `subir()` no último andar | "O elevador já está no último andar." |
| `descer()` no térreo | "O elevador já está no térreo." |

## A classe `ElevadorPrincipal`

Contém o método `main`, que cria um elevador com **capacidade para 5 pessoas e 10 andares**, faz uma pessoa entrar, sobe um andar e exibe o resultado:

```
Andar atual: 1
Pessoas no elevador: 1
```

## Conceitos praticados

- Classes, objetos e construtores
- **Encapsulamento**, com atributos privados e acesso por getters e setters
- Estado do objeto e métodos que o modificam
- Regras de negócio dentro da classe (limites de capacidade e de andares)
- Método de inicialização separado do construtor

## Tecnologias

- **Java** (sem dependências externas)

## Estrutura do projeto

```
AtividadeElevador/
├── Elevador.java             # classe que modela o elevador
├── ElevadorPrincipal.java    # classe com o método main
├── LICENSE
└── README.md
```
