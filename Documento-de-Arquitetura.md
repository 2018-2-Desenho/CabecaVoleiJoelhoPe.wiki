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
| 05/11/2018 | 0.9 | Visão Lógica (Tópico 4), Visão geral da Visão de Implementação (Tópico 5.1) e Tamanho e desempenho(Tópico 6)| Lucas Lermen |
| 19/11/2018 | 1.0 | Refatoração dos tópicos Representação da Arquitetura (Tópico 2), Metas e Restrições de Arquitetura(Tópico 3), Em Camadas (Tópico 5.3) e Arquitetura relaxa (Tópico 5.4)| Gabriela Moraes |
| 19/11/2018 | 1.1 | Versão 0.2 do diagrama de pacotes| Lucas Lermen |
| 21/11/2018 | 1.2 | Adicionando diagramas de casos de uso e implantação| Gabriela Moraes |
| 22/11/2018 | 1.3 | Versão 0.3 do diagrama de pacotes| Lucas Lermen |
| 22/11/2018 | 1.4 | Adição de tabela para especificação resumida dos casos de uso | Lucas Pereira |
| 22/11/2018 | 1.5 | Adição da especificação resumida dos casos de uso UC04, UC05, UC06 e UC07| Lucas Pereira |
| 22/11/2018 | 1.6 | Adição da especificação resumida dos casos de uso UC01, UC02 e UC03| Lucas Siqueira |
| 22/11/2018 | 1.7 | Adição do diagrama de pacotes/classes | Lucas Lermen |

## Sumário

1. [Introdução](#1-introdução)  
1.1. [Finalidade](#11-finalidade)  
1.2. [Escopo](#12-escopo)  
1.3. [Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)  
1.4. [Referências](#14-referências)  
1.5. [Visão Geral](#15-visão-geral)  
2. [Representação da Arquitetura](#2-representação-da-arquitetura)  
3. [Metas e Restrições de Arquitetura](#3-metas-e-restrições-de-arquitetura)  
4. [Visão de Casos de Uso](#4-visão-de-casos-de-uso)  
4.1. [Especificação Resumida](#41-especificação-resumida)  
5. [Visão Lógica](#5-visão-lógica)  
5.1. [Visão Geral](#51-visão-geral)  
5.2. [Pacotes de Design Significativos do Ponto de Vista da Arquitetura](#52-pacotes-de-design-significativos-do-ponto-de-vista-da-arquitetura)  
5.2.1 [Classes](#521-classes)  
6. [Visão de Implantação](#6-visão-de-implantação)
7. [Visão de Implementação](#7-visão-de-implementação)  
7.1 [Visão Geral](#71-visão-geral)  
7.2 [Stand Alone](#72-stand-alone)  
7.3 [Em Camadas](#73-em-camadas)    
7.4 [Arquitetura Relaxada](#74-arquitetura-relaxada)  
8. [Tamanho e Desempenho](#8-tamanho-e-desempenho)  
9. [Qualidade](#9-qualidade)  
10. [Referências Bibliográficas](#10-referências-bibliográficas)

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

<p align="justify">A realização projeto proposto se apoia na utilização unicamente de Java com apoio de algumas bibliotecas da linguagem para auxiliar com questões como a física da bola e dos jogadores. A arquitetura do jogo consiste de quatro camadas: </p>

- A **util**, com códigos de terceiros e/ou classes que podem ser aproveitadas em outros projetos;
  
- A **model**, com classes utilizadas para realizar a modelagem dos elementos do jogo; 

- A **game**, com classes responsáveis pela execução da partida e seus auxiliares;  

- A camada de **apresentação**, focada em aspectos dos menus da aplicação.  

# 3. Metas e Restrições de Arquitetura

- Desenvolver o jogo em Java na versão JDK8;

- Será utilizada a IDE NetBeans;

- Não haverá camada de persistência;

- Nenhuma informação pessoal do usuário será armazenada;

- Suporte somente para computador (PC);

- Suporte somente para plataforma Windows;

- A aplicação deve suportar dois jogadores jogando simultaneamente;

- A aplicação não necessita de conexão com a internet;

- A equipe possui oito integrantes;

- A aplicação deve ser desenvolvida em aproximadamente 5 meses.

# 4. Visão de Casos de Uso

Autores: Gabriela Moraes e Lucas Lermen

![](./img/diagrama_de_caso_de_uso/Diagrama_de_caso_de_uso01.png)

<p align="justify">Os casos de uso em <b>vermelho</b> foram implementados, porém devido a falha na integração do jogo com a camada de apresentação, eles não estão sendo exibidos durante a execução do jogo e suas respectivas funcionalidades foram adaptadas para o console.</p>

## 4.1. Especificação Resumida  

| Caso de Uso | Visão Geral |
|:--:|:--:|
| UC01 - Escolher Arena | O usuário do jogo pode escolher qual arena deseja jogar entre oito opções. |
| UC02 - Escolher Personagem | Os usuários do jogo podem escolher qual personagem cada um irá utilizar, primeiro será a escolha do jogador1 e depois do jogador2, é disponibilizado oito opções de personagem, sendo que não há limitação na escolha, ou seja, os jogadores podem escolher o mesmo personagem. | 
| UC03 - Jogar | Após escolher a arena e os personagem o jogo é iniciado, nessa opção os jogadores disputam uma partida de futêvolei controlando seus personagens a partir de comandos do teclado, onde cada ponto é contado quando a bola atinge o chão do lado do adversário, esse caso de uso é encerrado quando a pontução de um dos jogadores chega em sete. | 
| UC04 - Obter Ajuda | O Usuário do jogo pode acessar a opção "Obter Ajuda" no menu para visualizar o objetivo do jogo, as regras e os comandos disponíveis no teclado. |
| UC05 - Alterar Configurações | O Usuário do jogo pode acessar a opção "Alterar Configurações" no menu para poder gerenciar o som do jogo, aumentando, diminuindo ou desligando. |
| UC06 - Consultar Créditos | O Usuário do jogo pode acessar a opção "Consultar Créditos" no menu para visualizar créditos sobre imagens, sprites e desenvolvedores. |
| UC07 - Sair | O Usuário do jogo pode acessar a opção "Sair" no menu para finalizar a execução e fechar a janela do jogo. |

# 5. Visão Lógica

## 5.1. Visão Geral

<p align="justify">As principais classes do ponto de vista da arquitetura do software e as implementações das funcionalidades são divididas pacotes que representam as camadas da aplicação. A divisão em pacotes está representada no diagrama abaixo.</p>

## 5.2. Pacotes de Design Significativos do Ponto de Vista da Arquitetura

### Versão 0.1
Autores: Gabriela Moraes e Lucas Lermen

![](./img/diagramas/DiagramaPacotes.png)

### Versão 0.2
Autores: Gabriela Moraes e Lucas Lermen

![](./img/diagramas/DiagramaPacotesV2.png)

### Versão 0.3
Autor: Lucas Lermen

Esse diagrama apresenta, em <b>vermelho</b>, as ligações que não puderam ser implementadas.

![](./img/diagramas/DiagramaPacotesV3.png)


## 5.2.1 Classes
<p align="justify">O diagrama abaixo apresenta, dentro da visão divida em pacotes, quais classes estão contidas dentro de cada pacote.<br><br>  
Autores: Lucas Lermen, Lucas Siqueira e Paulo Lopes

![](./img/diagramas_de_classe/DiagramaPacotes_Classes.png)

<b>As versões do diagrama de classes podem ser vizualizadas</b> [aqui](https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/Diagramas-de-Classe).


# 6. Visão de Implantação

Autores: Gabriela Moraes

![](./img/diagrama_de_implatacao/Diagrama_de_implantacao01.png)

<p align="justify">As setas em vermelho destacam a comunicação que não está funcionando.</p>

# 7. Visão de Implementação

## 7.1. Visão Geral

<p align="justify">A arquitetura do software em questão está baseada em um modelo de arquitetura relaxada baseada camadas, juntamente com o Stand Alone. Devido a simplicidade do projeto, esses dois estilos arquiteturais utilizados de maneira híbrida se encaixam adequadamente ao escopo do mesmo.</p>

## 7.2. Stand Alone

<p align="justify">É um estilo arquitetural que visa a simplicidade e sua utilização é voltada para projetos simples pois quando o projeto possui maior complexidade, esse estilo se torna bastante limitado.</p>

<p align="justify">Consiste em projetar uma solução autossuficiente, a qual não depende de terceiros. Normalmente, esses terceiros são servidores especializados em fornecer serviços e/ou conteúdos.[1]</p>

<p align="justify">Esse estilo arquitetural foi escolhido para o desenvolvimento do Cabeça Vôlei Joelho e Pé. Pois o jogo é um projeto simples, com baixo grau de complexidade que não envolve terceiros e é autossuficiente. Características essas que configuram o padrão stand alone.</p>

## 7.3. Em Camadas

<p align="justify">É um estilo arquitetural utilizado para modelar a interface dos subsistemas, organizar o sistema em um conjunto de camadas onde cada uma fornece um conjunto de serviços, apoiar o desenvolvimento incremental de subsistemas em diferentes camadas, outra característica seria que uma camada ao sofrer uma alteração afeta apenas a camada adjacente, normalmente. [2]</p>

<p align="justify">Tem como vantagens a reutilização de camadas, as dependências tendem a permanecer locais minimizando os impactos entre camadas, flexibilização para organizar multi-níveis de abstração e é um modelo que permite trabalhar com sistemas de dinâmicas complexas. Porém, também possui desvantagens, a principal seria o "cascateamento" de alterações para as camadas superiores, quando o comportamento de uma camada inferior sofre adaptações e/ou mudanças e/ou adequações.[3]</p>

<p align="justify">A arquitetura do projeto é divida em 4 camadas sendo elas: </p>

- Apresentação: será responsável por qualquer serviço de apresentação e interface gráfica do Usuário;

- Game: será responsável por tudo que é necessário para executar a partida;

- Model: será responsável pela modelagem dos elementos a ser exibida para o usuário;

- Util: será responsável pelo gerenciamento de vários pontos da aplicação. Classes podem ser reaproveitadas e estendidas para outros projetos. 


## 7.4. Arquitetura Relaxada

<p align="justify">Esse conceito faz parte das diretrizes do estilo arquitetural N-Camadas. A arquitetura relaxada acontece quando há a necessidade de uma camada superior depender de mais de uma camada inferior.[4]</p>

<p align="justify">A arquitetura utilizada no projeto configura um caso de arquitetura relaxada. Em razão da camada de Apresentação depender das camadas Game e Util, e a Game depende das camadas Util e Model.</p>


# 8. Tamanho e Desempenho

<p align="justify">A aplicação será pequena e bastante simples, sem a utilização de requisições externas para funcionar. Devido a esses fatores, juntamente com o fato de rodar localmente , essa aplicação não tende a sofrer muitas quedas de desempenho, inclusive em máquinas com menor poder de processamento. </p>

# 9. Qualidade

<p align="justify">A arquitetura utilizada contribui em diversos aspectos. A camada Util com códigos de terceiros e/ou classes que podem ser aproveitadas em outros projetos possibilita a extensibilidade e reaproveitamento de código da aplicação. Por utilizar o estilo stand alone, a aplicação é autossuficiente, não depende de terceiros, é offline, o que contribui para a segurança e confiabilidade, ademais a arquitetura escolhida também pode trazer algumas desvantagens pois se a camada inferior sofre alterações, as camadas que são dependentes da mesma terão que sofrer alterações, ou seja, a arquitetura possui um alto acoplamento, já no quesito portabilidade, a mesma juntamente com a linguagem escolhida é um fator limitante pois a aplicação suporta apenas a plataforma PC.</p>

# 10. Referências Bibliográficas
>[1] - Slide 19 da aula 21 da disciplina de Arquitetura e Desenho de Software da UnB-Gama - Professora: Milene Serrano.  
>[2] - Slide 50 da aula 21 da disciplina de Arquitetura e Desenho de Software da UnB-Gama - Professora: Milene Serrano.  
>[3] - Slide 55 e 56 da aula 21 da disciplina de Arquitetura e Desenho de Software da UnB-Gama - Professora: Milene Serrano.  
>[4] - Slide 54 da aula 21 da disciplina de Arquitetura e Desenho de Software da UnB-Gama - Professora: Milene Serrano