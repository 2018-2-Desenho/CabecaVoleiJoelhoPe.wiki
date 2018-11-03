## Histórico de revisão
| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 25/09/2018 | 0.1 | Criação do documento colocando o template| Gabriela Moraes |
| 30/09/2018 | 0.2 | Adição das Metas e Restrições de Arquitetura (Tópico 3)| Gabriela Moraes |
| 05/10/2018 | 0.3 | Adição da Representação da arquitetura (Tópico 2)| Lucas Lermen |
| 06/10/2018 | 0.4 | Adição da Qualidade (Tópico 7)| Gabriela Moraes |
| 06/10/2018 | 0.5 | Introdução e Finalidade | Eduardo Lopes Brasil Martins |
| 03/11/2018 | 0.6 | Escopo (Tópico 1.2) e Visão Geral (Tópico 1.5)| Paulo Victor Lopes |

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
5.2 [Camadas](#52-camadas)  
5.3 [Stand Alone](#53-stand-alone)  
5.4 [Arquitetura Relaxada](#54-arquitetura-relaxada)  
6. [Tamanho e Desempenho](#6-tamanho-e-desempenho)  
7. [Qualidade](#7-qualidade)  

## 1. Introdução

Este artefato tem como intuito detalhar a arquitetura utilizada no desenvolvimento do sistema #CabeçaVoleiJoelhoPe.

## 1.1. Finalidade

Este documento trata da implementação arquitetura do jogo #CabeçaVoleiJoelhoPe com base nos diagramas de classe,  UML e  da visão lógica do sistema com o detalhamento da arquitetura utilizada no desenvolvimento tendo como objetivo deixar de forma explícita as decisões estabelecidas.

## 1.2. Escopo

O Projeto tem como objetivo criar um jogo, mas de forma a obedecer padrões de projeto e soluções reutilizáveis. Desta forma, este documento trará as especificações arquiteturais utilizadas.

<p align="justify">[Faça uma breve descrição da aplicação do Documento de Arquitetura de Software; o que é afetado ou influenciado por este documento.]</p>

## 1.3. Definições, Acrônimos e Abreviações

- IDE (Integrated Development Environment) - Ambiente de desenvolvimento integrado. Ex: Eclipse, NetBeans, etc.

<p align="justify">[Esta subseção deve apresentar as definições de todos os termos, acrônimos e abreviações necessários para a correta interpretação do Documento de Arquitetura de Software.  Essas informações podem ser fornecidas mediante referência ao Glossário do projeto.]</p>

## 1.4. Referências

- [Template de Documento de Arquitetura - 03/11/2018 - FUNPAR](http://www.funpar.ufpr.br:8080/rup/webtmpl/templates/a_and_d/rup_sad.htm)
- [Exemplo de Documento de Arquitetura - 03/11/2018 - Classificação de Risco Pediátrico (CRP)](https://github.com/fga-eps-mds/2017.2-Classificacao-de-Risco-Pediatrico/wiki/Documento-de-Arquitetura)

<p align="justify">[Esta subseção deve apresentar uma lista completa de todos os documentos mencionados no Documento de Arquitetura de Software. Cada documento deve ser identificado por título, número de relatório (se aplicável), data e organização responsável pela publicação. Especifique as fontes das quais é possível obter referências. Essas informações podem ser fornecidas por um anexo ou outro documento.]</p>

## 1.5. Visão Geral

Este documento traz de maneira detalhada e ordenada as soluções desenvolvidas bem como as arquiteturas necessárias para tal, na seguinte ordem:

* Representação da Arquitetura 
* Metas e Restrições da Arquitetura 
* Visão Lógica 
* Visão de Implementação 
* Tamanho e Desempenho 
* Qualidade 

<p align="justify">[Esta subseção deve descrever o conteúdo restante do Documento de Arquitetura de Software e explicar como o Documento de Arquitetura de Software está organizado.]</p>

# 2. Representação da Arquitetura

<p align="justify">A arquitetura do projeto proposto consiste na utilização unicamente de Java com apoio de algumas bibliotecas da linguagem para auxiliar com questões como a física da bola e dos jogadores.</p>

# 3. Metas e Restrições de Arquitetura

- Desenvolver o jogo em Java na versão JDK8;

- Não será utilizado IDE, será usado um editor de texto de preferência da equipe;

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

<p align="justify">[Para cada pacote significativo, inclua uma subseção com o respectivo nome, uma breve descrição e um diagrama com todos os pacotes e classes significativos nele contidos.</p>

## 4.2.1 Classes

<p align="justify">[Para cada classe significativa no pacote, inclua o respectivo nome, uma breve descrição e, opcionalmente, uma descrição de algumas de suas responsabilidades, operações e atributos mais importantes.]</p>

# 5. Visão de Implementação

<p align="justify">[Esta seção descreve a estrutura geral do modelo de implementação, a divisão do software em camadas e subsistemas no modelo de implementação e todos os componentes significativos do ponto de vista da arquitetura.]</p>

## 5.1. Visão Geral

<p align="justify">[Esta subseção nomeia e define as diversas camadas e o seu conteúdo, as regras que determinam a inclusão em uma camada específica e as fronteiras entre as camadas. Inclua um diagrama de componentes que mostre os relacionamentos entre as camadas. ]</p>

## 5.2. Camadas

<p align="justify">[Para cada camada, inclua uma subseção com o respectivo nome, uma lista dos subsistemas localizados na camada e um diagrama de componentes.]</p>

## 5.3. Stand Alone

<p align="justify">[Para cada camada, inclua uma subseção com o respectivo nome, uma lista dos subsistemas localizados na camada e um diagrama de componentes.]</p>

## 5.4. Arquitetura Relaxada

<p align="justify">[Para cada camada, inclua uma subseção com o respectivo nome, uma lista dos subsistemas localizados na camada e um diagrama de componentes.]</p>

# 6. Tamanho e Desempenho

<p align="justify">[Uma descrição das principais características de dimensionamento do software que têm um impacto na arquitetura, bem como as restrições do desempenho desejado.]</p>

# 7. Qualidade

<p align="justify">A arquitetura utilizada contribui em diversos aspectos. São utilizados padrões arquiteturais, como [a determinar], que possibilitam a extensibilidade e reaproveitamento de código da aplicação, não são armazenadas informações do usuário, o que contribui para a funcionalidade e a segurança, além de ser offline, fatores que contribuem para a confiabilidade, ademais a arquitetura escolhida também contribui para a eficiência e manutenibilidade da aplicação, já no quesito portabilidade, a mesma juntamente com a linguagem escolhida é um fator limitante pois a aplicação suporta apenas a plataforma PC.</p>