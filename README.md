# LabControl IFPA

### Sistema de Controle e Gerenciamento de Empréstimos de Equipamentos e Periféricos de Laboratório

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white)
![Astah](https://img.shields.io/badge/Astah-UML-purple?style=for-the-badge)
![Testes](https://img.shields.io/badge/Testes-46_aprovados-success?style=for-the-badge)

> Projeto acadêmico desenvolvido pelo Grupo 3, na disciplina de
> Programação Móvel do Instituto Federal do Pará — Campus Tucuruí.

<!-- INSERIR AQUI A LOGO OU FOTO DE APRESENTAÇÃO DO SISTEMA -->

---

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Problemática](#problemática)
- [Objetivos](#objetivos)
- [Evolução do projeto](#evolução-do-projeto)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Funcionalidades](#funcionalidades)
- [Arquitetura do sistema](#arquitetura-do-sistema)
- [Regras de negócio](#regras-de-negócio)
- [Modelagem UML inicial](#modelagem-uml-inicial)
- [Modelagem UML atualizada](#modelagem-uml-atualizada)
- [Banco de dados](#banco-de-dados)
- [Interface do sistema](#interface-do-sistema)
- [Comunicação com a API](#comunicação-com-a-api)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Como executar](#como-executar)
- [Acesso pelo celular](#acesso-pelo-celular)
- [Testes e validação](#testes-e-validação)
- [Melhorias futuras](#melhorias-futuras)
- [Equipe](#equipe)

---

## Sobre o projeto

O **LabControl IFPA** é um sistema desenvolvido para auxiliar
no gerenciamento de empréstimos e devoluções de equipamentos
e periféricos utilizados nos laboratórios da instituição.

A aplicação permite cadastrar alunos, gerenciar equipamentos,
registrar empréstimos, controlar a disponibilidade dos itens,
registrar devoluções e consultar o histórico de movimentações.

Inicialmente, o projeto foi desenvolvido utilizando Java,
Programação Orientada a Objetos e integração com o banco de
dados MySQL.

Posteriormente, para a disciplina de Programação Móvel,
foi desenvolvida uma interface web responsiva, permitindo
a utilização do sistema tanto em computadores quanto em
dispositivos móveis, por meio do navegador.

---

## Problemática

O controle manual dos equipamentos de laboratório dificulta
a identificação dos responsáveis pelos empréstimos, o
acompanhamento das devoluções e a consulta da disponibilidade
dos recursos.

Equipamentos como teclados, mouses, monitores, notebooks,
cabos e outros periféricos precisam ser acompanhados
individualmente.

Entre os principais problemas identificados estão:

- Dificuldade para identificar quem está utilizando um equipamento;
- Falta de controle sobre a disponibilidade dos itens;
- Possibilidade de empréstimos duplicados;
- Perda do histórico de movimentações;
- Dificuldade para acompanhar empréstimos ativos;
- Dependência de registros manuais;
- Falta de centralização das informações.

O LabControl IFPA foi desenvolvido como uma proposta de
solução informatizada para esses problemas.

---

## Objetivos

### Objetivo geral

Desenvolver um sistema informatizado para controlar e
gerenciar os empréstimos e devoluções de equipamentos
e periféricos dos laboratórios do IFPA.

### Objetivos específicos

- Centralizar as informações em um banco de dados;
- Informatizar o cadastro de alunos e equipamentos;
- Controlar a disponibilidade individual dos equipamentos;
- Registrar empréstimos e devoluções;
- Impedir empréstimos duplicados;
- Preservar o histórico das movimentações;
- Garantir a integridade dos registros;
- Aplicar conceitos de Programação Orientada a Objetos;
- Utilizar modelagem UML na construção do software;
- Desenvolver uma interface responsiva para dispositivos móveis;
- Validar o funcionamento do sistema por meio de testes.

---

## Evolução do projeto

O desenvolvimento do LabControl IFPA ocorreu em etapas,
partindo da modelagem até a construção de uma aplicação
integrada com interface web responsiva.

### 1. Levantamento de requisitos

Identificação dos problemas relacionados ao controle
manual dos equipamentos e definição das funcionalidades
necessárias para o sistema.

### 2. Modelagem UML

Elaboração dos diagramas utilizando a ferramenta Astah,
representando os atores, funcionalidades, classes,
relacionamentos e fluxos de funcionamento.

### 3. Desenvolvimento em Java

Implementação das classes, atributos, métodos e regras
de negócio utilizando Programação Orientada a Objetos.

### 4. Integração com o MySQL

Construção da estrutura do banco de dados e implementação
da conexão utilizando JDBC, permitindo a persistência
das informações.

### 5. Desenvolvimento da interface mobile

Criação de uma interface web utilizando HTML, CSS e
JavaScript, adaptada para diferentes tamanhos de tela.

Essa etapa permitiu aproveitar a implementação Java
existente, sem a necessidade de reconstruir toda a
aplicação em outra linguagem.

### 6. Integração entre frontend e backend

Implementação de um servidor HTTP em Java para permitir
a comunicação entre a interface e as regras de negócio,
utilizando requisições HTTP e respostas JSON.

### 7. Atualização dos diagramas

Revisão da modelagem UML para representar as novas
funcionalidades e a integração entre a interface,
o servidor Java e o banco de dados.

### 8. Testes e validação

Realização de verificações relacionadas aos cadastros,
conexão com o banco, regras de negócio, empréstimos,
devoluções, transações e comunicação HTTP.

---

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Java | Backend, classes e regras de negócio |
| JDK 21 ou superior | Compilação e execução da aplicação |
| MySQL 8.0 | Banco de dados relacional |
| JDBC | Comunicação entre Java e MySQL |
| MySQL Connector/J | Driver de conexão com o banco |
| HTML5 | Estrutura das telas |
| CSS3 | Estilização e responsividade |
| JavaScript | Interatividade e comunicação com a API |
| HTTP Server do JDK | Servidor responsável pelas requisições |
| JSON | Formato das respostas da API |
| IntelliJ IDEA | Ambiente de desenvolvimento |
| Astah UML | Construção dos diagramas |
| MySQL Workbench | Gerenciamento do banco de dados |
| Git | Controle de versões |
| GitHub | Armazenamento e documentação do projeto |

---

## Funcionalidades

### Dashboard

- Visualização do total de alunos cadastrados;
- Visualização do total de equipamentos;
- Consulta de equipamentos disponíveis;
- Consulta de equipamentos emprestados;
- Atalhos para as principais operações.

### Gerenciamento de alunos

- Cadastro de alunos;
- Registro do nome e matrícula;
- Consulta de alunos cadastrados;
- Pesquisa de registros;
- Edição de nome e matrícula;
- Validação de matrículas;
- Exportação de registros em CSV.

### Gerenciamento de equipamentos

- Cadastro de equipamentos e periféricos;
- Identificação individual dos itens;
- Consulta de equipamentos;
- Edição das informações;
- Filtro por disponibilidade;
- Exportação dos registros em CSV.

Cada equipamento cadastrado representa uma unidade física.

Por exemplo, dois teclados iguais devem possuir registros
e identificadores diferentes, permitindo o controle
individual de cada unidade.

### Gerenciamento de empréstimos

- Seleção do aluno responsável;
- Seleção de um equipamento disponível;
- Validação da existência dos registros;
- Registro da data do empréstimo;
- Atualização automática da disponibilidade;
- Registro do status ATIVO;
- Bloqueio de empréstimos duplicados.

### Gerenciamento de devoluções

- Consulta dos empréstimos ativos;
- Confirmação da devolução;
- Registro da data de devolução;
- Atualização do status para FINALIZADO;
- Liberação automática do equipamento;
- Bloqueio de devoluções repetidas.

### Histórico de movimentações

- Consulta dos empréstimos realizados;
- Identificação do aluno e do equipamento;
- Consulta das datas de empréstimo e devolução;
- Pesquisa de movimentações;
- Filtro por período;
- Filtro por situação;
- Exportação do histórico em CSV.

---

## Arquitetura do sistema

O LabControl IFPA foi organizado de forma a separar
a camada de apresentação, a lógica de negócio e
a persistência dos dados.

```mermaid
flowchart TD
    A["Computador ou celular"] --> B["Interface HTML, CSS e JavaScript"]
    B -->|"HTTP"| C["ServidorMobile"]
    C --> D["RepositorioMobile"]
    D --> E["LaboratorioService"]
    E --> F["ConexaoMySQL / JDBC"]
    F --> G[("MySQL")]
    C -->|"Resposta JSON"| B
```

### Frontend

Responsável pela apresentação das informações e pela
interação com o operador.

Foi desenvolvido utilizando HTML, CSS e JavaScript,
com adaptação para telas de diferentes dimensões.

### Backend

Desenvolvido em Java, sendo responsável pelo
processamento das requisições, validação das informações,
aplicação das regras de negócio e comunicação com o banco.

### Banco de dados

Responsável pelo armazenamento persistente dos alunos,
equipamentos e empréstimos.

### Comunicação entre as camadas

A interface envia requisições HTTP ao servidor Java.

O servidor processa a solicitação, executa as validações
necessárias, realiza as operações no MySQL utilizando
JDBC e retorna uma resposta em JSON.

---

## Regras de negócio

| Código | Regra |
|---|---|
| RN01 | O aluno deve estar cadastrado para realizar um empréstimo. |
| RN02 | O equipamento deve existir no banco de dados. |
| RN03 | Apenas equipamentos disponíveis podem ser emprestados. |
| RN04 | Um equipamento não pode possuir dois empréstimos ativos simultaneamente. |
| RN05 | Ao registrar um empréstimo, o equipamento torna-se indisponível. |
| RN06 | Todo novo empréstimo recebe o status ATIVO. |
| RN07 | Apenas empréstimos ativos podem ser finalizados. |
| RN08 | A devolução deve registrar a data de retorno. |
| RN09 | Após a devolução, o status passa para FINALIZADO. |
| RN10 | O equipamento volta a ficar disponível após a devolução. |
| RN11 | Devoluções duplicadas são bloqueadas. |
| RN12 | Em caso de falha na transação, as alterações não confirmadas são desfeitas. |
| RN13 | O histórico deve ser preservado após a finalização do empréstimo. |
| RN14 | O serviço valida nome, matrícula e identificadores. |

### Controle de transações

As operações de empréstimo e devolução utilizam
transações no banco de dados.

O `commit` confirma as alterações realizadas,
enquanto o `rollback` desfaz as alterações não
confirmadas em caso de falha.

Esse mecanismo evita inconsistências, como registrar
um empréstimo sem atualizar a disponibilidade do
equipamento.

Também são utilizados bloqueios durante operações
concorrentes para controlar tentativas simultâneas
de empréstimo de uma mesma unidade.

---

## Modelagem UML inicial

A primeira etapa da modelagem foi realizada utilizando
a ferramenta Astah UML.

Os diagramas iniciais representavam a estrutura
original do sistema Java, antes da implementação
da interface web responsiva.

### Diagrama de casos de uso inicial

O diagrama inicial apresenta o ator `ADM_LAB`,
responsável pelas principais operações do sistema:

- Cadastrar aluno;
- Cadastrar equipamento;
- Registrar empréstimo;
- Registrar devolução.

Esse diagrama auxiliou na identificação das
funcionalidades essenciais da aplicação.

<!-- INSERIR IMAGEM DO DIAGRAMA DE CASOS DE USO INICIAL -->

### Diagrama de classes inicial

O diagrama de classes inicial representa as classes
Aluno, Equipamento e Emprestimo, além das classes
responsáveis pelo acesso ao banco e pelo controle
das operações.

A modelagem serviu como base para a implementação
dos atributos, métodos e relacionamentos em Java.

<!-- INSERIR IMAGEM DO DIAGRAMA DE CLASSES INICIAL -->

### Diagramas de sequência iniciais

Os diagramas de sequência representam a ordem das
interações entre os componentes do sistema durante
as operações de empréstimo e devolução.

Esses diagramas permitiram compreender como as
solicitações são processadas e como as informações
são registradas no banco de dados.

#### Sequência de empréstimo inicial

<img width="1700" height="1600" alt="image" src="https://github.com/user-attachments/assets/d7d60aae-ad1a-4043-94b4-f9a95586e9b5" />


#### Sequência de devolução inicial

<img width="1700" height="1600" alt="image" src="https://github.com/user-attachments/assets/93f665c0-cbda-430d-a190-c7ba29405c54" />


---

## Modelagem UML atualizada

Com a evolução do sistema para uma aplicação web
responsiva, foi necessário atualizar os diagramas
para representar as novas funcionalidades e os
componentes adicionados à arquitetura.

As classes principais foram preservadas, mas a
modelagem passou a representar também a integração
entre a interface HTML, o servidor Java, o serviço
de negócio e o MySQL.

### 1. Diagrama de casos de uso

O diagrama atualizado apresenta o ator ADM_LAB,
responsável pela utilização das funcionalidades
administrativas do sistema.

Além das operações iniciais, foram acrescentadas
funcionalidades de consulta, atualização dos
cadastros e acompanhamento do histórico.

O aluno participa como entidade vinculada ao
empréstimo, não como operador da aplicação.

O ator administrativo representa o papel de quem
opera o sistema, não uma funcionalidade de login
ou autenticação implementada.

<p align="center">

  <img width="945" height="1168" alt="image" src="https://github.com/user-attachments/assets/88181637-9709-41a0-89d1-35e5b8e3c554" />
</p>


### 2. Diagrama de classes do domínio

O diagrama de classes do domínio representa as
principais entidades do sistema e seus relacionamentos.

#### Classe Aluno

Representa o estudante responsável pelo empréstimo.

Atributos:

- id;
- nome;
- matricula.

#### Classe Equipamento

Representa uma unidade física disponível no laboratório.

Atributos:

- id;
- nome;
- disponivel.

#### Classe Emprestimo

Representa a movimentação de um equipamento vinculada
a um aluno.

Atributos:

- id;
- idAluno;
- idEquipamento;
- dataEmprestimo;
- dataDevolucao;
- status.

#### Relacionamentos

Um aluno pode possuir vários empréstimos ao longo
do tempo.

Um equipamento também pode participar de vários
empréstimos ao longo do seu histórico, mas não pode
possuir mais de um empréstimo ativo simultaneamente.

Cada empréstimo está associado a exatamente um
aluno e um equipamento.

<p align="center">
  <img width="1135" height="593" alt="image" src="https://github.com/user-attachments/assets/26830649-86d5-4f31-bab2-d8b5bff64cd7" />

</p>

<p align="center">
  <em>Figura 2 — Diagrama de classes do domínio.</em>
</p>

### 3. Diagrama de classes da estrutura Java

Este diagrama representa a organização técnica
da implementação e a integração entre os
componentes da aplicação.

#### Classes DAO

As classes Data Access Object organizam as
operações relacionadas aos dados.

- AlunoDAO;
- EquipamentoDAO;
- EmprestimoDAO.

#### ConexaoMySQL

Responsável por estabelecer a conexão entre
a aplicação Java e o banco de dados MySQL.

#### LaboratorioService

Responsável por concentrar as regras de negócio,
validações e operações do sistema.

#### RepositorioMobile

Componente utilizado pela aplicação web para
acessar as operações disponibilizadas pelo
LaboratorioService.

#### ServidorMobile

Responsável por disponibilizar as telas,
receber as requisições HTTP e retornar
as respostas da API.

#### Main

Responsável pelas verificações do sistema e
pelas opções de execução e apresentação.

<p align="center">
  <img width="1750" height="1493" alt="image" src="https://github.com/user-attachments/assets/309aede5-904d-4016-841c-c0205fd52733" />

</p>

<p align="center">
  <em>Figura 3 — Diagrama da estrutura Java e integração.</em>
</p>

### 4. Diagrama de sequência de empréstimo

O diagrama apresenta a interação entre a interface,
o servidor Java, o serviço e o banco de dados
durante o registro de um empréstimo.

O fluxo ocorre da seguinte maneira:

1. O operador seleciona um aluno e um equipamento.
2. A interface envia a solicitação ao servidor.
3. O serviço verifica a existência do aluno.
4. O serviço verifica o equipamento e sua disponibilidade.
5. O empréstimo é registrado com status ATIVO.
6. O equipamento torna-se indisponível.
7. A transação é confirmada.
8. O resultado é apresentado na interface.

Caso alguma validação ou operação falhe,
o sistema impede a conclusão e desfaz
as alterações não confirmadas, quando necessário.

<p align="center">
  <img width="1700" height="1600" alt="image" src="https://github.com/user-attachments/assets/5c33afca-d022-4f17-b60e-6ce3a503badf" />

</p>

<p align="center">
  <em>Figura 4 — Diagrama de sequência de empréstimo.</em>
</p>

### 5. Diagrama de sequência de devolução

O diagrama apresenta o fluxo executado durante
a devolução de um equipamento.

1. O operador seleciona um empréstimo ativo.
2. A interface envia a solicitação de devolução.
3. O servidor encaminha a operação ao serviço.
4. O serviço verifica a situação do empréstimo.
5. A data de devolução é registrada.
6. O status passa para FINALIZADO.
7. O equipamento torna-se disponível novamente.
8. A transação é confirmada.
9. A interface apresenta o resultado da operação.

O registro permanece armazenado no histórico
mesmo após a finalização do empréstimo.

<p align="center">
  <img width="1700" height="1600" alt="image" src="https://github.com/user-attachments/assets/fff76e58-0844-4f7f-9095-a4f15db73cef" />

</p>

<p align="center">
  <em>Figura 5 — Diagrama de sequência de devolução.</em>
</p>

### Comparação entre as modelagens

| Modelagem inicial | Modelagem atualizada |
|---|---|
| Operações essenciais | Operações de cadastro, edição e consulta |
| Implementação Java original | Integração Java e interface web |
| Classes principais do domínio | Domínio e estrutura técnica detalhada |
| Controle de empréstimos | Regras centralizadas no serviço |
| Fluxos originais | Fluxos iniciados pela interface HTML |
| Persistência no MySQL | Persistência com integração à API HTTP |

---

## Banco de dados

O banco de dados foi desenvolvido utilizando
MySQL 8.0, com integração à aplicação Java
por meio do JDBC.

### Nome do banco

`controle_laboratorio_novo`

### Tabela aluno

| Campo | Tipo | Descrição |
|---|---|---|
| id | INT | Chave primária |
| nome | VARCHAR(150) | Nome do aluno |
| matricula | VARCHAR(30) | Matrícula institucional |

### Tabela equipamento

| Campo | Tipo | Descrição |
|---|---|---|
| id | INT | Chave primária |
| nome | VARCHAR(150) | Nome do equipamento |
| disponivel | BOOLEAN | Indica sua disponibilidade |

### Tabela emprestimo

| Campo | Tipo | Descrição |
|---|---|---|
| id | INT | Chave primária |
| id_aluno | INT | Chave estrangeira de aluno |
| id_equipamento | INT | Chave estrangeira de equipamento |
| data_emprestimo | DATE | Data da retirada |
| data_devolucao | DATE | Data do retorno |
| status | ENUM | ATIVO ou FINALIZADO |

### Relacionamento entre as tabelas

```mermaid
erDiagram
    ALUNO ||--o{ EMPRESTIMO : possui
    EQUIPAMENTO ||--o{ EMPRESTIMO : participa

    ALUNO {
        int id PK
        varchar nome
        varchar matricula
    }

    EQUIPAMENTO {
        int id PK
        varchar nome
        boolean disponivel
    }

    EMPRESTIMO {
        int id PK
        int id_aluno FK
        int id_equipamento FK
        date data_emprestimo
        date data_devolucao
        enum status
    }
```

### Modelo físico

A estrutura física utiliza chaves primárias,
chaves estrangeiras e índices para organizar
os registros e manter a integridade referencial.

As tabelas utilizam o mecanismo InnoDB,
que permite o controle de transações e bloqueios.

<!-- INSERIR PRINT DA MODELAGEM DO BANCO NO MYSQL WORKBENCH -->

### Scripts SQL

O repositório disponibiliza dois arquivos:

- [Modelo físico do banco](sql/modelo-fisico.sql)
- [Banco com dados fictícios](sql/banco-exemplo.sql)

O primeiro cria somente a estrutura do banco.

O segundo disponibiliza a estrutura com 20 alunos
e 20 equipamentos fictícios para demonstração.

Para a instalação inicial, deve ser executado
apenas um dos dois arquivos.

---

## Interface do sistema

A interface foi desenvolvida utilizando HTML,
CSS e JavaScript, com foco na organização,
facilidade de utilização e responsividade.

As telas podem ser acessadas tanto pelo
computador quanto pelo celular.

### Tela inicial — Dashboard

Apresenta uma visão geral dos equipamentos,
alunos, disponibilidade dos itens e atalhos
para as operações do sistema.

<!-- INSERIR FOTO DA TELA INICIAL -->

<!--
<p align="center">
  <img src="assets/telas/dashboard.png" width="850">
</p>
-->

### Tela de alunos

Permite cadastrar, consultar, pesquisar e editar
os dados dos alunos vinculados aos empréstimos.

<!-- INSERIR FOTO DA TELA DE ALUNOS -->

<!--
<p align="center">
  <img src="assets/telas/alunos.png" width="850">
</p>
-->

### Tela de equipamentos

Permite gerenciar os equipamentos cadastrados,
consultar a disponibilidade e editar os registros.

<!-- INSERIR FOTO DA TELA DE EQUIPAMENTOS -->

<!--
<p align="center">
  <img src="assets/telas/equipamentos.png" width="850">
</p>
-->

### Tela de empréstimo

Permite selecionar o aluno e um equipamento
disponível para registrar uma nova retirada.

<!-- INSERIR FOTO DA TELA DE EMPRÉSTIMO -->

<!--
<p align="center">
  <img src="assets/telas/emprestimo.png" width="850">
</p>
-->

### Registro de devolução

Permite localizar um empréstimo ativo e
confirmar o recebimento do equipamento,
atualizando automaticamente sua situação.

<!-- INSERIR FOTO DO REGISTRO DE DEVOLUÇÃO -->

<!--
<p align="center">
  <img src="assets/telas/devolucao.png" width="850">
</p>
-->

### Tela de histórico

Apresenta as movimentações realizadas,
permitindo pesquisas, filtros por situação
ou período e exportação em CSV.

<!-- INSERIR FOTO DA TELA DE HISTÓRICO -->

<!--
<p align="center">
  <img src="assets/telas/historico.png" width="850">
</p>
-->

### Versão mobile

A interface responsiva permite utilizar o
sistema diretamente pelo navegador do celular,
sem necessidade de instalar um aplicativo nativo.

<!-- INSERIR FOTOS DO SISTEMA ABERTO NO CELULAR -->

<!--
<p align="center">
  <img src="assets/telas/mobile-inicio.png" width="230">
  <img src="assets/telas/mobile-emprestimo.png" width="230">
  <img src="assets/telas/mobile-historico.png" width="230">
</p>
-->

---

## Comunicação com a API

A aplicação utiliza uma API HTTP implementada
em Java para permitir a comunicação entre
o frontend e o backend.

| Método | Rota | Funcionalidade |
|---|---|---|
| GET | /api/sessao | Obter token para operações de alteração |
| GET | /api/dados | Consultar os dados do sistema |
| POST | /api/alunos | Cadastrar aluno |
| PUT | /api/alunos | Atualizar aluno |
| POST | /api/equipamentos | Cadastrar equipamento |
| PUT | /api/equipamentos | Atualizar equipamento |
| POST | /api/emprestimos | Registrar empréstimo |
| POST | /api/devolucoes | Registrar devolução |

O JavaScript realiza as requisições, enquanto
o servidor Java processa as operações e retorna
as informações em formato JSON.

A interface não possui acesso direto ao MySQL
nem às credenciais do banco de dados.

O token utilizado pela API não representa
uma autenticação individual de usuários.

---

## Estrutura do projeto

```text
controle_laboratorio/
│
├── assets/
│   └── modelagens/
│       ├── 01-casos-de-uso.png
│       ├── 02-classes-dominio.png
│       ├── 03-estrutura-java.png
│       ├── 04-sequencia-emprestimo.png
│       └── 05-sequencia-devolucao.png
│
├── sql/
│   ├── modelo-fisico.sql
│   └── banco-exemplo.sql
│
├── src/
│   ├── Main.java
│   │
│   └── br/edu/ifpa/laboratorio/
│       ├── model/
│       │   ├── Aluno.java
│       │   ├── Equipamento.java
│       │   └── Emprestimo.java
│       │
│       ├── dao/
│       │   ├── AlunoDAO.java
│       │   ├── EquipamentoDAO.java
│       │   └── EmprestimoDAO.java
│       │
│       ├── database/
│       │   └── ConexaoMySQL.java
│       │
│       ├── service/
│       │   └── LaboratorioService.java
│       │
│       └── web/
│           ├── RepositorioMobile.java
│           └── ServidorMobile.java
│
├── web/
│   ├── index.html
│   ├── app.css
│   └── app.js
│
├── banco.properties.example
├── iniciar-mobile.ps1
├── LEIA-ME-MOBILE.md
├── .gitignore
└── README.md
```

### Organização dos pacotes

| Pacote | Responsabilidade |
|---|---|
| model | Representação das entidades |
| dao | Organização das operações de acesso aos dados |
| database | Conexão com o MySQL |
| service | Regras de negócio e validações |
| web | Servidor HTTP e integração com a interface |

---

## Como executar

### Pré-requisitos

- JDK 21 ou superior;
- IntelliJ IDEA;
- MySQL Server 8.0;
- MySQL Workbench;
- MySQL Connector/J;
- Navegador web.

### 1. Baixar o projeto

Clone ou faça o download deste repositório
e abra a pasta `controle_laboratorio` no
IntelliJ IDEA.

### 2. Configurar o banco de dados

Abra o MySQL Workbench e execute um dos
scripts disponíveis na pasta `sql`.

- `modelo-fisico.sql`: banco vazio;
- `banco-exemplo.sql`: banco com dados fictícios.

### 3. Configurar a conexão

Copie o arquivo `banco.properties.example`
para um novo arquivo chamado `banco.properties`.

Configure as informações do seu MySQL:

```properties
url=jdbc:mysql://localhost:3306/controle_laboratorio_novo
usuario=SEU_USUARIO
senha=SUA_SENHA
```

Por segurança, não publique o arquivo com
suas credenciais reais no GitHub.

### 4. Adicionar o driver JDBC

No IntelliJ IDEA, acesse:

`File > Project Structure > Modules > Dependencies`

Adicione o arquivo JAR do MySQL Connector/J.

### 5. Iniciar o servidor

Execute a classe:

`br.edu.ifpa.laboratorio.web.ServidorMobile`

Também é possível utilizar as opções
disponibilizadas pela classe Main.

| Execução | Finalidade |
|---|---|
| Main | Executar as verificações do sistema |
| Main --servidor | Iniciar a aplicação web |
| Main --apresentacao | Executar os testes e iniciar o servidor se forem aprovados |
| ServidorMobile | Iniciar diretamente o servidor |

### 6. Acessar a aplicação

Com o servidor em execução, abra no navegador:

```text
http://localhost:8080/
```

---

## Acesso pelo celular

O LabControl IFPA funciona como uma aplicação
web responsiva acessada pelo navegador.

Não é necessário instalar Android Studio,
Java ou MySQL no celular.

Para acessar:

1. Conecte o celular e o computador à mesma rede Wi-Fi.
2. Inicie o servidor Java no computador.
3. Mantenha o MySQL em funcionamento.
4. Identifique o endereço IPv4 do computador.
5. Digite o endereço e a porta no navegador do celular.

Para descobrir o endereço IP no Windows:

```bash
ipconfig
```

Exemplo de endereço:

```text
http://192.168.1.25:8080/
```

O endereço acima é apenas um exemplo e deve
ser substituído pelo IP real do computador.

### Funcionamento em rede

```mermaid
flowchart LR
    A["Celular"] --> B["Rede Wi-Fi"]
    C["Computador"] --> B
    B --> D["Servidor Java - Porta 8080"]
    D --> E[("MySQL")]
```

O computador funciona como servidor,
enquanto o celular utiliza o navegador
para acessar as funcionalidades.

O GitHub hospeda o código-fonte, mas não
executa automaticamente o servidor Java
nem o banco de dados MySQL.

Esta versão foi desenvolvida para demonstração
em rede local. Não possui autenticação individual
ou HTTPS para disponibilização em produção.

---

## Testes e validação

O projeto possui uma bateria de 46 verificações
implementadas na classe Main.

Os testes abrangem:

- Validação dos modelos;
- Conexão com o MySQL;
- Cadastro de alunos;
- Cadastro de equipamentos;
- Atualização dos registros;
- Validação de informações;
- Registro de empréstimos;
- Controle de disponibilidade;
- Bloqueio de empréstimos duplicados;
- Registro de devoluções;
- Bloqueio de devoluções repetidas;
- Controle de transações;
- Tratamento de falhas;
- Concorrência;
- Comunicação HTTP.

### Resultado registrado

| Indicador | Resultado |
|---|---:|
| Total de verificações | 46 |
| Aprovadas | 46 |
| Reprovadas | 0 |
| Taxa de aprovação | 100% |

Os resultados correspondem à execução registrada
durante a preparação do projeto.

Novas instalações devem executar novamente
os testes para validar sua configuração.

<!-- INSERIR PRINT DO CONSOLE COM OS 46 TESTES APROVADOS -->

### Demonstração do funcionamento

O fluxo principal da aplicação pode ser
demonstrado por meio das seguintes operações:

1. Cadastrar um aluno.
2. Cadastrar um equipamento.
3. Verificar sua disponibilidade.
4. Registrar o empréstimo.
5. Consultar o status ATIVO.
6. Verificar que o equipamento está indisponível.
7. Registrar a devolução.
8. Consultar o status FINALIZADO.
9. Verificar que o equipamento está disponível.
10. Consultar o histórico de movimentações.

<!-- INSERIR FOTOS OU GIF DA DEMONSTRAÇÃO DO SISTEMA -->

---

## Conhecimentos aplicados

O desenvolvimento do LabControl IFPA permitiu
aplicar conhecimentos relacionados a:

- Engenharia de Software;
- Levantamento de requisitos;
- Modelagem UML;
- Programação Orientada a Objetos;
- Encapsulamento;
- Herança;
- Organização de classes e pacotes;
- Padrão DAO;
- Banco de dados relacional;
- Modelagem de dados;
- Linguagem SQL;
- JDBC;
- Transações;
- Desenvolvimento frontend;
- Desenvolvimento backend;
- Comunicação HTTP;
- APIs;
- Responsividade;
- Programação Móvel;
- Testes de software;
- Controle de versões;
- Documentação técnica;
- Trabalho em equipe.

---

## Melhorias futuras

Como possibilidades de evolução do projeto,
destacam-se:

- Implementação de autenticação de usuários;
- Controle de permissões por perfil;
- Identificação de equipamentos por QR Code;
- Notificações sobre empréstimos;
- Alertas de devoluções pendentes;
- Geração de relatórios em PDF;
- Indicadores de utilização dos laboratórios;
- Registro de patrimônio;
- Controle de manutenção dos equipamentos;
- Disponibilização em servidor remoto;
- Implementação de HTTPS;
- Ampliação dos testes automatizados.

Essas funcionalidades representam propostas
de evolução e não fazem parte da versão atual.

---

## Equipe

Projeto desenvolvido pelo **Grupo 3**.

| Integrantes |
|---|
| Aydêe Lauanda |
| Fernanda Carvalho |
| Raiza Nunes |
| Yasmin Smith |

**Instituição:** Instituto Federal de Educação,
Ciência e Tecnologia do Pará — IFPA.

**Campus:** Tucuruí.

**Disciplina:** Programação Móvel.

**Ano:** 2026.

<!-- INSERIR FOTO DA EQUIPE, CASO DESEJADO -->

---

## Considerações finais

O LabControl IFPA apresenta uma solução
informatizada para o controle e gerenciamento
de empréstimos de equipamentos e periféricos
dos laboratórios da instituição.

A evolução da implementação original em Java
para uma aplicação web responsiva demonstrou
a possibilidade de reutilizar as regras de
negócio existentes e integrar diferentes
tecnologias em uma mesma solução.

A utilização de modelagem UML, Programação
Orientada a Objetos, JDBC, MySQL e tecnologias
web contribuiu para a construção de um sistema
organizado, integrado e de fácil manutenção.

A aplicação permite controlar a disponibilidade
dos equipamentos, registrar empréstimos e
devoluções e preservar o histórico das
movimentações.

Além de propor uma solução para uma necessidade
institucional, o projeto possibilitou a aplicação
prática dos conhecimentos adquiridos durante
a formação acadêmica.

---

<p align="center">
  <strong>LabControl IFPA — Grupo 3</strong>
  <br>
  Tecnologia aplicada à gestão de laboratórios.
  <br>
  IFPA Campus Tucuruí | 2026
</p>
