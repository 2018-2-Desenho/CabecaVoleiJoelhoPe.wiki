# Jogador Inicia o Jogo em Plataforma Linux

## Objetivo:
* Abrir o jogo em sistemas operacionais Linux

## Contexto:
* O usuário gostaria de abrir o jogo em um sistema operacional que não roda, nativamente, arquivos .exe, diretamente pelo Java.

## Ator(es):
* Usuário

## Recursos:
* Java Runtime Enviroment
* Linux Command Line Interface
* Arquivo .jar do jogo
## Exceções:
* O usuário não possui o Java instalado em sua maquina.
* Os arquivos do jogo estão corrompidos

## Episódios:
### Episódio 1:
1. O usuário está em sua área de trabalho
2. O usuário abre o terminal
3. O usuário acessa a diretiva onde o arquivo .jar está localizado
4. O usuário torna o .jar executável através do comando "chmod +X jogo.jar"
5. Insere o comando "java -jar jogo.jar" no terminal