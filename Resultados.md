# Apresentação

## Dinâmica de Trabalho
* Sprints de duas semanas.
* Mobs de duas horas, duas vezes por semana para atualizações e resolução das issues.
* Desenvolvimento das issues também no tempo individual.
* Planning no início de cada sprint para decidir quais issues seriam atacadas.
* Reuniões quinzenais com o cliente, ao final de cada ciclo para entrega e definição de tarefas do próximo ciclo.
* Retrospectiva a cada duas sprints.
* Organização do projeto com Github Projects como quadro kanban utilizando as próprias issues do Github.
* Desenvolvimento estruturado de acordo com as práticas do TDD.
* Utilização do Branching Workflow para trabalhar com o Git.
* Padronização de nomenclatura de branch e mensagens de commit.

## Ciclos
### Ciclo 1: 04/10 - 17/10
* Definição da nova tecnologia para o motor do projeto.
* Estudo do code base para entendimento da estrutura do projeto.
* Testes e troca do motor antigo (JDT) para o novo (JavaParser).
* Dificuldades na comunicação interna e com o cliente.
* Dificuldades de encaixar os horários das mobs.

### Ciclo 2: 18/10 - 31/10
* Otimização para melhor utilização de memória na jvm.
* Paralelização do processamento dos arquivos.
* Correção de bugs.
* Substituição de strings hard-coded para enums.
* Principais pull requests: [#18](https://github.com/LabES-2021Q3-Annotation-Sniffer/asniffer/pull/18), [#19](https://github.com/LabES-2021Q3-Annotation-Sniffer/asniffer/pull/19)
* Classificação de issues por tipo.
* Participação mais ativa na definição de issues junto com o cliente.

### Ciclo 3: 01/11 - 14/11
* Correção de bugs detectados através do AnnotationVisualizer.
* Principais pull requests: [#20](https://github.com/LabES-2021Q3-Annotation-Sniffer/asniffer/pull/20), [#23](https://github.com/LabES-2021Q3-Annotation-Sniffer/asniffer/pull/23), [#26](https://github.com/LabES-2021Q3-Annotation-Sniffer/asniffer/pull/26)
* Divisão das issues por ciclo passou a ser mais organizada.
* Classificação de issues por prioridade.
* Práticas de TDD reforçadas.

### Ciclo 4: 15/11 - 01/12
* Implementação de feature nova: glossário para tratar imports com wildcard.
* Limpeza e melhoria de legibilidade do código.
* Principais pull requests: [#31](https://github.com/LabES-2021Q3-Annotation-Sniffer/asniffer/pull/31)

## Resultados
* 19 Issues Resolvidas
* Integração completa com o Projeto Raiz
* Publicação no Maven Central Repository
* Satisfação dos objetivos do cliente
* Melhorias de Performance

<div align="center">

Projeto        | Tempo de Execução JDT | Pico de Memória JDT | Tempo de Execução JP | Pico de Memória JP |
-------------- |         :-:           |         :-:         |         :-:          |        :-:         |
spring-boot    |       00:24:39        | 4.169 MB            | 00:00:29             | 274 MB             |
hibernate-orm  |       00:14:13        | 4.620 MB            | 00:00:38             | 594 MB             |
guj            |       00:00:26        | 348 MB              | 00:00:03             | 252 MB             |
elastic-search |       02:26:13        | 6.769 MB            | 00:01:20             | 974 MB             |

</div>