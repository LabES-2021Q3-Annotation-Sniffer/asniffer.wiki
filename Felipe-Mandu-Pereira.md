### Wiki do integrante Felipe Mandu Pereira

RA: 11201720168

> ### Horários individuais:

> Terça-feira: 19:00-21:00

> Quinta-feira: 19:00-21:00

> Domingo: 20:00-22:00



***



# Ciclo 1:
* Estudo do code base para entendimento da estrutura do projeto.
* Estudo do Elipse JDT de modo a compreender seu funcionamento.
* Auxílio na troca de motor nas sessões de MOBs.
* Levantamento e correção de bugs do novo motor.

***

Durante o primeiro ciclo a equipe deveria atacar [4 issues definidas no wiki da equipe](https://github.com/orgs/LabES-2021Q3-Annotation-Sniffer/projects/1)
* definir um motor para realizar o parse do projetos.
* reimplementar as métricas de AC e de LOC usando o motor escolhido.
* criar um report json.

A equipe consegui já no primeiro ciclo realizar as atividades propostas e além disso, já realizar toda transição do asniffer para o motor escolhido (javaparser). O que permitiu uma reavaliação do escopo inicial e a definição para um escopo mais ambicioso para o próximo ciclo.

A abordagem inicial foi criar um [branch poc (proof of concept) para realizar um estudo da viabilidade da proposta e um estudo da api java parser](https://github.com/LabES-2021Q3-Annotation-Sniffer/asniffer/tree/proof_of_concept). Já nessa abordagem exploratória uma grande parte do trabalho foi realizada, o que embarcaria grande parte das propostas do primeiro ciclo. 

Diante do sucesso da abordagem exploratório o branch poc foi ramificado no [branch javaparser onde verificamos bugs, e fizemos todos os testes passarem no processo de desenvolvimento mob](https://github.com/LabES-2021Q3-Annotation-Sniffer/asniffer/tree/javaparser). Branch que provavelmente será a principal a partir de agora.

Para o ciclo dois ficou definido o estudo de bugs que atualmente existem no asniffer, suas resoluções e um estudo de refatoração e integração com a branch principal do asniffer  


***

# Ciclo 2:
* Otimização para melhor utilização de memória na jvm.
* Issue #5 Refactoring of test code to support constructor specification.
* Issue #6 Differentiate constructor from method
* Issue #13 Some annotaions are being placed in wrong schemas.

***

Durante o segundo ciclo a equipe deveria atacar alguns bugs descritos no [kanban](https://github.com/orgs/LabES-2021Q3-Annotation-Sniffer/projects/1) e preparar a master do fork para integração com a master do projeto original

Durante o primeiro ciclo foi encontrado um problema passível de otimização que seria relevante para criar métricas de grande projetos como o spring-framework. Foi realizada na [entrega](https://github.com/LabES-2021Q3-Annotation-Sniffer/asniffer/commit/7f0ee215d264085bc42ee01188c3b1820376a4cc), não houve issue criada para esta questão. 

Além disso, foram atacados os bugs que [@phillima](https://github.com/phillima) [@pomba123](https://github.com/pomba123) apontaram em uma reunião que apresentava as entregas do primeiro ciclo e próximos passos.

Nesta semana, enquanto atacávamos as issues #5 #6 #13, algumas issues foram resolvidas pelo próprio Phyllipe na master asniffer no metaisbeta. Exemplos: [Para evitarmos todos NPE](https://github.com/metaisbeta/asniffer/commit/85df4a7f54b328b1bb1e62c31b7544d99b9d59ba), [substituição de string hardcoded nos métodos por constantes](https://github.com/metaisbeta/asniffer/commit/f20b92d2a6581846b231bd18aa71908da4c7bcaa). 

Atualmente o modo de integração entre os projetos mudou. Buscamos manter a master sincronizada com a master da metaisbeta, desenvolvemos em branchs no asniffer da organização e fazermos pull request para nossa master, facilitando assim que a master asniffer da metaisbeta faça um merge de nossas alterações. 

***

# Ciclo 3:
* Atuação nas issues #24, #22, #21 e #12 durante as sessões de mob.
* O tema das issues foi correção de bugs.

***

Neste ciclo atacamos principalmente bugs que foram encontrados na utilização do asniffer pelo avisualizer e causavam instabilidade no uso so software. As conversas sobre os bugs, tanto a identificação quanto busca por possíveis soluções, foram realizadas em suas maioria de maneira assincrona pela equipe, com uma atuação através de mob programmings nas terças e quartas.

***

# Ciclo 4:

* Atuação nas issues #27 e #16, #21 durante as sessões de mob.

***

O tema das issues foi a implementação de um glossário para tratamento de unnamed imports e melhoria na nomenclatura de métodos em acordo com a sua implementação.

