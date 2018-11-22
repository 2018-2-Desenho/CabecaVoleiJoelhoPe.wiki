## Histórico de revisão
| Data | Versão | Descrição | Autor |
|-|-|-|-|
| 03/09/2018 | 0.1 | Criação do documento | Lucas Lermen |
| 03/09/2018 | 0.2 | Adição do SCRUM, KANBAN e XP | Lucas Lermen |
| 03/09/2018 | 0.3 | Adição do RUP | Gabriela Moraes |
| 10/09/2018 | 0.4 | Adição da definição de Scrum Master e Product Owner | Lucas Lermen |

## Sumário

1. [Introdução](#1-introdução)
2. [SCRUM](#2-scrum)
3. [KANBAN](#3-kanban)
4. [XP](#4-extreme-programming)
5. [RUP](#5-rup)
6. [Referências](#6-referências)


## 1. Introdução

<p align="justify">Metodologia é o campo em que se estuda os melhores métodos praticados em determinada área para a produção do conhecimento.[1] O objetivo do presente documento é apresentar as metodologias que serão utilizadas no projeto, bem como os recursos de cada metodologia que serão aproveitados ao longo do desenvolvimento.</p>

## 2. SCRUM

<p align="justify">Scrum é uma metodologia ágil para gestão e planejamento de projetos de software. Nessa metodologia os projetos são dividos em ciclos chamados de Sprints. Uma Sprint representa um Time Box dentro do qual um conjunto de atividades deve ser executado. Metodologias ágeis de desenvolvimento de software são iterativas, ou seja, o trabalho é dividido em iterações, que são chamadas de Sprints no caso do Scrum.[2]</p>

### 2.1. Recursos utilizados

- <p align="justify">Product Backlog: Basicamente, é uma lista com tudo que se deseja no produto, ou seja, todas as funcionalidades que o produto deve possuir. Durante o projeto, pode ser alterado de acordo com o aumento do entendimento sobre o projeto;
- <p align="justify">Sprints: Time Box dentro do qual um conjunto de atividades deve ser executado;
- <p align="justify">Sprint Backlog: Lista de funcionalidades a serem implementadas até o término da sprint;
- <p align="justify">Reunião de planejamento da sprint: Ocorre no início da sprint e tem como objetivo organizar o funcionamento da sprint;
- <p align="justify">Reunião de revisão da sprint: Ocorre ao final da sprint e tem como objetivo analisar o que foi alcançado durante a sprint;
- <p align="justify">Histórias de usuário: Descrevem as funcionalidades do produto de maneira clara e objetiva. Podem ser usadas para fracionar essas funcionalidades, com o objetivo de se analisar melhor o esforço necessário para cada uma dessas funcionalidades;
- <p align="justify">Scrum master: Espécie de facilitador do projeto. Possui foco em potencializar o trabalho da equipe, utilizando seu conhecimento, suas habilidades em lidar com pessoas, em comunicação, em resolução de conflitos, entre outros fatores;
- <p align="justify">Product Owner:  É o membro da equipe que define histórias e prioriza o backlog de um produto ou projeto. É o responsável por manter a integridade conceitual das novas funcionalidades, bugs ou melhorias, para que essas sigam uma visão definida para esse produto ou projeto;

## 3. KANBAN

<p align="justify">Kanban é uma palavra japonesa (lógico) e seu significado literal é “cartão” ou “sinalização”. É um método para a implantação de mudanças que não prescreve papéis ou práticas específicas. Em vez disso, oferece uma série de princípios que buscam melhorar o desempenho e reduzir desperdício, eliminando atividades que não agregam valor para a equipe.

<p align="justify">O Kanban está relacionado com o conceito de Pull Systems (sistemas de produção puxados), a grande maioria das indústrias utilizavam o conceito de Push Systems (sistemas de produção empurrada). Um sistema de produção empurrada se caracteriza por iniciar a produção antes de ocorrer uma real demanda, ou seja, o processo recebe uma ordem de produção e executa, empurrando o resultado da operação atual para a operação seguinte. Um sistema de produção puxado se caracteriza por iniciar a produção quando um item é vendido, gerando demanda para a fabricação de outro, assim cada operação do processo é alimentada pela demanda da etapa anterior.

### 3.1. Recursos utilizados

<p align="justify">Por meio da ferramenta ZenHub do GitHub, o grupo irá utilizar o quadro de tarefas para definir quais funcionalidades são do Product Backlog, quais estão no Backlog da Sprint, bem como aquelas que estão sendo feitas ou já foram concluídas.</p>

## 4. eXtreme Programming

<p align="justify">O XP, ou Extreme Programming, é uma metodologia de desenvolvimento de software que tem como objetivo principal levar ao extremo boas práticas de programação e boas práticas para o desenvolvimento de software no geral. O XP é uma metodologia baseada em valores, que definem uma maneira harmoniosa de trabalho na equipe de desenvolvimento.[4]

<p align="justify">O foco desta metodologia é no desenvolvimento incremental e iterativo de sistemas orientados à objetos nos quais os requisitos são instáveis e/ou incertos e que possua uma equipe pequena.

### 4.1. Recursos utilizados
- <p align="justify">Programação em pares: Programação realizada em duplas onde, normalmente, o integrante com mais domínio sobre determinada área é colocado em um pareamento com outro que possua um menor conhecimento;
- <p align="justify">Refatoração e Padronização: Utilização de folha de estilo para padronização do código, bem como refatorações constantes para melhoria do mesmo.

## 5. RUP

<p align="justify">O RUP é um processo de desenvolvimento de software. Ele engloba as ações necessárias para transformar um conjunto de requisitos do cliente em um sistema de software. O RUP combina os ciclos de vida iterativo e incremental de forma que cada entrega do software em um ciclo agrega mais valor ao produto em relação ao ciclo anterior. A grande vantagem em desenvolver um grande sistema usando um processo incremental é a diminuição do risco, pois cada entrega pode ser avaliada e o passe seguinte alinhado com os objetivos do cliente, que nem sempre permanecem constantes durante o desenvolvimento de um projeto. [5]</p>

As fases do RUP são:

    Concepção
    Elaboração
    Construção
    Transição

<p align="justify">Fase de <b>Concepção</b>: o foco desta fase é o escopo do sistema. É o momento de conseguir a concordância das partes interessadas com as condições do projeto, como os objetivos e arquitetura do mesmo. Também nesta fase os requisitos essenciais são transformados em casos de uso e estes são usados na formação de opinião. O objetivo é definir se há viabilidade de continuar o projeto e definir os custos e riscos do mesmo.[5]</p>

<p align="justify">Fase de <b>Elaboração</b>: o foco agora é na arquitetura. O sistema é projetado a partir do levantamento e documentação dos casos de uso e também se inicia a documentação do sistema. Deve-se confirmar se a atual visão do produto é estável, se o plano de projeto é confiável e se os custos são admissíveis para o cliente. Esta fase também visa capturar requisitos não capturados na fase de concepção. [5]</p>

<p align="justify">Fase de <b>Construção</b>: neste fase o foco é o desenvolvimento. É o momento em que o projeto é construído, codificado e os testes alfa são realizados. Os testes devem ser aceitos e deve-se gerar uma base de código para a próxima fase. [5]</p>

<p align="justify">Fase de <b>Transição</b>: finalmente, chega o momento da implantação. No início desta fase também são realizados os testes beta. É criado  o plano de implantação e entrega, há o acompanhamento da qualidade do software e as releases do produto devem ser entregues. O processo deve buscar a satisfação do cliente em cada entrega. Nesta fase também é feito o treinamento dos usuários do sistema. [5]</p>

### 5.1. Recursos utilizados

<p align="justify">A pré-fase do projeto será baseada nas fases de <b>Concepção</b> e <b>Elaboração</b>. Na pré-fase serão utilizados os seguintes elementos da fase de <b>Concepção</b>: será definido e documentado o escopo, os requisitos serão elicitados, modelados, documentados e transformados em histórias de usuário ao invés de casos de uso, também serão definidos os custos, riscos e viabilidade do projeto através dos planos de gestão. Da fase de <b>Elaboração</b> será construída a documentação a respeito da arquitetura como diagrama de classes, de estados, entre outros.</p>


## 6. Referências

>[1] SIGNIFICADOS. Significado de Metodologia. Disponível em https://www.significados.com.br/metodologia/  
>[2] DESENVOLVIMENTO ÁGIL. SCRUM. Disponível em https://www.desenvolvimentoagil.com.br/scrum/  
>[3] BERNARDO, Kleber. Kanban: Do início ao fim. Disponível em https://www.culturaagil.com.br/kanban-do-inicio-ao-fim/  
>[4] FGA-GPP-MDS. Programação Extrema(XP). Disponível em https://github.com/fga-eps-mds/A-Disciplina/wiki/Programa%C3%A7%C3%A3o-Extrema-(XP)  
>[5] PALPITE DIGITAL. RUP – Rational Unified Process – Fases. Disponível em https://www.palpitedigital.com/rup-rational-unified-process-fases/  