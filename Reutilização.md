## Histórico de revisão
| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 23/11/2018 | 0.1 | Criação do documento | Gabriela Moraes |

# Definição de Framework e suas características

<p align="justify">Segundo Mattsson (1996), Um framework é um arquitetura desenvolvida com o objetivo de atingir a máxima reutilização, representada como um conjunto de classes abstratas e concretas, com grande potencial de especialização.[1]</p>

## Hot-Spots
- Representam as partes do framework de aplicação que são específicas de sistemas individuais;
- São projetados para serem genéricos, cabendo adaptá-los às necessidades da aplicação;
- Normalmente, representados com classes abstratas. [2]

## Frozen-Spots
- Definem a arquitetura geral de um subsistema de software, ou seja, seus componentes básicos bem como os relacionamentos entre eles;
- Permanecem fixos em todas as instanciações do framework da aplicação;
- Também conhecidos como "core" do framework. [2]

# Tipos de Framework

## Framework Caixa Branca
<p align="justify">Reutilização provida por pontos flexíveis, normalmente, usando o conceito de herança e padrões de projeto específicos. É um Framework orientado a hot spots. [3]</p>

## Framework Caixa Preta
<p align="justify">Reutilização provida por composição. É um Framework orientado a frozen spots. [3]</p>

## Framework Caixa Cinza
<p align="justify">Híbrido Caixa Branca e Caixa Preta. É um framework que permite reutilização através de <i>hot spots</i> e composição. [3]</p>

# Aspectos de reutilização do Cabeça Vôlei Joelho e Pé
<p align="justify">A arquitetura proposta não pode ser classificada como um framework em sua totalidade, porém possui diversos aspectos similares.

<p align="justify">Se fosse estendida para um framework seria uma candidata do tipo <b>Caixa Branca</b>, já que a reutilização estaria nos pontos flexíveis ou hot-spots que seriam os padrões de projeto aplicados.</p> 

<p align="justify">Esses, também, candidatos a pontos flexíveis de reutilização podem ser visualizados <a href="https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/GoFs">clicando aqui</a> </p>

## Referências Bibliográficas
>[1] - Slide 8 da aula 24 da disciplina de Arquitetura e Desenho de Software da UnB-Gama - Professora: Milene Serrano.  
>[2] - Slide 12 da aula 24 da disciplina de Arquitetura e Desenho de Software da UnB-Gama - Professora: Milene Serrano.  
>[3] - Slide 23 da aula 24 da disciplina de Arquitetura e Desenho de Software da UnB-Gama - Professora: Milene Serrano.  