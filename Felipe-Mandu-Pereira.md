### Wiki do integrante Felipe Mandu Pereira

RA: 11201720168

> ### Horários individuais:

> Terça-feira: 19:00-21:00

> Quinta-feira: 19:00-21:00

> Sábado: 10:00-14:00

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

a abordagem inicial foi realizar criar um [branch poc (proof of concept) para realizar um estudo da viabilidade da proposta e um estudo da api java parser](https://github.com/LabES-2021Q3-Annotation-Sniffer/asniffer/tree/proof_of_concept). Já nessa abordagem exploratória uma grande parte do trabalho foi realizada, o que embarcaria grande parte das propostas do primeiro ciclo. 

Diante do sucesso da abordagem exploratório o branch poc foi ramificado no [branch javaparser onde verificamos bugs, e fizemos todos os testes passarem no processo de desenvolvimento mob](https://github.com/LabES-2021Q3-Annotation-Sniffer/asniffer/tree/javaparser). Branch que provavelmente será a principal a partir de agora.

Para o ciclo dois ficou definido o estudo de bugs que atualmente existem no asniffer, suas resoluções e um estudo de refatoração e integração com a branch principal do asniffer  


***

# Ciclo 2: