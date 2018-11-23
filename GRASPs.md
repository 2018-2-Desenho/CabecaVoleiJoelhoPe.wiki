## Histórico de Revisão
Data|Descrição|Versão|Autor(es)
:--:|:--:|:--:|:--:
19/11/2018| 0.1| Criação do Documento| Thiago Ferreira
22/11/2018| 0.2| Adição de Introdução| Thiago Ferreira
23/11/2018| 0.3| Adição de explicações e GRASP'S utilizados| Guilherme Marques e Lucas Lermen

## Introdução
<p align="justify">Este artefato é responsável por documentar e explicitar os padrões GRASP aplicados no projeto da disciplina de Desenho e Arquitetura de Software. Os padrões GRASP aqui registrados são expostos com uma explicação do porque estes foram utilizados e o código referente a aplicação do deste.</p>

## O que são os GRASP's

<p align="justify">Os padrões GRASP abrangem uma série de princípios, para a construção de bons softwares, baseados em conceitos de Orientação a Objetos. O GRASP foi criado com o intuito de tornar o código mais flexível, facilitando a manutenção e a extensibilidade.</p>

<p align="justify">O catálogo de princípios GRASP (General Responsibility Assignment Software Principles), parte de análises que procuram definir quais as obrigações dos diferentes tipos de objetos em uma aplicação, estes padrões disponibilizam uma série de recomendações que procuram favorecer a obtenção de sistemas melhor estruturados.</p>

## GRASP's Presentes no Projeto

#### Criador

<p align="justify">A criação de objetos é uma das atividades mais comuns em um sistema orientado a objetos. Qual classe é responsável por criar objetos é uma propriedade fundamental do relacionamento entre objetos de classes particulares.</p>

<p align="justify">Há criador nas classes responsáveis pelo manager Builder.</p>

#### Polimorfismo

<p align="justify">De acordo com o princípio do polimorfismo, a responsabilidade de definir a variação de comportamentos baseada no tipo é atribuída ao tipo para o qual essa variação acontece. Isto é conseguido usando operações polimórficas. O usuário do tipo deve usar operações polimórficas em vez de ramificação explícita com base no tipo.</p>

<p align="justify">Há polimorfismo em diversas heranças nas quais métodos são sobreescritos.</p>


#### Variação Protegida

<p align="justify">O padrão de variações protegidas protege elementos das variações de outros elementos (objetos, sistemas, subsistemas), envolvendo o foco de instabilidade com uma interface e usando polimorfismo para criar várias implementações dessa interface.</p>

<p align="justify">Há variação protegida no builder onde ele é protegido por um objeto instável, no caso a interface AbstractGameBuilder.</p>

#### Invenção Pura

<p align="justify">Uma invenção pura é uma classe que não representa um conceito no domínio do problema, especialmente criado para alcançar baixo acoplamento, alta coesão e o potencial de reutilização derivado (quando uma solução apresentada pelo padrão especialista em informação não é). Esse tipo de classe é chamado de "serviço" no design orientado por domínio.</p>

<p align="justify">Invenção pura encontrada nos padrões state e builder, os quais criam classes que não são exatamente necessárias ao escopo do projeto mas facilitam sua padronização.</p>
