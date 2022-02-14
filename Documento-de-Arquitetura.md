# Índice

1. [Introdução](#1-introdu%C3%A7%C3%A3o)
2. [Representação da Arquitetura](#2-representação-da-arquitetura)
3. [Restrições e Metas Arquiteturais](#3-restrições-e-metas-arquiteturais)
4. [Visão de Casos de Uso](#4-vis%C3%A3o-de-casos-de-uso)
5. [Visão Lógica](#5-vis%C3%A3o-l%C3)
6. [Desempenho](#6-desempenho)
7. [Qualidade](#7-qualidade)

### 1. Introdução
  #### 1.1. Finalidade

Este documento tem como objetivo exibir, de maneira detalhada, a arquitetura  a ser empregada na plataforma ActLearning UnB. Procura-se assim alcançar a compreensão pelos desenvolvedores do projeto e o registro da estrutura escolhida, a fim de que haja o entendimento sobre a estrutura da aplicação e tecnologias utilizadas. Espera-se também que seja possível aos interessados visualizar as consequências decorrentes da arquitetura escolhida.

  #### 1.2. Escopo

ALUnB é uma plataforma desenvolvida para oferecer suporte à disciplinas baseadas em métodos ativos de ensino, em específico na metodologia de Aprendizado Orientado a Projetos. Além disso, uma das propostas da plataforma é que a mesma possa ser futuramente extendida para uso com outras metodologias semelhantes, como a baseada em problema. Sendo assim, funcionará como um centralizador do controle de entregas, prazos e feedbacks a fim de satisfazer a necessidade dos professores de acompanhar as atividades das suas disciplinas e dos alunos de acompanhar os incrementos entregues em um só local.

Pensando nisso, esse documento expõe toda a lógica de construção da plataforma através dos casos de uso, diagramas de classe e pacote e demais informações técnicas relativas às tecnologias utilizadas, ao banco de dados, desempenho ou qualidade.

### 2. Representação da Arquitetura

A arquitetura da plataforma contempla dois ambientes diferentes, sendo estes uma API, responsável pelo controle dos dados e regras de negócios e o frontend que definirá a interação com o usuário. Nesse sentido, a API utilizará a tecnologia Django REST API que se baseia no modelo ou padrão arquitetural MVT que consiste em 3 camadas: Model, View e Template. Nesse modelo a model trata as regras de negócio, a view realiza o controle e o template dispõe as informações para o usuário final.

No FrontEnd será utilizado o ReactJs, uma biblioteca eficiente para a componentização de layouts em javascript. Dessa forma, ReactJS proporciona o desenvolvimento de componentes reaproveitáveis formados por marcação, estilo e comportamento. Assim, é possível desfrutar de uma maior facilidade para conectar os elementos e, na plataforma ALUnB desempenhará o papel de unir o Template à view. Essa relação entre as camadas do software pode ser visualizada na representação a seguir.

Figura 1

![](https://raw.githubusercontent.com/ActLearningUnB/ALU-Docs/master/arquiteturaMVC.png)

### 2.1 FrontEnd

O frontend é a unidade responsável por criar a ponte entre o usuário e a API, enviando dados para requisições e recebendo os dados de retorno da API para então formulá-los de forma inteligível ao usuário. Na plataforma esse módulo contará com a componentização proporcionada pelo ReactJs.

### 2.2 BackEnd

O backend é a unidade da arquitetura responsável por receber, processar e armazenar os dados da plataforma. Nele, serão gerenciadas as disciplinas, projetos, entregas e demais entidades do sistema. Conforme a imagem apresentada, o backend da plataforma consistirá em uma API e seguirá uma arquitetura em 3 camadas, citada anteriormente, o MVT, composta de Model, View e Template definidas abaixo.
#### 2.2.1 Model 

Consiste na camada responsável por representar e validar os dados a partir das informações obtidas do mundo real.
#### 2.2.2 Template

Consiste na interface que possibilita a interação do usuário com o sistema, realizando a renderização de páginas, informações e gráficos, não tendo qualquer responsabilidade com o processamento lógico dos dados.
#### 2.2.3 View

Camada responsável pela recepção e interpretação das requisições realizando o controle da comunicação e dos dados fornecidos pela model para o template.
### 2.3 Banco de Dados

O banco de dados é responsável pelo armazenamento dos dados da ALUnB. Na plataforma, será utilizado um banco de dados relacional, postgres que garanta as propriedades ACID (Atomicidade, Consistência, Isolamento e Durabilidade).
### 3. Restrições e Metas Arquiteturais

A plataforma ActLearning Unb, como descrito anteriomente, será composta por uma arquitetura cliente-servidor, cujo cliente, refere-se ao frontEnd da aplicação em ReactJs e o servidor ao backend, uma API em Django REST, ou seja, arquitetura em 3 camadas MVT. O banco de dados como descrito será o relacional PostgreSQL. É preciso salientar as seguintes estrições e metas arquiteturais da plataforma.

### 3.1. Restrições

- O sistema depende de conexão com internet;
- O acesso ao sistema se dá por meio de um navegador;

### 3.2. Metas arquiteturais

- Garantir a privacidade dos dados inseridos em seu banco de dados;
- Resposta rápida às requisições e alta disponibilidade;
- Atender aos requisitos não funcionais de disponibilidade, segurança, usabilidade e escalabilidade;
- Garantir a manutenibilidade do sistema;
- Estar preparado para extensão das funcionalidades do sistema para uso com metodologias com abordagens diferentes evitando acoplamento;
- Implementar padrões de projeto para garantir comunicação mais eficiente entre os componentes da aplicação;   
### 4. Visão de Casos de Uso

Esta seção traz as situações de ações e uso do sistema, em termos de funcionalidades, descrevendo de modo sucinto como o mesmo será utilizado pelos atores ou usuários.
#### 4.1. Atores

##### 3.5.1. Professor

Esse ator tem acesso aos cadastros necessários para a gestão das disciplinas que ministra e às turmas, equipes e projetos a serem acompanhados. Além disso gerencia feedbacks e avaliações das atividades realizadas nestas turmas/disciplinas.
##### 3.5.2. Aluno

Ator que realiza e acompanha as entregas dos projetos dos quais participa, consultando feedbacks, notas e avaliações das suas disciplinas e turmas.
##### 3.5.3. Externo

Atores que única e exclusivamente visualiza e avaliar projetos desenvolvidos na universidade. 
#### 4.2. Diagrama de Casos de Uso

![](https://raw.githubusercontent.com/ActLearningUnB/ALU-Docs/master/diagramaDeCasosUso.jpg)
#### 4.2.1 Descrição dos Casos de Uso

##### 4.2.1.1. UC01 - Inscrever em turma

| | |
| -- | -- |
| Descrição | Usuário se inscreve na turma. |
| Atores | Aluno |
| Pré-condições | Usuário deve estar logado na plataforma |
| Pós-condições | Usuário deve ter acesso às funcionalidades relativas à turma inscrita |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário vai na aba "Turmas" <br> 5. Usuário pesquisa pela turma desejada <br> 6. Usuário seleciona "Inscrever" 7. Usuário digita a senha |
| Fluxo de exceção | |

##### 4.2.1.2. UC02 - Cadastrar senha da turma

| | |
| -- | -- |
| Descrição | Usuário cadastra senha da turma. |
| Atores | Professor |
| Pré-condições | Usuário deve estar logado na plataforma |
| Pós-condições | Turma deve ter senha cadastrada |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário vai na aba "Turmas" <br> 5. Usuário pesquisa pela turma desejada <br> 6. Usuário seleciona "configurações" <br> 7. Usuário deve adicionar senha <br> 8. Usuário deve clicar em "salvar" |
| Fluxo de exceção | |
##### 4.2.1.3. UC03 - Editar senha da turma

| | |
| -- | -- |
| Descrição | Usuário editar senha da turma. |
| Atores | Professor |
| Pré-condições | Usuário deve estar logado na plataforma |
| Pós-condições | Turma deve ter senha modificada |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário vai na aba "Turmas" <br> 5. Usuário pesquisa pela turma desejada <br> 6. Usuário seleciona "configurações" <br> 7. Usuário deve editar campo de senha <br> 8. Usuário deve clicar em "salvar" |
| Fluxo de exceção | |

##### 4.2.1.4. UC04 - Apagar senha da turma

| | |
| -- | -- |
| Descrição | Usuário apagar senha da turma. |
| Atores | Professor |
| Pré-condições | Usuário deve estar logado na plataforma |
| Pós-condições | Turma deve ter senha apagada |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário vai na aba "Turmas" <br> 5. Usuário pesquisa pela turma desejada <br> 6. Usuário seleciona "configurações" <br> 7. Usuário deve clicar em "Apagar senha" |
| Fluxo de exceção | |
##### 4.2.1.5 .UC05 - Login

| | |
| -- | -- |
| Descrição | Usuário realiza login na plataforma. |
| Atores | Professor e aluno |
| Pré-condições | Usuário deve possuir login na plataforma |
| Pós-condições | Usuário deve ter acesso às funcionalidades conforme o seu perfil na plataforma. |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" |
| Fluxo de exceção | |
##### 4.2.1.6. UC06 - Bloquear usuário

| | |
| -- | -- |
| Descrição | Usuário realiza bloqueio de outro usuário na plataforma. |
| Atores | Administrador |
| Pré-condições | 1. Usuário deve realizar login na plataforma <br> 2. Usuário deve possuir exclusivamente perfil de administrador |
| Pós-condições | Usuário bloqueado não deve conseguir mais realizar nenhum login na plataforma |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de usuários <br> 5. Usuário deve pesquisar usuário a ser bloqueado <br> 6. Usuário deve clicar em "bloquear"  |
| Fluxo de exceção | |
##### 4.2.1.7. UC07 - Visualizar usuários

| | |
| -- | -- |
| Descrição | Usuário visualiza usuários da plataforma. |
| Atores | Administrador |
| Pré-condições | 1. Usuário deve realizar login na plataforma <br> 2. Usuário deve possuir exclusivamente perfil de administrador |
| Pós-condições | Devem ser mostrados todos os usuários do sistema |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de usuários  |
| Fluxo de exceção | |
##### 4.2.1.8. UC08 - Cadastrar Disciplina

| | |
| -- | -- |
| Descrição | Usuário cadastra disciplina na plataforma. |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | Disciplina deve estar disponível pra pesquisa. |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de Disciplinas <br> 5. Usuário deve clicar em "Nova"  |
| Fluxo de exceção | |
##### 4.2.1.9. UC09 - Editar Disciplina

| | |
| -- | -- |
| Descrição | Usuário editar disciplina na plataforma. |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | Disciplina deve possuir os novos dados. |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de Disciplinas <br> 5. Usuário deve clicar em "Editar" <br> 6. Usuário deve modificar as informações <br> 7. Usuário deve clicar em "salvar"  |
| Fluxo de exceção | |
##### 4.2.1.10. UC10 - Apagar Disciplina

| | |
| -- | -- |
| Descrição | Usuário apagar disciplina na plataforma. |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | Disciplina deve deixar de existe |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de Disciplinas <br> 5. Usuário deve clicar em "apagar" |
| Fluxo de exceção | |
##### 4.2.1.11. UC11 - Visualizar Disciplinas

| | |
| -- | -- |
| Descrição | Usuário visualiza disciplinas na plataforma. |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | Usuário deve visualizar as disciplinas cadastradas por ele |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Disciplinas" <br> |
| Fluxo de exceção | |
##### 4.2.1.12. UC12 - Não tem

***VERIFICAAAR***
##### 4.2.1.13. UC13 - Cadastrar módulo

| | |
| -- | -- |
| Descrição | Usuário cadastra módulos em disciplinas. |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | O novo módulo deve ficar disponível nas turmas da disciplina em que foi cadastrado |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Disciplinas" <br> 5. Usuário deve clicar em "entrar" na disciplina escolhida <br> 6. Usuário deve ir em "configurações" <br> 7. Usuário deve clicar em "módulos" <br> 8. Usuário deve clicar em "Novo" <br> 9. Usuário deve adicionar as informações e clicar em "salvar" |
| Fluxo de exceção | |
##### 4.2.1.14. UC14 - Editar módulo

| | |
| -- | -- |
| Descrição | Usuário edita um módulo. |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | O módulo deve possuir os novos dados. |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Disciplinas" <br> 5. Usuário deve clicar em "entrar" na disciplina escolhida <br> 6. Usuário deve ir em "configurações" <br> 7. Usuário deve clicar em "módulos" <br> 8. Usuário deve clicar em "Editar" <br> 9. Usuário deve modificar as informações e clicar em "salvar" |
| Fluxo de exceção | |
##### 4.2.1.15. UC15 - Apagar módulo

| | |
| -- | -- |
| Descrição | Usuário apaga um módulo. |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | Módulo não deve mais existir |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Disciplinas" <br> 5. Usuário deve clicar em "entrar" na disciplina escolhida <br> 6. Usuário deve ir em "configurações" <br> 7. Usuário deve clicar em "módulos" <br> 8. Usuário deve clicar em "Apagar" |
| Fluxo de exceção | |
##### 4.2.1.16. UC16 - Visualizar módulos

| | |
| -- | -- |
| Descrição | Usuário visualiza módulos da sua disciplina. |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | Usuário deve visualizar os módulos da disciplina  |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Disciplinas" <br> 5. Usuário deve clicar em "entrar" na disciplina escolhida <br> 6. Usuário deve ir em "configurações" <br> 7. Usuário deve clicar em "módulos" |
| Fluxo de exceção | |
##### 4.2.1.17. UC17 - Pesquisar disciplinas

| | |
| -- | -- |
| Descrição | Usuário pesquisa por disciplina. |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | Usuário deve visualizar disciplina pesquisada. |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Disciplinas" <br> 5. Usuário deve preencher campo com nome da disciplina e clicar em "pesquisar" |
| Fluxo de exceção | |
##### 4.2.1.18. UC18 - Pesquisar módulos

| | |
| -- | -- |
| Descrição | Usuário pesquisa por módulo de uma turma. |
| Atores | Professor e aluno |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | Usuário deve visualizar o módulo pesquisado. |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Turmas" <br> 5. Usuário deve preencher campo com nome da Turma e clicar em "pesquisar" <br> 6. Usuário deve clicar em "módulos" <br> 7. Usuário deve preencher campo de pesquisa e clicar em "pesquisar"  |
| Fluxo de exceção | |
##### 4.2.1.19. UC19 - Pesquisar turmas

| | |
| -- | -- |
| Descrição | Usuário pesquisa uma turma. |
| Atores | Professor e aluno |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | Usuário deve visualizar a turma pesquisada. |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Turmas" <br> 5. Usuário deve preencher campo com nome da Turma e clicar em "pesquisar" <br> 6. Usuário deve clicar em "módulos" <br> 7. Usuário deve preencher campo de pesquisa e clicar em "pesquisar"  |
| Fluxo de exceção | |
##### 4.2.1.20. UC20 - Cadastrar Projeto

| | |
| -- | -- |
| Descrição | Usuário cadastrar projetos |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | Projeto deve estar disponível na plataforma. |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Turmas" <br> 5. Usuário deve preencher campo com nome da Turma e clicar em "pesquisar" <br> 6. Usuário deve entrar na turma e clicar em projetos <br> 7. Usuário deve clicar em "Novo"  |
| Fluxo de exceção | |
##### 4.2.1.21. UC21 - Editar projeto

| | |
| -- | -- |
| Descrição | Usuário editar um projeto |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | Projeto deve possuir novos dados. |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Turmas" <br> 5. Usuário deve preencher campo com nome da Turma e clicar em "pesquisar" <br> 6. Usuário deve entrar na turma e clicar em projetos <br> 7. Usuário deve clicar em "Editar" <br> 8. Usuário deve inserir as novas informações e clicar em "salvar"  |
| Fluxo de exceção | |
##### 4.2.1.22. UC22 - Apagar projeto

| | |
| -- | -- |
| Descrição | Usuário apagar um projeto |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login na plataforma |
| Pós-condições | Projeto não deve mais existir |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Turmas" <br> 5. Usuário deve preencher campo com nome da Turma e clicar em "pesquisar" <br> 6. Usuário deve entrar na turma e clicar em projetos <br> 7. Usuário deve clicar em "Apagar" |
| Fluxo de exceção | UC23 - Verificar projeto |
##### 4.2.1.23. UC23 - Verificar projeto

| | |
| -- | -- |
| Descrição | Sistema verifica um projeto |
| Atores | Sistema |
| Pré-condições | 1. Usuário deve solicitar deleção de um projeto |
| Pós-condições | Projeto só será apagado se não tiver nenhuma informação inserida |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Turmas" <br> 5. Usuário deve preencher campo com nome da Turma e clicar em "pesquisar" <br> 6. Usuário deve entrar na turma e clicar em projetos <br> 7. Usuário deve clicar em "Apagar" <br> 8. Sistema verifica se projeto possui alguma entrega associada |
| Fluxo de exceção | |
##### 4.2.1.24. UC24 - Visualizar projetos

| | |
| -- | -- |
| Descrição | Usuário visualiza projetos |
| Atores | Professor, aluno e usuário externo |
| Pré-condições | Devem haver projetos com visibilidade ativa |
| Pós-condições | Todos os projetos aparecerão |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> |
| Fluxo de exceção |  |
##### 4.2.1.25. UC25 - Filtrar projeto

| | |
| -- | -- |
| Descrição | Usuário visualiza projetos |
| Atores | Professor, aluno e usuário externo |
| Pré-condições | O projeto deve possuir visibilidade ativa e estar finalizado |
| Pós-condições | Projeto pesquisado se apresentará na tela |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. O usuário deve preencher campo com o nome do projeto e clicar em "pesquisar" |
| Fluxo de exceção |  |
##### 4.2.1.26. UC26 - Cadastrar entrega

| | |
| -- | -- |
| Descrição | Usuário cadastra entrega |
| Atores | Professor |
| Pré-condições | Usuário deve realizar login |
| Pós-condições | A disciplina e turmas associadas devem possuir a entrega cadastrada |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Disciplinas" <br> 5. Usuário deve entrar na disciplina e clicar em "entregas" <br> 6. Usuário deve clicar em "Nova" <br> 7. Usuário deve selecionar as turmas na qual essas entregas se aplicam |  |
| Fluxo de exceção |  |

##### 4.2.1.27. UC27 - Editar entrega

| | |
| -- | -- |
| Descrição | Usuário edita entrega |
| Atores | Professor |
| Pré-condições | Usuário deve estar logado |
| Pós-condições | A entrega associada deve ser editada para as turmas selecionadas |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Disciplinas" <br> 5. Usuário deve entrar na disciplina e clicar em "entregas" <br> 6. Usuário deve clicar em "Editar" <br> 7. Usuário deve selecionar as turmas na qual a edição se aplica |  |
| Fluxo de exceção |  |
##### 4.2.1.28. UC28 - Apagar entrega 

| | |
| -- | -- |
| Descrição | Usuário apaga entrega |
| Atores | Professor |
| Pré-condições |  1. Usuário deve realizar login no sistema <br> 2.A entrega não deve possuir entregáveis associados |
| Pós-condições | A entrega apagada deve deixar de existir no sistema |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Disciplinas" <br> 5. Usuário deve entrar na disciplina e clicar em "entregas" <br> 6. Usuário deve clicar em "Apagar" |  |
| Fluxo de exceção |  |
##### 4.2.1.29. UC29 - Visualizar entregas

| | |
| -- | -- |
| Descrição | Usuário visualiza entregas |
| Atores | Professor e aluno |
| Pré-condições | Usuário deve realizar login no sistema |
| Pós-condições | O usuário deve visualizara as informações da entrega |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Disciplinas" ou "Turmas" <br> 5. Usuário deve entrar na disciplina e clicar em "entregas" |  |
| Fluxo de exceção |  |
##### 4.2.1.30. UC30 - Cadastrar tema

| | |
| -- | -- |
| Descrição | Usuário cadastra tema |
| Atores | Professor |
| Pré-condições | Usuário deve realizar login no sistema |
| Pós-condições | O tema deve estar disponível para utilizar no cadastro do projeto |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Temas" <br> 5. Usuário deve clicar em "Novo" <br> 6. Usuário deve adicionar as informações e clicar em "salvar" |  |
| Fluxo de exceção |  |
##### 4.2.1.31. UC31 - Editar tema

| | |
| -- | -- |
| Descrição | Usuário edita tema |
| Atores | Professor |
| Pré-condições | Usuário deve realizar login no sistema |
| Pós-condições | O tema deve estar com as novas informações |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Temas" <br> 5. Usuário deve clicar em "Editar" <br> 6. Usuário deve modificar as informações e clicar em "salvar" |  |
| Fluxo de exceção |  |
##### 4.2.1.32. UC32 - Apagar tema

| | |
| -- | -- |
| Descrição | Usuário apaga tema |
| Atores | Professor |
| Pré-condições | 1. Usuário deve realizar login no sistema <br> 2. O tema não deve ter sido utilizado em nenhum projeto |
| Pós-condições | O tema deve deixar de existir no sistema |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Temas" <br> 5. Usuário deve clicar em "Apagar" |  |
| Fluxo de exceção |  |
##### 4.2.1.33. UC33 - Visualizar tema

| | |
| -- | -- |
| Descrição | Usuário visualiza tema |
| Atores | Aluno e professor |
| Pré-condições | Usuário deve realizar login no sistema |
| Pós-condições | As informações do tema deve ser apresentado |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Temas" |  |
| Fluxo de exceção |  |
##### 4.2.1.34. UC34 - Visualizar alertas

| | |
| -- | -- |
| Descrição | Usuário visualiza alertas de entregas |
| Atores | Aluno  |
| Pré-condições | Usuário deve realizar login no sistema |
| Pós-condições | Os alertas de entregas com prazo próximo devem ser apresentadas |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página de "Calendário" |  |
| Fluxo de exceção |  |
##### 4.2.1.35. UC35 - Personalizar Projetos

| | |
| -- | -- |
| Descrição | Usuário modifica configurações de projetos |
| Atores | Professor  |
| Pré-condições | Usuário deve realizar login no sistema |
| Pós-condições | Os projetos devem apresentar comportamentos conforme a personalização realizada |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página da disciplina que deseja configurar <br> 5. Usuário deve clicar em "configuração" <br> 6. Usuário deve selecionar as opções de visualização desejadas e clicar em "salvar" |  |
| Fluxo de exceção |  |
##### 4.2.1.36. UC36 - Cadastrar grupos 

| | |
| -- | -- |
| Descrição | Usuário cadastra grupos |
| Atores | Professor  |
| Pré-condições | Usuário deve realizar login no sistema. |
| Pós-condições | Os grupos devem constar na plataforma. |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Turmas" <br> 5. Usuário deve selecionar a turma e clicar em "grupos" <br> 6. Usuário deve clicar em "novo"  preencher as informações e clicar em "salvar" |  |
| Fluxo de exceção |  |
##### 4.2.1.37. UC37 - Criar entregável

| | |
| -- | -- |
| Descrição | Usuário realiza entrega |
| Atores | Professor  |
| Pré-condições | 1. Usuário deve realizar login no sistema. <br> 2. A entrega deve estar ativa |
| Pós-condições | O entregável deve constar na entrega |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Turmas" <br> 5. Usuário deve selecionar a turma e clicar em "Entregas" ou "Calendário" <br> 6. Usuário deve selecionar a entrega <br> 7. Usuário deve anexar o entregável e clicar em "enviar" |  |
| Fluxo de exceção |  |
##### 4.2.1.38. UC38 - Editar entregável

| | |
| -- | -- |
| Descrição | Usuário edita entrega realizada |
| Atores | Professor  |
| Pré-condições | 1. Usuário deve realizar login no sistema. <br> 2. A entrega deve ter sido realizada |
| Pós-condições | O entregável deve ser atualizado na entrega |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Turmas" <br> 5. Usuário deve selecionar a turma e clicar em "Entregas" ou "Calendário" <br> 6. Usuário deve selecionar a entrega <br> 7. Usuário deve remover o entregável e clicar em "salvar" |  |
| Fluxo de exceção |  |
##### 4.2.1.39. UC39 - Definir participantes da entrega

| | |
| -- | -- |
| Descrição | Usuário define participantes de uma entrega realizada |
| Atores | Aluno  |
| Pré-condições | 1. Usuário deve realizar login no sistema. <br> 2. O usuário que realiza a entrega deve estar em um grupo |
| Pós-condições | Os participantes devem estar associados à entrega |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Turmas" <br> 5. Usuário deve selecionar a turma e clicar em "Entregas" ou "Calendário" <br> 6. Usuário deve selecionar a entrega <br> 7. Usuário deve selecionar os participantes da entrega e clicar em "salvar" |  |
| Fluxo de exceção |  |
##### 4.2.1.40. UC40 - Visualizar histórico de grupo

| | |
| -- | -- |
| Descrição | Usuário visualiza histórico dos seus grupos |
| Atores | Aluno e professor|
| Pré-condições | 1. Usuário deve realizar login no sistema. |
| Pós-condições |  |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Turmas" <br> 5. Usuário deve selecionar a turma e clicar em "Grupos" <br> 6. Usuário deve selecionar o grupo |  |
| Fluxo de exceção |  |
##### 4.2.1.41. UC41- Visualizar calendário de entregas

| | |
| -- | -- |
| Descrição | Usuário visualiza calendário de entregas |
| Atores | Aluno e professor |
| Pré-condições | 1. Usuário deve realizar login no sistema. |
| Pós-condições | O calendário de entregas é apresentado com a data das entregas próximas |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Calendário" |  |
| Fluxo de exceção |  |
##### 4.2.1.42. UC42- Avaliar disciplina

| | |
| -- | -- |
| Descrição | Usuário avalia disciplina |
| Atores | Aluno |
| Pré-condições | 1. Usuário deve realizar login no sistema. |
| Pós-condições | A disciplina recebe nova avaliação |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Turma" <br> 5. Usuário deve selecionar "Avaliar" <br> 6. Usuário preenche informações e clica em "enviar" |  |
| Fluxo de exceção |  |
##### 4.2.1.43. UC43- Visualizar avaliação de disciplina

| | |
| -- | -- |
| Descrição | Usuário visualiza avaliação de disciplina |
| Atores | Aluno e professor|
| Pré-condições | 1. Usuário deve realizar login no sistema. |
| Pós-condições | A avaliação na turma é apresentada |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Turma" <br> 5. Usuário deve selecionar "Notas" |  |
| Fluxo de exceção |  |
##### 4.2.1.44. UC44 - Não existe

***VERIFICAAAAR***
##### 4.2.1.45. UC45- Visualizar avaliação de entregável

| | |
| -- | -- |
| Descrição | Usuário visualiza avaliação de entregável |
| Atores | Aluno e professor|
| Pré-condições | 1. Usuário deve realizar login no sistema. |
| Pós-condições | A avaliação do entregável é apresentada |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Entregas" <br> 5. Usuário deve selecionar a entrega |  |
| Fluxo de exceção |  |
##### 4.2.1.46. UC46- Atribuir feedback a alunos

| | |
| -- | -- |
| Descrição | Usuário atribui feedback à aluno |
| Atores | Professor|
| Pré-condições | 1. Usuário deve realizar login no sistema. |
| Pós-condições | Aluno recebe novo feedback |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Turma" <br> 5. Usuário clica em "Entregas" <br> 6. Usuário seleciona entrega e preenche feedback de cada aluno |  |
| Fluxo de exceção |  |
##### 4.2.1.47. UC47- Visualizar nota

| | |
| -- | -- |
| Descrição | Usuário visualiza nota final da disciplina |
| Atores | Aluno|
| Pré-condições | 1. Usuário deve realizar login no sistema. |
| Pós-condições | Usuário visualiza nota recebida na turma |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Turma" <br> 5. Usuário clica em "Notas" |  |
| Fluxo de exceção |  |
##### 4.2.1.48. UC48- Visualizar feedback

| | |
| -- | -- |
| Descrição | Usuário visualiza feedback de entregas |
| Atores | Aluno|
| Pré-condições | 1. Usuário deve realizar login no sistema. |
| Pós-condições | Usuário visualiza lista de feedbacks por entregas |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Entregas" <br> 5. Usuário clica em "Feedbacks" |  |
| Fluxo de exceção |  |
##### 4.2.1.49. UC49- Visualizar contribuição

| | |
| -- | -- |
| Descrição | Usuário visualiza contribuições |
| Atores | Professor|
| Pré-condições | 1. Usuário deve realizar login no sistema. |
| Pós-condições | Usuário visualiza lista de contribuições da pessoa selecionada |
| Fluxo principal | 1. Usuário acessa página inicial da plataforma <br> 2. Usuário digita login e senha <br> 3. Usuário clica em "Entrar" <br> 4. Usuário deve acessar página "Turmas" <br> 5. Usuário clica em "alunos" <br> 6. Usuário deve selecionar o aluno |  |
| Fluxo de exceção |  |
### 5. Visão Lógica

A visão lógica pode ser considerada abstração ou simplificação dos modelos criados, ressaltando característcas importantes do projeto. É utilizado para fornecer uma base para compreender a estrutura e a organização do sistema. No subtópico seguinte será apresentado o diagrama de pacotes.

#### 5.1. Diagrama de Pacotes

A seguir é expressa a estruturação básica representativa dos pacotes presentes na plataforma ALUnB. Nela são apresentados dois grandes pacotes, representando, respectivamente o frontend e o backend do projeto. Para o backend, seguindo o padrão proposto, com Models, Views (sendo intermediadas por serializers na comunicação com as models) e Templates (representadas pelo pacote urls do pacote API). E para o frontend, foram criados os pacotes Scenes, onde serão colocadas as telas da aplicação; Services, que serão responsáveis por gerenciar os endpoints utilizados; Imgs, onde serão armazenadas as imagens da plataforma; Globals, onde serão criados arquivos gerais, como estilos utilizados vários componentes e cenas diferentes; e Components, onde serão colocados os componentes reutilizados pelas cenas.

A figura a seguir mostra a estrutura de pacotes do sistema:

![](https://raw.githubusercontent.com/ActLearningUnB/ALU-Docs/master/diagramaDePacotes.png)


### 6. Visão do Processo

A visão de processo tem por objetivo explicitar de forma simplificada a interação dos atores do sistema com os processos disponíveis na aplicação. Nos subtópicos seguintes serão apresentados os diagramas de sequência e atividades.

#### 6.1. Diagrama de Sequência

O diagrama de sequência tem por objetivo exibir os ciclos de vida dentro da execução de uma parte específica do software e a maneira sequencial com a qual interagem os objetos, distribuídos no que chama-se em linhas de vida. A seguir estão presentes os diagramas com os atores do sistema:

- Diagrama de sequência do Professor: 

![](https://raw.githubusercontent.com/ActLearningUnB/ALU-Docs/master/diagramaDeSequenciaProfessor.png)

- Diagrama de sequência do Aluno: 

![](https://raw.githubusercontent.com/ActLearningUnB/ALU-Docs/master/diagramaDeSequenciaAluno.png)

- Diagrama de sequência do Usuário Externo: 

![](https://raw.githubusercontent.com/ActLearningUnB/ALU-Docs/master/diagramaDeSequenciaExterno.png)

#### 6.2. Diagrama de Atividades

O diagrama de atividades, diferente do diagrama de sequência, tem por objetivo explicitar a parte comportamental da aplicação, ou seja, demostrar os fluxos entre os objetos, exibindo os processos de negócio e o fluxo de trabalho.

- Diagrama de atividades do Professor: 

![](https://raw.githubusercontent.com/ActLearningUnB/ALU-Docs/master/diagrama%20de%20atividades/diagrama_de_atividades_professor.png)

- Diagrama de atividades do Aluno: 

![](https://raw.githubusercontent.com/ActLearningUnB/ALU-Docs/master/diagrama%20de%20atividades/diagrama_de_atividades_aluno.png)

- Diagrama de atividades do Usuário Externo: 

![](https://raw.githubusercontent.com/ActLearningUnB/ALU-Docs/master/diagrama%20de%20atividades/diagrama_de_atividades_externo.png)

### 7. Desempenho

A plataforma deve garantir acessos simultâneos sem perda de desempenho, visto que inúmeras turmas estarão executando os seus projetos ao mesmo tempo. Nesse sentido o desempenho também dependerá da velocidade da internet do usuário, assim como da capacidade de processamento do aparelho que estiver utilizando o sistema através do navegador.
### 8. Qualidade

A plataforma AlUnB deve ser compatível com os principais navegadores, chrome, firefox e explorer e sua interface de usuário deve ser projetada para que seja autoexplicativa, dispensando treinamento para utilização do sistema.

## Histórico de versão
| Data | Autor | Alteração |
| --------- | ---------- | ---------- |
| 09/02/2022 | Adrianne | Primeira versão do documento, tópico 1 |
| 13/02/2022 | Adrianne e Lucas | Tópicos 2, 3,5, 6, 7, 8 e primeira versão do 4 |
| 13/02/2022 | Adrianne | Refatoração e melhor descrição dos casos de uso. |