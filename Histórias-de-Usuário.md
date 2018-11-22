## Alteração no escopo

<p align="justify">O presente documento foi confeccionado baseado no escopo inicial e durante o desenvolvimento foram realizadas alterações desse escopo. Para verificá-las <a href="https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/Justificativa">clique aqui</a></p>

## Histórico de revisão
| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 27/09/2018 | 0.1 | Criação do documento | Gabriela Moraes |
| 25/09/2018 | 0.2 | Criação das histórias de usuário | Gabriela Moraes e Lucas Lermen |
| 20/11/2018 | 0.3 | Adicionando Introdução | Gabriela Moraes |
| 22/11/2018 | 0.4 | Adicionando segunda versão das histórias de usuário | Gabriela Moraes |

## Sumário

1. [Introdução](#1-introdução)
2. [Histórias de Usuário](#2-histórias-de-usuário)
3. [Referências](#3-referências)

## 1. Introdução
<p align="justify">São artefatos de desenvolvimento utilizados em sistemas geridos segundo metodologias ágeis e que descrevem de maneira simples uma funcionalidade a partir do ponto de vista do usuário. Utilizadas para organizar requisitos com foco nos objetivos do usuário e como o sistema alcança esses objetivos, e para fracionar os requisitos tornando a estimativa do esforço para realizar aquele objetivo mais fácil. Devem ser curtas, simples e claras. [1]</p>

## 2. Histórias de Usuário

## Primeira Versão
<p align="justify">As histórias descritas abaixo foram as previstas segundo o escopo inicial: </p>

### US01  -  Menu
>Eu, como jogador, desejo visualizar e escolher as opções do jogo por meio de um menu que será a tela inicial.

**Tasks**:
- [ ]  Deve possuir um botão de “Jogar”;
- [ ]  Deve possuir um botão de “Recuperar Progresso”;
- [ ]  Deve possuir um botão de “Configurações”;
- [ ]  Deve possuir um botão de “Ajuda”;
- [ ]  Deve possuir um botão de “Créditos”;
- [ ]  Deve possuir um botão de “Sair”;
- [ ]  Na parte superior deve ter o título do jogo;
- [ ]  Na parte inferior  deve ter breves instruções de como controlar o menu;
- [ ]  Deve ser controlado por meio do teclado;********
- [ ]  Deve ser construído de maneira que seja intuitivo para o usuário;

### US02  - Escolher modo de jogo
>Eu, como jogador, desejo escolher o modo de jogo por meio de um menu após selecionar a opção de “Jogar”.

**Tasks**:
- [ ]  Deve possuir um botão de “Single-Player”;
- [ ]  Deve possuir um botão de “Multiplayer”;
- [ ]  Deve possuir um botão de “Anterior” para voltar ao menu principal;
- [ ]  Deve possuir um botão de “Próximo” para avançar à escolha de personagem;
- [ ]  Na parte superior deve ter a instrução “Selecione o modo de jogo” ou algo similar;
- [ ]  Deve ser controlado por meio do teclado;********
- [ ]  Na parte inferior  deve ter breves instruções de como controlar o menu;
- [ ]  Deve ser construído de maneira que seja intuitivo para o usuário;


### US03  -  Selecionar Personagem
>Eu, como jogador, desejo selecionar um personagem para jogar.

**Tasks**:
- [ ] Deve possuir 8 personagens selecionáveis;
- [ ]  Na parte superior deve ter a instrução “Selecione o personagem” ou algo similar;
- [ ]  Deve possuir um botão de “Anterior” para voltar à escolha do modo de jogo;
- [ ]  Deve possuir um botão de “Próximo” para avançar à escolha da arena  ;
- [ ]  Deve ser controlado por meio do teclado;********
- [ ]  Na parte inferior  deve ter breves instruções de como controlar o menu;
- [ ]  Deve ser construído de maneira que seja intuitivo para o usuário;

### US04  -   Selecionar Arena
>Eu, como jogador, desejo selecionar uma arena para realizar a partida

**Tasks**:
- [ ] Deve possuir 8 arenas selecionáveis;
- [ ]  Na parte superior deve ter a instrução “Selecione a arena” ou algo similar;
- [ ]  Deve possuir um botão de “Anterior” para voltar à escolha do personagem;
- [ ]  Deve possuir um botão de “Próximo” para avançar à partida  ;
- [ ]  Deve ser controlado por meio do teclado;********
- [ ]  Na parte inferior  deve ter breves instruções de como controlar o menu;
- [ ]  Deve ser construído de maneira que seja intuitivo para o usuário;


### Épico  -  Jogar Partida
>Eu, como jogador, desejo jogar uma partida.

**Tasks**:
- [ ]  Mostrar quantidade de toques na bola;
- [ ]  Mostrar placar da partida;
- [ ]  Aplicar física de contato entre bola e personagem, bola e rede, além de rede personagem;
- [ ]  Os personagens devem ser controlados por meio do teclado;
- [ ]  Antes de iniciar a partida devem aparecer breves instruções de como controlar os personagens. Devem sumir assim que a partida for iniciada; 
- [ ] A bola não deve ultrapassar os limites da tela;
- [ ] No jogo, não terá bola fora.
- [ ] Para iniciar a partida, o jogador deve apertar a tecla “space”;
- [ ] A bola deve partir do jogador que ganhou o ponto;
- [ ] Ao deixar a bola cair, o ponto deve ser encerrado e computado para o jogador do campo oposto;
- [ ] Máximo de 3 toques na bola
- [ ] As partidas devem acabar quando um jogador atingir a marca de 7 pontos;
- [ ] Para um jogador ser declarado como vencedor, ele deve vencer a partida por 2 pontos ou mais de diferença. Ex: 7-5, 7-4, 8-6, 9-7, etc;


### US05 -  Abrir menu no meio da partida
>Eu, como jogador, desejo abrir o menu durante uma partida ou pausar a partida.

**Tasks**:
- [ ] Ao apertar a tecla “ESC” será acionado o menu;
- [ ] A partida deve ser pausada quando o botão for acionado;
- [ ] Deve possuir um botão de “Retomar a partida” para voltar à partida que foi pausada; 
- [ ] Deve possuir um botão de “Ajuda” para que o jogador possa visualizar os controles e regras;
- [ ] Deve possuir um botão de “Sair” para voltar ao menu principal;
- [ ]  Na parte inferior  deve ter breves instruções de como controlar o menu;


### US06 -  Iniciar partida no Modo Multiplayer
>Eu, como jogador, desejo iniciar uma partida entre dois jogadores.

**Tasks**:
- [ ] Na seleção de personagem, devem ser escolhidos dois personagens(Encontrar a melhor maneira de fazer isso);
- [ ] O personagem do jogador 1  será controlado por meio das teclas ASDW do teclado;
- [ ] O personagem do jogador 2 será controlado por meio das setas do teclado;

### US07 -  Iniciar partida no Modo Single-Player
>Eu, como jogador, desejo iniciar uma partida com somente um jogador.

**Tasks**:
- [ ] O jogador irá jogar a partida contra uma IA(inteligência artificial);
- [ ] Cada arena possui um adversário diferente, que será desbloqueado, juntamente com a arena, em caso de vitória de vitória do jogador;
- [ ] Depois de uma vitória, será apresentado uma senha para o jogador recuperar o progresso em um futuro; 

### US08 -  Selecionar a opção “Recuperar progresso” no Menu
>Eu, como jogador, desejo recuperar meu progresso obtido no modo Single-Player

**Tasks**:
- [ ] Na parte superior deve ter o título “Recuperar Progresso” ou algo similar;
- [ ] Deve ter a instrução “Digite a senha para recuperar o progresso” ou algo similar;
- [ ] Deve ter um campo para que o usuário digite a senha;
- [ ] A senha deve ser validada;
- [ ] Caso a senha seja inválida,  fornecer feedback para o usuário por meio de mensagem;
- [ ] Deve possuir um botão de “Voltar” para voltar ao menu principal; 
- [ ] Deve possuir um botão de “Recuperar progresso” para que o progresso seja recuperado caso a senha seja válida;

### US09 -  Selecionar a opção “Configurações” no Menu
>Eu, como jogador, desejo alterar as configurações do jogo.

**Tasks**:
- [ ] Na parte superior deve ter o título “Configurações” ou algo similar;
- [ ] Deve permitir que o usuário ajuste o volume do jogo;
- [ ] Deve possuir um botão “Anterior” para retornar ao menu principal;

### US10 -  Selecionar a opção “Ajuda” no Menu
>Eu, como jogador,  desejo visualizar os comandos e regras do jogo.

**Tasks**:
- [ ] Na parte superior deve ter o título “Ajuda” ou algo similar;
- [ ] Deve apresentar as regras do jogo e os controles;
- [ ] Deve possuir um botão “Anterior” para retornar ao menu principal

### US11 -  Selecionar a opção “Créditos” no Menu
>Eu, como jogador,  desejo visualizar quem são os desenvolvedores e os créditos de imagens e sons.

**Tasks**:
- [ ] Na parte superior deve ter o título “Créditos” ou algo similar;
- [ ] Deve apresentar o nome dos desenvolvedores, bem como os créditos para as imagens e sons;
- [ ] Deve possuir um botão “Anterior” para retornar ao menu principal

### US12 -  Selecionar a opção “Sair” no Menu
>Eu, como jogador,  desejo sair do jogo.

**Tasks**:
- [ ] A aplicação deve ser encerrada;

### US13 - Adicionar Powers

### US14 - Controlar o bloqueio dos personagens

### TS01 - Aplicar a parte de arte no jogo
>Eu, como desenvolvedor,  desejo adicionar a arte do jogo.

**Tasks**:
- [ ] Fazer skins para os personagens;
- [ ] Adicionar plano de fundo das arenas;
- [ ] Adicionar skin na bola;
- [ ] Adicionar skin na rede.

## Segunda Versão
<p align="justify">As histórias abaixo foram as utilizadas durante o desenvolvimento e com as devidas adequações de escopo: </p>

### US01 - Menu

>Eu, como jogador, desejo visualizar e escolher as opções do jogo por meio de um menu que será a tela inicial.

**Tasks**:
- [x]  Deve possuir um botão de “Jogar”;
- [ ]  Deve possuir um botão de “Recuperar Progresso”;
- [x]  Deve possuir um botão de “Configurações”;
- [x]  Deve possuir um botão de “Ajuda”;
- [x]  Deve possuir um botão de “Créditos”;
- [x]  Deve possuir um botão de “Sair”;
- [x]  Na parte superior deve ter o título do jogo;
- [x]  Na parte inferior  deve ter breves instruções de como controlar o menu;
- [x]  Deve ser controlado por meio do teclado;
- [x]  Deve ser construído de maneira que seja intuitivo para o usuário;

### US02 - Selecionar Personagem
>Eu, como jogador, desejo selecionar um personagem para jogar.

**Tasks**:
- [x] Deve possuir 8 personagens selecionáveis;
- [x]  Na parte superior deve ter a instrução “Selecione o personagem” ou algo similar;
- [ ]  Deve possuir um botão de “Anterior” para voltar à escolha do modo de jogo;
- [ ]  Deve possuir um botão de “Próximo” para avançar à escolha da arena  ;
- [x]  Deve ser controlado por meio do teclado;
- [x]  Na parte inferior  deve ter breves instruções de como controlar o menu;
- [x]  Deve ser construído de maneira que seja intuitivo para o usuário;


### US03 - Selecionar Arena
>Eu, como jogador, desejo selecionar uma arena para realizar a partida

**Tasks**:
- [x] Deve possuir 8 arenas selecionáveis;
- [x]  Na parte superior deve ter a instrução “Selecione a arena” ou algo similar;
- [ ]  Deve possuir um botão de “Anterior” para voltar à escolha do personagem;
- [ ]  Deve possuir um botão de “Próximo” para avançar à partida  ;
- [x]  Deve ser controlado por meio do teclado;
- [x]  Na parte inferior  deve ter breves instruções de como controlar o menu;
- [x]  Deve ser construído de maneira que seja intuitivo para o usuário;

### US04 - Selecionar a opção “Configurações” no Menu
>Eu, como jogador, desejo alterar as configurações do jogo.

**Tasks**:
- [x] Na parte superior deve ter o título “Configurações” ou algo similar;
- [ ] Deve permitir que o usuário ajuste o volume do jogo;
- [x] Deve possuir um botão “Menu principal” para retornar ao menu principal;

### US05 - Selecionar a opção “Ajuda” no Menu
>Eu, como jogador,  desejo visualizar os comandos e regras do jogo.

**Tasks**:
- [x] Na parte superior deve ter o título “Ajuda” ou algo similar;
- [x] Deve apresentar as regras do jogo e os controles;
- [x] Deve possuir um botão “Anterior” para retornar ao menu principal

### US06 - Selecionar a opção “Créditos” no Menu
>Eu, como jogador,  desejo visualizar quem são os desenvolvedores e os créditos de imagens e sons.

**Tasks**:
- [x] Na parte superior deve ter o título “Créditos” ou algo similar;
- [x] Deve apresentar o nome dos desenvolvedores, bem como os créditos para as imagens e sons;
- [x] Deve possuir um botão “Anterior” para retornar ao menu principal

### US07 - Selecionar a opção “Sair” no Menu
>Eu, como jogador,  desejo sair do jogo.

**Tasks**:
- [x] A aplicação deve ser encerrada;

### US08- Definir classes Character/ Player
>Eu, como usuário, desejo conseguir movimentar meu personagem pela tela .

**Tasks**:
- [x] Adicionar personagem com formato geométrico;
- [x] O personagem deve se movimentar no eixo X;
- [x] O personagem deve se movimentar no eixo Y.

### US09 - Definir classe Net
>Eu, como jogador,  desejo que o jogo possua uma rede que divida os campos.

**Tasks**:
- [x] Os jogadores não podem atravessar a rede;
- [x] A bola deve passar somente acima da rede.

### US10- Definir classe Ground

**A equipe optou por não personalizar o chão da arena, logo a história não foi implementada.**

### US11- Definir classe Ball
>Eu, como jogador,  desejo que o jogo possua uma bola com a qual eu possa jogar.

**Tasks**:

- [x] A bola deve colidir com as outras estruturas do jogo;
- [x] A bola deve possuir um tamanho menor que as outras entidades.

### US12 - Jogar game finalizado
>Eu, como jogador, desejo jogar uma partida completa do jogo.
- [x] Mostrar o placar;
- [x] Terminar o jogo com 7 pontos;
- [x] Menu no console;


### TS01 - Aplicar a parte de arte no jogo
Eu, como desenvolvedor,  desejo adicionar a arte do jogo.
**Tasks**:
- [x] Fazer skins para os personagens;
- [x] Adicionar plano de fundo das arenas;
- [x] Adicionar skin na bola;
- [x] Adicionar skin na rede.


### TS02 - Criar estrutura de sprites
Eu, como desenvolvedor, desejo definir a estrutura geral para os objetos que aparecerão na tela.
**Tasks**:
- [x] Definir a entidade abstrata geral;
- [x] Definir a entidade abstrata dinâmica;
- [x] Definir a entidade estática.

### TS03 - Criar estrutura de gerentes do jogo
Eu, como desenvolvedor, desejo definir a estrutura geral para os managers do jogo.
**Tasks**:
- [x] Definir o audio manager;
- [x] Definir o spriteAnimation manager;
- [x] Definir a image manager;
- [x] Definir a font manager;
- [x] Definir o input manager.

### TS04 - Adicionar o Main Loop
Eu, como desenvolvedor, desejo adicionar o código para o loop principal e a interface do jogo.
**Tasks**:
- [x] Adicionar o loop principal;
- [ ] Adicionar a interface do jogo;
- [x] Colocar a referência;

### TS05 - Criar classe Game
Eu, como desenvolvedor, desejo criar a classe Game.

**Tasks**:
- [x] Criar a classe Game e as respectivas classes relacionadas.


### TS06 - Integrar Menus
Eu, como desenvolvedor, desejo integrar os menus fazendo com que eles iniciem uma partida.

**Tasks**:
- [ ]  Após a escolha do segundo personagem, a partida deve ser iniciada;

- [ ]   A partida deve ser iniciada com a arena correta escolhida;

- [ ]  A partida deve ser iniciada com os personagens escolhidos;


### TS07 - Aplicar padrão de projeto Builder
Eu, como desenvolvedor, desejo aplicar o padrão de projeto Builder na criação da classe game.
**Tasks**:
- [x]  Criar classes seguindo a modelagem do padrão e adaptá-las ao contexto, se necessário;


### TS08 - Aplicar padrão State no Player

Eu, como desenvolvedor, desejo aplicar o padrão de projeto State na mudança de estados do personagem.

**Tasks**:
- [x]  Criar classes seguindo a modelagem do padrão e adaptá-las ao contexto, se necessário;



## 3. Referências
> [1] PRIMO, Glauco. User Stories – O que são? Como Usar?. Disponível em: http://blog.myscrumhalf.com/2011/10/user-stories-o-que-sao-como-usar/
