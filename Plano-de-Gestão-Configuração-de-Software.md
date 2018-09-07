
## Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
|:--:|:--:|:--:|:--:|
| 06/08/2018 | 0.1 | Criação do Documento de GCS | Guilherme Marques |
| 06/08/2018 | 0.1 | Adicionando Politica de Commits, de Branches, Aprovação de Código e Uso de Issues | Guilherme Marques e Lucas Penido |






# Sumário

[1. Introdução](#1-introdução)

[2. Ferramentas](#2-ferramentas)

[3. Políticas](#3-políticas)

[4. Uso de Issues](#3-uso-de-issues)

---

## 1. Introdução

<p align = "justify"></p>

## 2. Ferramentas

| Ferramenta | Versão | Descrição |
|:----:|:------:|:---------:|


## 3. Políticas

### 3.1 Política de Commits

<p align = "justify">
Os commits devem ser criados logo em seguida à implementação de uma funcionalidade, descrevendo-a de forma sucinta e atômica. O texto deve descrever o que foi produzido, de forma resumida e em inglês com o tempo verbal no passado. Além disso, o commit deve conter o número da issue correspondente, no seguinte formato:

```# <id da issue> - <Texto começando com letra maiúscula, verbo no passado, e com final>. ```

```Exemplo: #1 - Created user structure.```

</p>

### 3.2 Política de Branches

![Politica de Branches](img/gcs/PoliticaBranchs.png)

<p align = "justify">O repositório do projeto terá duas branches principais, sendo uma a branch estável a <i>master</i> e outra a branch de desenvolvimento a <i>devel</i>.</p>

<p align = "justify">A branch master será a branch estável do projeto, sendo ela proveniente da branch de desenvolvimento quando o pull request for aprovado. Por decisão da equipe na politica de branches, nenhum membro será autorizado a fazer commits diretamente na branch master.</p>

<p align = "justify">A branch devel será a branch de desenvolvimento, onde todas as funcionalidades serão integradas para depois serem passadas para a branch master.</p>

<p align = "justify">As branches auxiliares são as branches para a criação das funcionalidades. Cada User History terá sua propria branch, criada a partir da branch de desenvolvimento e terá como nomenclatura o seguinte padrão: </p>

``` US[ID da User Story no backlog]-[Nome da User Story] ```

### 3.3 Política de Aprovação do Código

<p align = "justify"></p>

## 4. Uso de Issues

<p align = "justify"> </p>
