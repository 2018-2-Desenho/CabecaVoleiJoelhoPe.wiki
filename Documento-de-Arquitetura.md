## Histórico de revisão
| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 25/09/2018 | 0.1 | Criação do documento colocando o template| Gabriela Moraes |
| 30/09/2018 | 0.2 | Adição das Metas e Restrições de Arquitetura (Tópico 3)| Gabriela Moraes |
| 05/10/2018 | 0.3 | Adição da Representação da arquitetura (Tópico 2)| Lucas Lermen |
| 06/10/2018 | 0.4 | Adição da Qualidade (Tópico 7)| Gabriela Moraes |
| 06/10/2018 | 0.5 | Introdução e Finalidade | Eduardo Lopes Brasil Martins |
| 03/11/2018 | 0.6 | Escopo (Tópico 1.2) e Visão Geral (Tópico 1.5)| Paulo Victor Lopes |
| 03/11/2018 | 0.7 | Representação da arquitetura (Tópico 2)| Lucas Lermen |
| 04/11/2018 | 0.8 | Estilo arquitetural stand alone(Tópico 5.2), arquitetura relaxada (Tópico 5.4), em camadas (Tópico 5.2) e refatoração do tópico 3 e 7| Gabriela Moraes |

## Sumário

1. [Introdução](#1-introdução)  
1.1. [Finalidade](#11-finalidade)  
1.2. [Escopo](#12-escopo)  
1.3. [Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)  
1.4. [Referências](#14-referências)  
1.5. [Visão Geral](#15-visão-geral)  
2. [Representação da Arquitetura](#2-representação-da-arquitetura)  
3. [Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)  
4. [Visão Lógica](#4-visão-lógica)  
4.1. [Visão Geral](#41-visão-geral)  
4.2. [Pacotes de Design Significativos do Ponto de Vista da Arquitetura](#42-pacotes-de-design-significativos-do-ponto-de-vista-da-arquitetura)  
4.2.1 [Classes](#421-classes)  
5. [Visão de Implementação](#5-visão-de-implementação)  
5.1 [Visão Geral](#51-visão-geral)  
5.2 [Stand Alone](#52-stand-alone)  
5.3 [Em Camadas](#53-em-camadas)    
5.4 [Arquitetura Relaxada](#54-arquitetura-relaxada)  
6. [Tamanho e Desempenho](#6-tamanho-e-desempenho)  
7. [Qualidade](#7-qualidade)  
8. [Referências Bibliográficas](#8-referências-bibliográficas)

## 1. Introdução

Este artefato tem como intuito detalhar a arquitetura utilizada no desenvolvimento do sistema CabeçaVoleiJoelhoPe.

## 1.1. Finalidade

<p align="justify">Este documento trata da implementação arquitetura do jogo #CabeçaVoleiJoelhoPe com base nos diagramas de classe,  UML e  da visão lógica do sistema com o detalhamento da arquitetura utilizada no desenvolvimento tendo como objetivo deixar de forma explícita as decisões estabelecidas.

## 1.2. Escopo

<p align="justify">O Projeto tem como objetivo criar um jogo, mas de forma a obedecer padrões de projeto e soluções reutilizáveis. Desta forma, este documento trará as especificações arquiteturais utilizadas.

## 1.3. Definições, Acrônimos e Abreviações

- IDE (Integrated Development Environment) - Ambiente de desenvolvimento integrado. Ex: Eclipse, NetBeans, etc.

## 1.4. Referências

- [Template de Documento de Arquitetura - 03/11/2018 - FUNPAR](http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/a_and_d/rup_sad.htm)
- [Exemplo de Documento de Arquitetura - 03/11/2018 - Classificação de Risco Pediátrico (CRP)](https://github.com/fga-eps-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura)

## 1.5. Visão Geral

Este documento traz de maneira detalhada e ordenada as soluções desenvolvidas bem como as arquiteturas necessárias para tal, na seguinte ordem:

* Representação da Arquitetura 
* Metas e Restrições da Arquitetura 
* Visão Lógica 
* Visão de Implementação 
* Tamanho e Desempenho 
* Qualidade 

# 2. Representação da Arquitetura

<p align="justify">A realização projeto proposto se apoia na utilização unicamente de Java com apoio de algumas bibliotecas da linguagem para auxiliar com questões como a física da bola e dos jogadores. A arquitetura do jogo consiste de três camadas: </p>

- A util, com códigos de terceiros e/ou classes que podem ser aproveitadas em outros projetos;
  
- A model, com classes utilizadas para realizar a modelagem dos elementos do jogo;  

- A camada de apresentação, focada em aspectos dos menus da aplicação.  

<p align="justify">Entre a model e a camada de apresentação existe uma classe Game que não está em nenhuma camada por possuir características tanto de apresentação como de modelagem.</p>

# 3. Metas e Restrições de Arquitetura

- Desenvolver o jogo em Java na versão JDK8;

- Será utilizada a IDE NetBeans;

- Não haverá camada de persistência;

- Nenhuma informação pessoal do usuário será armazenada;

- Suporte somente para computador (PC);

- Suporte para sistemas operacionais: Windows e Linux;

- A aplicação deve suportar dois jogadores jogando simultaneamente;

- A aplicação não necessita de conexão com a internet;

- A equipe possui oito integrantes;

- A aplicação deve ser desenvolvida em aproximadamente 5 meses.

# 4. Visão Lógica

<p align="justify">[Esta seção descreve as partes significativas do ponto de vista da arquitetura do modelo de design, como sua divisão em subsistemas e pacotes. Além disso, para cada pacote significativo, ela mostra sua divisão em classes e utilitários de classe. Apresente as classes significativas do ponto de vista da arquitetura e descreva suas responsabilidades, bem como alguns relacionamentos, operações e atributos de grande importância.]</p>

## 4.1. Visão Geral

<p align="justify">[Esta subseção descreve toda a decomposição do modelo de design em termos de camadas e de hierarquia de pacotes.]</p>

## 4.2. Pacotes de Design Significativos do Ponto de Vista da Arquitetura

![](./img/diagramas/DiagramaPacotes.png)

## 4.2.1 Classes

<p align="justify">[Para cada classe significativa no pacote, inclua o respectivo nome, uma breve descrição e, opcionalmente, uma descrição de algumas de suas responsabilidades, operações e atributos mais importantes.]</p>

# 5. Visão de Implementação

<p align="justify">[Esta seção descreve a estrutura geral do modelo de implementação, a divisão do software em camadas e subsistemas no modelo de implementação e todos os componentes significativos do ponto de vista da arquitetura.]</p>

## 5.1. Visão Geral

<p align="justify">[Esta subseção nomeia e define as diversas camadas e o seu conteúdo, as regras que determinam a inclusão em uma camada específica e as fronteiras entre as camadas. Inclua um diagrama de componentes que mostre os relacionamentos entre as camadas. ]</p>

## 5.2. Stand Alone

<p align="justify">É um estilo arquitetural que visa a simplicidade e sua utilização é voltada para projetos simples pois quando o projeto possui maior complexidade, esse estilo se torna bastante limitado.</p>

<p align="justify">Consiste em projetar uma solução autossuficiente, a qual não depende de terceiros. Normalmente, esses terceiros são servidores especializados em fornecer serviços e/ou conteúdos.[1]</p>

<p align="justify">Esse estilo arquitetural foi escolhido para o desenvolvimento do Cabeça Vôlei Joelho e Pé. Pois o jogo é um projeto simples, com baixo grau de complexidade que não envolve terceiros e é autossuficiente. Características essas que configuram o padrão stand alone.</p>

## 5.3. Em Camadas

<p align="justify">É um estilo arquitetural utilizado para modelar a interface dos subsistemas, organizar o sistema em um conjunto de camadas onde cada uma fornece um conjunto de serviços, apoiar o desenvolvimento incremental de subsistemas em diferentes camadas, outra característica seria que uma camada ao sofrer uma alteração afeta apenas a camada adjacente, normalmente. [2]</p>

<p align="justify">Tem como vantagens a reutilização de camadas, as dependências tendem a permanecer locais minimizando os impactos entre camadas, flexibilização para organizar multi-níveis de abstração e é um modelo que permite trabalhar com sistemas de dinâmicas complexas. Porém, também possui desvantagens, a principal seria o "cascateamento" de alterações para as camadas superiores, quando o comportamento de uma camada inferior sofre adaptações e/ou mudanças e/ou adequações.[3]</p>

<p align="justify">A arquitetura do projeto é divida em 3 camadas sendo elas: </p>

- Apresentação: será responsável por qualquer serviço de apresentação e interface gráfica do Usuário;

- Model:

- Util:


## 5.4. Arquitetura Relaxada

<p align="justify">Esse conceito faz parte das diretrizes do estilo arquitetural N-Camadas. A arquitetura relaxada acontece quando há a necessidade de uma camada superior depender de mais de uma camada inferior.[4]</p>

<p align="justify">A arquitetura utilizada no projeto configura um caso de arquitetura relaxada. Em razão da camada de Apresentação depender da camada Util e da Classe Game, e a mesma depende das camadas Util e Model.</p>

# 6. Tamanho e Desempenho

<p align="justify">[Uma descrição das principais características de dimensionamento do software que têm um impacto na arquitetura, bem como as restrições do desempenho desejado.]</p>

# 7. Qualidade

<p align="justify">A arquitetura utilizada contribui em diversos aspectos. A camada Util com códigos de terceiros e/ou classes que podem ser aproveitadas em outros projetos possibilita a extensibilidade e reaproveitamento de código da aplicação. Por utilizar o estilo stand alone, a aplicação é autossuficiente, não depende de terceiros, é offline, o que contribui para a segurança e confiabilidade, ademais a arquitetura escolhida também pode trazer algumas desvantagens pois se a camada inferior sofre alterações, as camadas que são dependentes da mesma terão que sofrer alterações, ou seja, a arquitetura possui um alto acoplamento, já no quesito portabilidade, a mesma juntamente com a linguagem escolhida é um fator limitante pois a aplicação suporta apenas a plataforma PC.</p>

## 8. Referências Bibliográficas
>[1] - Slide 19 da aula 21 da disciplina de Arquitetura e Desenho de Software da UnB-Gama - Professores: Milene Serrano. Acesso em 04/11/2018<br>
>[2] - Slide 50 da aula 21 da disciplina de Arquitetura e Desenho de Software da UnB-Gama - Professores: Milene Serrano. Acesso em 04/11/2018<br>
>[3] - Slide 55 e 56 da aula 21 da disciplina de Arquitetura e Desenho de Software da UnB-Gama - Professores: Milene Serrano. Acesso em 04/11/2018<br>
>[4] - Slide 54 da aula 21 da disciplina de Arquitetura e Desenho de Software da UnB-Gama - Professores: Milene Serrano. Acesso em 04/11/2018