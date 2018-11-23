## Histórico de Revisão
Data|Descrição|Versão|Autor(es)
:--:|:--:|:--:|:--:
19/11/2018| 0.1| Criação do Documento| Thiago Ferreira
20/11/2018| 0.2| Adição Introdução do documento| Thiago Ferreira
21/11/2018| 0.3| Estruturação Documento e descrição GoF's| Thiago Ferreira
22/11/2018| 0.4| Adicionando introdução dos padrões e as listas das classes que estão usando os mesmos| Guilherme Marques
22/11/2018| 0.5| Pequenas adições| Lucas Pereira
23/11/2018| 0.6| Adicionando Imagem do Diagrama de Classe referente à cada GOF| Lucas Penido

## Introdução
Este artefato é responsável por documentar e explicitar os padrões arquiteturais aplicados no projeto da disciplina de Desenho e Arquitetura de Software. Os padrões GoF's aqui registrados são expostos com uma explicação do porque estes foram utilizados, juntamente com o código referente a aplicação do mesmo, sua diagramação adaptada ao código e uma breve explicação do propósito deste.
 
## O que são os GoF's?
Os GoF's são padrões documentados no livro escrito em 1995 pela gangue de quatro (gang of four), constituida por Erich Gamma, Richard Helm, Ralph Johnson e John Vlissides. Neste livro, os autores catalogaram padrões arquiteturais de códigos, que eles perceberam, ocorriam com frequência como solução para diversos problemas. Esses padrões eram divididos em três categorias. Os padrões criacionais, os estruturais e os comportamentais. Essas três categorias somam um total de 23 padrões arquiteturais que são conhecidos como padrões GoF.


# Padrões Aplicados no Projeto
* [Builder](https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/GoFs#builder)
* [State](https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/GoFs#state)
* [Singleton](https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/GoFs#singleton)
* [Flyweight](https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/GoFs#flyweight)
* [Observer](https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/GoFs#observer)
* [Strategy](https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/GoFs#strategy)

## Builder
<p align="justify">O padrão de projeto <i>Builder</i> que provem uma solução flexivel de problemas na criação de objetos em programação orientada a objeto. O padrão oferece a serparação da criação de objetos complexos da sua representação.</p>

<p align="justify">As classes que possuem esse padrão são:</p>
 
 * GameBuilderDirector,
 * AbstractGameBuilder,
 * GameBuilder.

![](./img/GOFS/Diagrama_de_Dominio_Builder.png)

[Imagem Ampliada](https://raw.githubusercontent.com/wiki/2018-2-Desenho/CabecaVoleiJoelhoPe/img/GOFS/Diagrama_de_Dominio_Builder.png)


## State
<p align="justify">O <i>State</i> é um padrão de projeto comportamental que altera seus comportamento entre estados pré-definidos.</p>

<p align="justify">As classes que possuem esse padrão são:</p>

 * _AbstractState_ com os seguintes estados: _StandingState_, _FallingState_, _JumpingState_, _WalkingState_.

![](./img/GOFS/Diagrama_de_Dominio_State.png)

[Imagem Ampliada](https://raw.githubusercontent.com/wiki/2018-2-Desenho/CabecaVoleiJoelhoPe/img/GOFS/Diagrama_de_Dominio_State.png)



## Singleton
<p align="justify">O <i>Singleton</i> é um padrão de projeto de criação para restringir a classe de criar apenas uma instância do objeto.</p>

<p align="justify">As classes que possuem esse padrão são:</p>

 * AudioManager,
 * FontManager,
 * ImageManager,
 * InputManager.

![](./img/GOFS/Diagrama_de_Dominio_Singleton_AudioManager.png)

![](./img/GOFS/Diagrama_de_Dominio_Singleton_FontManager.png)

![](./img/GOFS/Diagrama_de_Dominio_Singleton_ImageManager.png)

![](./img/GOFS/Diagrama_de_Dominio_Singleton_InputManager.png)

## Flyweight
<p align="justify">O <i>Flyweight</i> é um padrão de projeto que minimiza o uso de memória compartilhando o máximo de dados possível com objetos similares.</p>

<p align="justify">As classes que possuem esse padrão são:</p>

 * AudioManager,
 * FontManager,
 * ImageManager,
 * InputManager.

## Observer
<p align="justify">O padrão de projeto <i>Observer</i> em que um objeto, chamado <i>subject</i>, mantém uma lista de dependentes, chamados <i>observers</i>, que notifica eles automaticamente caso haja uma mudança de estado.</p>

<p align="justify">As classes que possuem esse padrão são:</p>

 * CollisionDetectorDynamic,
 * ColisionDetector.

![](./img/GOFS/Diagrama_de_Dominio_Observer.png)

[Imagem Ampliada](https://raw.githubusercontent.com/wiki/2018-2-Desenho/CabecaVoleiJoelhoPe/img/GOFS/Diagrama_de_Dominio_Observer.png)

## Strategy
<p align="justify">O padrão de projeto <i>Strategy</i> é um padrão comportamental no qual é mantida uma lista de algoritmos e é possível escolhe-los e muda-los em tempo de execução.</p>

<p align="justify">As classes que possuem esse padrão são:</p>

 * BufferStrategy.

Obs: Essa é uma classe interna do JDK da linguagem java, apenas estamos destacando que essa classe implementa o padrão Strategy.