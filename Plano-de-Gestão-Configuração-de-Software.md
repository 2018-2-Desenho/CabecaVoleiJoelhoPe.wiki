
## Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 06/08/2018 | 0.1 | Criação do Documento de GCS | Guilherme Marques |
| 06/08/2018 | 0.2 | Adicionando Politica de Commits, de Branches, Aprovação de Código e Uso de Issues | Guilherme Marques e Lucas Penido |
| 06/08/2018 | 0.3 | Adicionando tópicos de Introdução e Ferramentas| Lucas Pereira |
| 10/09/2018 | 0.4 | Adicionando diagrama de integração entre as ferramentas | Lucas Penido |

# Sumário

[1. Introdução](#1-introdução)

[2. Ferramentas](#2-ferramentas)

[3. Diagrama de integração entre as ferramentas](#3-diagrama-de-integração-entre-as-ferramentas)

[4. Políticas](#4-políticas)

[5. Uso de Issues](#5-uso-de-issues)

---

## 1. Introdução

<p align = "justify">O presente documento tem como objetivos definir as ferramentas que serão utilizadas durante o desenvolvimento do software servindo de suporte para o mesmo. Aqui será abordado também como será os procedimentos de gerência e configuração de software que será seguida no projeto.</p>

## 2. Ferramentas

| Ferramenta | Versão | Descrição |
|:----:|:------:|:---------:|
| Git | - | Ferramenta para versionamento |
| GitHub | - | Local para hospedagem do repositório do projeto |
| Atom | - | Editor de texto |
| CodeClimate | - | Ferramenta para análise estática do código, execução da switch e geração dos relatórios de testes |
| Travis | - | Ferramenta de integração contínua |
| Maven | 3.5.4 |  Ferramenta de gerenciamento e compreensão |

### 2.1 Git

<p align = "justify">Ferramenta utilizada para o versionamento do código será utilizado o Git, consiste em uma ferramenta de controle de versão descentralizada, possibilitando o trabalho cooperativo entre várias pessoas no mesmo código. O método de utilização consiste em realizar as alterações locais versionando o código e quando conveniente é submetido ao repositório remoto.</p>

### 2.2 GitHub

<p align = "justify">Ferramenta utilizada para a hospedagem do repositório, controle de versão, revisão de código, marcação de atividades para os membros de time e documentação do projeto.</p>

### 2.3 Atom

<p align = "justify">Editor de texto adotado como padrão pela equipe. É utilizado este editor de texto devido aos seus plugins que auxiliam de maneira eficiente no gerenciamento da equipe.</p>

### 2.4 CodeClimate

<p align = "justify">Ferramenta utilizada para análise estática de código, execução de switch de teste e para geração de relatórios de testes que será utilizada para facilitar a visualização dos dados obtidos através dos testes e da análise estática de código. A escolha dessa ferramenta se deu a sua simplicidade de utilização e um diferencial crucial na escolha é por esta ferramenta possuir uma integração com o Github.</p>

### 2.5 TravisCI

<p align = "justify">Ferramenta utilizada para realizar a integração contínua, é através desta ferramenta que os testes serão executados a cada envio de atualização das branchs(push). O Travis CI também será de extrema importância na checagem de Pull Request.</p>

### 2.6 Maven

<p align = "justify">É uma ferramenta de gerenciamento de dependências e do ciclo de vida de projetos de software no sentido técnico. Vai nos ajudar com o controle das dependências do projeto e também na execução do projeto e dos testes localmente.</p>

## 3. Diagrama de integração entre as ferramentas

<img src="https://uploaddeimagens.com.br/images/001/606/186/original/Untitled_Diagram_%281%29.png?1536629693" height="650">

## 4. Políticas

### 4.1 Política de Commits

<p align = "justify">
Os commits devem ser criados logo em seguida à implementação de uma funcionalidade, descrevendo-a de forma sucinta e atômica. O texto deve descrever o que foi produzido, de forma resumida e em inglês com o tempo verbal no passado. Além disso, o commit deve conter o número da issue correspondente, no seguinte formato:

```# <id da issue> - <Texto começando com letra maiúscula, verbo no passado, e com final>. ```

```Exemplo: #1 - Created user structure.```

</p>

### 4.2 Política de Branches

![Politica de Branches](img/gcs/PoliticaBranchs.png)

<p align = "justify">O repositório do projeto terá duas branches principais, sendo uma a branch estável a <i>master</i> e outra a branch de desenvolvimento a <i>devel</i>.</p>

<p align = "justify">A branch master será a branch estável do projeto, sendo ela proveniente da branch de desenvolvimento quando o pull request for aprovado. Por decisão da equipe na politica de branches, nenhum membro será autorizado a fazer commits diretamente na branch master.</p>

<p align = "justify">A branch devel será a branch de desenvolvimento, onde todas as funcionalidades serão integradas para depois serem passadas para a branch master.</p>

<p align = "justify">As branches auxiliares são as branches para a criação das funcionalidades. Cada User History terá sua propria branch, criada a partir da branch de desenvolvimento e terá como nomenclatura o seguinte padrão: </p>

``` US[ID da User Story no backlog]-[Nome da User Story] ```

### 4.3 Política de Aprovação do Código

<p align = "justify"> Para a aprovação do código, ele deve estar todo funcional e estar de acordo com a folha de estilo. Após a conclusão das funcionalidade criadas nas branches auxiliares devem ser integradas à branch devel. Quando a funcionalidade integrada à devel estiver estável e testada, deverá ser realizado um pull request para branch master. O label do pull request deve ser igual ao nome da história de usuário desenvolvida.</p>

<p align = "justify">Qualquer pessoa tem a permissão para verificar e aprovar os pull requests. Caso as especificações definidas não tenham sido atendidas o pull request deverá ser recusado.</p>

## 5. Uso de Issues

<p align = "justify">As issues serão criadas com o objetivo de mapear os casos de uso e histórias de usuário desenvolvidas, tendo assim um maior controle sobre elas. Com isso conseguiremos manter o rastro dos commits com suas respectivas issues.</p>

<p align = "justify">As issues serão divididas em labels, para que se possa indicar a natureza da história de usuário. As labels definidas para o projeto serão:</p>

* Documentação: Utilizado para as issues que representam documentos.  
* História de usuário: Utilizado para as issues que representam histórias de usuário.  
* Refatoração: Utilizado para issues que representam refatoração do código.  

<p align = "justify"> O padrão do nome que as issues para história de usuário tera o seguinte formato: US< número da história>-< Nome definido para a história pela equipe >. </p>

* Exemplo : "US01-UserStories".
