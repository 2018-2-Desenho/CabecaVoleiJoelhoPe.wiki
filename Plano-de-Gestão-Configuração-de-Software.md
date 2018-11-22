
## Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 06/08/2018 | 0.1 | Criação do Documento de GCS | Guilherme Marques |
| 06/08/2018 | 0.2 | Adicionando Politica de Commits, de Branches, Aprovação de Código e Uso de Issues | Guilherme Marques e Lucas Penido |
| 06/08/2018 | 0.3 | Adicionando tópicos de Introdução e Ferramentas| Lucas Pereira |
| 10/09/2018 | 0.4 | Adicionando diagrama de integração entre as ferramentas | Lucas Penido |
| 22/11/2018 | 0.5 | Atualizando documento com as ferramentas utilizadas e adicionando conclusão| Guilherme Marques |

# Sumário

[1. Introdução](#1-introdução)

[2. Ferramentas](#2-ferramentas)

[3. Diagrama de integração entre as ferramentas](#3-diagrama-de-integração-entre-as-ferramentas)

[4. Políticas](#4-políticas)

[5. Uso de Issues](#5-uso-de-issues)

---

## 1. Introdução

<p align = "justify">O presente documento tem como objetivos definir as ferramentas que serão utilizadas durante o desenvolvimento do software servindo de suporte para o mesmo. Também serão abordados os procedimentos de gerência e configuração de software a ser seguidos no projeto.</p>

## 2. Ferramentas

| Ferramenta | Versão | Descrição |
|:----:|:------:|:---------:|
| Git | - | Ferramenta para versionamento |
| GitHub | - | Local para hospedagem do repositório do projeto |
| NetBeans IDE | - | Editor de texto |
| CodeClimate | - | Ferramenta para análise estática do código, execução da switch e geração dos relatórios de testes |

### 2.1 Git

<p align = "justify">Para o versionamento do código será utilizado o Git, que é uma ferramenta de controle de versão descentralizada, possibilitando o trabalho cooperativo entre várias pessoas no mesmo código. O método de utilização consiste em realizar as alterações locais versionando o código e quando conveniente submeter ao repositório remoto.</p>

### 2.2 GitHub

<p align = "justify">Ferramenta utilizada para a hospedagem do repositório, controle de versão, revisão de código, marcação de atividades para os membros de time e documentação do projeto.</p>

### 2.3 NetBeans IDE

<p align = "justify">IDE adotada como padrão pela equipe. É utilizada por conta de suas ferramentas e uma ótima integração com Java que auxiliam de maneira eficiente no gerenciamento da equipe.</p>

### 2.4 CodeClimate

<p align = "justify">Ferramenta utilizada para análise estática de código, execução de suítes de teste e para geração de relatórios dos mesmos. Tem como objetivo facilitar a visualização dos dados obtidos através dos testes e da análise estática de código. Sua escolha se deu devido a sua simplicidade de utilização, além disso possui um diferencial crucial: sua integração com o Github.</p>


## 3. Diagrama de integração entre as ferramentas

<<<<<<< HEAD
![Versão 1](img/gcs/IntegracaoFerramentas.png)

<p align="center">Versão 1</p>

![Versão 2](img/gcs/IntegracaoFerramentasV2.png)
<p align="center">Versão 2</p>
=======
![Versão 2](img/gcs/IntegracaoFerramentasV2.png)
>>>>>>> 05905ced7afdc99f55f2ef0ac65e5810ddfdbef8

## 4. Políticas

### 4.1 Política de Commits

<p align = "justify">
Os commits devem ser criados logo em seguida à implementação de uma funcionalidade, descrevendo-a de forma sucinta e atômica. O texto deve descrever o que foi produzido, de forma resumida e em inglês com o tempo verbal no passado. Além disso, esse commit deve conter o número da issue correspondente, no seguinte formato:

```# <id da issue> - <Texto começando com letra maiúscula, verbo no passado, e com final>. ```

```Exemplo: #1 - Created user structure.```

</p>

### 4.2 Política de Branches

![](img/gcs/PoliticaBranchs.png)
<p align="center">Versão 1</p>

![](img/gcs/PoliticaBranchsV2.png)
<p align="center">Versão 2</p>


<p align = "justify">O repositório do projeto terá uma branch principal, sendo ela a branch estável, a <i>Master</i>.</p>

<p align = "justify">A Master será a branch estável do projeto, sendo ela proveniente da Devel quando o pull request for aprovado. Por decisão da equipe na politica de branches, nenhum membro será autorizado a fazer commits diretamente na <i>Master</i>.</p>

<p align = "justify">As branches auxiliares são para a criação das funcionalidades. Cada <i>User History</i> terá sua propria branch, criada a partir da <i>Master</i> e terá como nomenclatura o seguinte padrão: </p>

``` US[ID da User Story no backlog]-[Nome da User Story] ```

### 4.3 Política de Aprovação do Código

<p align = "justify"> Para a aprovação do código, esse deve estar todo funcional e de acordo com a folha de estilo. Após a conclusão das funcionalidade criadas nas branches auxiliares devem ser integradas à <i>Master</i>. Quando uma funcionalidade estiver estável e testada, deverá ser realizado um pull request para a <i>Master</i>. O label desse pull request deve ser igual ao nome da história de usuário desenvolvida e um comentário com <i>Resolved</i> #numero-da-branch.</p>

<p align = "justify">Qualquer pessoa tem a permissão para verificar e aprovar os pull requests. Caso as especificações definidas não tenham sido atendidas o mesmo deverá ser recusado.</p>

## 5. Uso de Issues

<p align = "justify">As issues serão criadas com o objetivo de mapear as histórias de usuário desenvolvidas, tendo assim um maior controle sobre elas. Com isso, conseguiremos manter o rastro dos commits com suas respectivas issues.</p>

<p align = "justify">As issues serão divididas em labels, para que se possa indicar a natureza da história de usuário. As labels definidas para o projeto serão:</p>

* Documentação: Utilizado para as issues que representam documentos.  
* História de usuário: Utilizado para as issues que representam histórias de usuário.  
* Refatoração: Utilizado para issues que representam refatoração do código.  

<p align = "justify"> O padrão do nome das issues terá o seguinte formato: US< número da história>-< Nome definido para a história pela equipe >. </p>

* Exemplo : "US01-UserStories".

### 6. Conclusão (Após a finalização do projeto)

<p align = "justify">O Plano de Gestão de Configuração de Software, teve que ser atualizado durante o semestre por conta da dificuldade das ferramenta e da ineficiencia delas em cumprir seus papeis. Algumas ferramentas de integração também foram retiradas por decisão do grupo, pois algumas dessas ferramentas não seriam utilizadas e portanto não faria sentido mante-las</p>


<p align = "justify">Mudanças feitas: </p>

* O Atom foi substituido pelo NetBeans por conta da integração dele com Java e as ferramentas já prontas da IDE NetBeans.

* As ferramentas Maven e Travis CI foram retiradas, pois não iriamos utiliza-las.

* A Política de Branchs também foi mudada para se adequar melhor à disciplina.