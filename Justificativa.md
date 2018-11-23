## Histórico de revisão
| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 21/11/2018 | 0.1 | Criação do documento, Contexto da equipe, Retirada do modo Single-Player, Restrição na plataforma Linux, Falha na integração com a camada de Apresentação e Alterações nas regras do jogo | Gabriela Moraes |
| 22/11/2018 | 0.2 | Alterações dos comandos | Lucas Penido |
| 22/11/2018 | 0.3 | Alterações no GCS | Guilherme Marques |

## Contexto da equipe
<p align="justify">Nenhum dos integrantes possuía um alto nível de conhecimento em Java e em desenvolvimento de jogos, portanto, a curva de aprendizagem e novos desafios nunca antes enfrentados são fatores que não podem ser desconsiderados.</p>

## Retirada do modo Single-Player
<p align="justify">A equipe tomou a decisão de retirar o modo single-player previsto no escopo inicial baseado no contexto da equipe, nos prazos e pela opção de entregar o jogo com menos funcionalidades, mas com maior nível de qualidade no que for entregue.</p>

## Restrição na plataforma Linux
<p align="justify">A equipe testou o funcionamento do jogo na plataforma Linux e o mesmo não está funcionando adequadamente. Logo, a plataforma almejada pela equipe é somente o Windows.</p>

## Falha na integração com a camada de Apresentação
<p align="justify">Os menus da camada de <b>apresentação</b> foram desenvolvidos em paralelo ao jogo no intuito de otimizar o prazo e o planejamento, porém por falhas de comunicação foram utilizadas lógicas diferentes. Foram realizadas diversas tentativas de integração e duas reuniões com esse objetivo sem sucesso, então a equipe optou por focar na aplicação de padrões de projeto e arquiteturais, e fazer um menu na classe Main executado no console para demonstrar as funcionalidades de <b>escolha de personagem, escolha de arena, opção de jogar e opção de sair</b> que seriam desempenhadas pelo menu da camada de apresentação.</p>

<p align="justify">Os menus da camada de apresentação podem ser vistos executando o método <i>Main</i> da classe <i>Apresentacao</i> presente no pacote <i>apresentacao</i>. Demonstração abaixo: </p>

### Menu Principal

![](./img/prints_dos_menus/print_MenuPrincipal.png)

### Menu Configurações

![](./img/prints_dos_menus/print_MenuConfigurações.png)

### Menu Ajuda

![](./img/prints_dos_menus/print_MenuAjuda.png)

### Menu Créditos

![](./img/prints_dos_menus/print_MenuCreditos.png)

### Menu Escolha de Arena

![](./img/prints_dos_menus/print_EscolhaArena.png)

### Menu Escolha do Jogador

- Jogador 1

![](./img/prints_dos_menus/print_EscolhaJogador1.png)

- Jogador 2

![](./img/prints_dos_menus/print_EscolhaJogador2.png)

## Alterações nas regras do jogo
<p align="justify">Novamente devido ao contexto da equipe e prazos, as seguintes regras sofreram alterações e/ou não foram implementadas:</p>

- 3 toques
- Vantagem de 2 pontos
- Retirada de powers

<p align="justify"> Como o jogo está funcionando:</p>

- O ponto é contabilizado quando a bola atinge o chão;


- A partida se encerra quando um dos jogadores obtém 7 pontos primeiro, não havendo mais a diferença de dois no caso de placar 6-6;

## Alterações nos comandos do jogo
<p align="justify">Devido à redução do escopo e consequentemente à não implementação de algumas regras, alguns comandos foram retirados:</p>

- Não há liberação de poderes com as teclas _espaço_ e _Crtl_
- O personagem não abaixa, teclas _S_ e ↓
- Não há opção de pausar, para sair do jogo usa-se a tecla _Esc_

## Alterações no [GCS](https://github.com/2018-2-Desenho/CabecaVoleiJoelhoPe/wiki/Plano-de-Gest%C3%A3o-Configura%C3%A7%C3%A3o-de-Software)

<p align = "justify">O Plano de Gestão de Configuração de Software, teve que ser atualizado durante o semestre por conta da dificuldade das ferramenta e da ineficiencia delas em cumprir seus papeis. Algumas ferramentas de integração também foram retiradas por decisão do grupo, pois algumas dessas ferramentas não seriam utilizadas e portanto não faria sentido mante-las</p>


<p align = "justify">Mudanças feitas: </p>

* O Atom foi substituido pelo NetBeans por conta da integração dele com Java e as ferramentas já prontas da IDE NetBeans.

* As ferramentas Maven e Travis CI foram retiradas, pois não iriamos utiliza-las.

* A Política de Branchs também foi mudada para se adequar melhor à disciplina.