## Alteração no escopo

<p align="justify">O presente documento foi confeccionado baseado no escopo inicial e durante o desenvolvimento foram realizadas alterações desse escopo. Para verificá-las <a href="https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/Justificativa">clique aqui</a></p>

## Histórico de revisão
| Data | Versão | Descrição | Autor |
|-|-|-|-|
| 26/08/2018 | 0.1 | Criação do documento | Lucas Siqueira e Lucas Pereira |
| 26/08/2018 | 0.2 | Observação Sports Heads - Volleyball | Lucas Siqueira e Lucas Pereira |
| 26/08/2018 | 0.3 | Observação Crab Ball | Lucas Siqueira e Lucas Pereira |
| 27/08/2018 | 0.4 | Linkagem dos léxicos | Lucas Siqueira |

## Sumário

1. [Introdução](#1-introdução)
2. [Sports Heads - Volleyball](#2-sports-heads---volleyball)
3. [Crab ball](#3-crab-ball)
4. [Conclusão](#4-conclusão)
5. [Referências](#5-referências)


## 1. Introdução

<p align="justify">A observação é uma técnica de elicitação que possibilita observar as tarefas sendo executadas pelos interessados sem interferir no ambiente [1], como o nosso contexto trata-se de um jogo ainda não implementado, utilizamos da observação participativa para levantar requisitos a partir de jogos já existentes que implementam uma ideia de jogo semelhante a desejada.</p>

Jogos utilizados na observação:
- Sports Heads [2].
- Crab Ball [3].

## 2. Sports Heads - Volleyball:

O usuário ao abrir o jogo tem seguites opções: 
* Começar um novo jogo.
* Continuar um jogo a partir de seu progresso anterior.
* Jogar com um amigo.
* Ver as [regras](https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/L%C3%A9xicos#29-regras) do jogo.
* Silenciar sons do jogo.

O usuário selecionou a opção de novo jogo:
* Uma tela com as fases e a opção de selecionar [personagens](https://github.com/2018-2-Desenho/JogoLegal/wiki/L%C3%A9xico#9-personagens) foi iniciada.
* Apenas a 1 fase está disponível e as outras bloqueadas.
* O usuário seleciona um oponente e a tela do jogo é aberta.
* O jogo é inicializado.

O usuário selecionou a opção de continuar a partir de seu progresso anterior:
* Uma tela com as fase e a opção de selecionar [personagens](https://github.com/2018-2-Desenho/JogoLegal/wiki/L%C3%A9xico#9-personagens) foi iniciada.
* As fases que já foram passadas continuam desbloqueadas e as que ainda não foram passadas continuam bloqueadas.
* O usuário seleciona um oponente e a tela do jogo é aberta.
* O jogo é inicializado.

O usuário selecionou a opção de ver as [regras](https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/L%C3%A9xicos#29-regras) do jogo:
* É aberta uma tela explicando as [regras](https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/L%C3%A9xicos#29-regras) e os [powers](https://github.com/2018-2-Desenho/JogoLegal/wiki/L%C3%A9xico#1-powers) do jogo.

O usuário selecionou a opção de jogar com amigo:
* Uma aba para que os jogadores escolham seus [personagens](https://github.com/2018-2-Desenho/JogoLegal/wiki/L%C3%A9xico#9-personagens) e o campo de jogo é aberta.
* O jogo é inicializado.

O usuário jogando:
* O usuário aperta a tecla space para iniciar.
* Na tela é mostrado o número de toques disponíveis, o placar, as teclas usadas para jogar, o número de pontos para ganhar.
* O usuário pode pausar o jogo apertando o pause com o mouse.
* O usuário pode voltar para o [menu](https://github.com/2018-2-Desenho/JogoLegal/wiki/L%C3%A9xico#8-menu) apertando o [menu](https://github.com/2018-2-Desenho/JogoLegal/wiki/L%C3%A9xico#8-menu) com o mouse.
* Para jogar o usuário mexe seu [personagem](https://github.com/2018-2-Desenho/JogoLegal/wiki/L%C3%A9xico#9-personagens) com as setas e bate na bola com a mão usando a tecla “space”.
* [Powers](https://github.com/2018-2-Desenho/JogoLegal/wiki/L%C3%A9xico#1-powers) aparecem na tela e são ativados assim que a bola os atinge.
* Ao iniciar o ponto a bola vai automaticamente para o lado do jogador que ganhou o ponto anterior.
* Ao deixar a bola cair o ponto é computado e é iniciado outro ponto.
* Ao fazer 7 pontos a partida é encerrada.

## 3. Crab ball

O usuário ao abrir o jogo tem a seguinte opção:
- Play Now ou jogar agora em tradução livre.
- O jogo é inicializado.

O usuário jogando:
- A bola é jogada inicialmente na direção do Crab controlado pela CPU.
- São exibidos na tela os comandos de controle do seu Crab.
- São exibidas na tela bolas que representam a quantidade de pontos que você pode levar para se manter vivo no jogo.
- É exibido seu seu score logo acima da parede que separa o campo.
- São exibidos indicadores que sinalizam qual é o seu Crab e qual Crab está sendo controlado pela CPU.
- Ao acabarem as bolas que representam suas chances restantes no jogo, a partida é encerrada.

Após o encerramento da partida o usuário tem a seguinte opção:
- Play again ou jogar novamente em tradução livre.
- O jogo é inicializado.

## 4. Conclusão

<p align="justify">Ao jogar os dois jogos chegamos a conclusão que o Sports Heads - Volleyball [2] se aproxima do que queremos em relação a  <a href="https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/L%C3%A9xicos#8-menu">menus</a>, opções, <a href="https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/L%C3%A9xicos#29-regras">regras</a> e questões relacionadas à interação do usuário com o jogo, no entanto deixa bastante a desejar na questão de jogabilidade, pois apresenta uma jogabilidade complicada, que acaba comprometendo a diversão que o jogo deveria proporcionar. Já o Crab Ball [3] ao nosso ver é bastante ruim em relação a <a href="https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/L%C3%A9xicos#8-menu">menus</a>, opções, <a href="https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/L%C3%A9xicos#29-regras">regras</a> e interação com o usuário, mas possui uma jogabilidade mais ajustada proporcionando mais diversão e imersão ao jogador. Tendo em vista os pontos positivos e negativos citados acima ganhamos uma boa base para realização de uma introspecção.</p>

## 5. Referências

>[1]  Slide da aula 07 da disciplina de Requisitos de Software da UnB-Gama - Professores: Milene Serrano e Maurício Serrano  
>[2] Sports Heads Volleyball. Disponível em http://www.clickjogos.com.br/jogos/sports-heads-volleyball/  
>[3] Crab Ball. Disponível em http://www.clickjogos.com.br/Jogos-online/Esportes/Crab-Ball/ 
