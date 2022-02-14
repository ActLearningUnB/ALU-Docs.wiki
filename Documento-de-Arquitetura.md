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

Essa funcionalidade permite ao aluno ter acesso às entregas e conteúdos das suas turmas.
##### 4.2.1.2. UC02 - Cadastrar senha da turma

Essa funcionalidade permite ao professor cadastrar uma senha a ser usada na inscrição dos alunos na disciplina.
##### 4.2.1.3. UC03 - Editar senha da turma

Essa funcionalidade permite ao professor editar a senha adicionada à inscrição na turma.
##### 4.2.1.4. UC04 - Apagar senha da turma

Essa funcionalidade permite ao professor apagar a senha da turma e deixá-la sem nenhuma senha associada.
##### 4.2.1.5 .UC05 - Login

Essa funcionalidade permite aos usuários Professor e Aluno terem acesso à área exclusiva conforme os seus perfis.
##### 4.2.1.6. UC06 - Bloquear usuário

Essa funcionalidade permite ao administrador gerenciar aos usuários do sistema bloqueando o acesso dos mesmos.
##### 4.2.1.7. UC07 - Visualizar usuários

Essa funcionalidade permite ao administrador visualizar os usuários do sistema.
##### 4.2.1.8. UC08 - Cadastrar Disciplina

Essa funcionalidade permite ao professor cadastrar a sua disciplina.
##### 4.2.1.9. UC09 - Editar Disciplina

Essa funcionalidade permite ao professor editar as disciplinas cadastradas por ele. 
##### 4.2.1.10. UC10 - Apagar Disciplina

Essa funcionalidade permite ao professor apagar uma disciplina que não possua nenhum objeto de entrega associado.
##### 4.2.1.11. UC11 - Visualizar Disciplinas

Essa funcionalidade permite ao professor visualizar as suas disciplinas.
##### 4.2.1.12. UC12 - Não tem

***VERIFICAAAR***
##### 4.2.1.13. UC13 - Cadastrar módulo

Essa funcionalidade permite ao professor realizar o cadastro dos módulos associados às suas disciplinas.
##### 4.2.1.14. UC14 - Editar módulo

Essa funcionalidade permite ao professor editar os módulos associados às suas disciplinas.
##### 4.2.1.15. UC15 - Apagar módulo

Essa funcionalidade permite ao professor apagar os módulos associados às suas disciplinas.
##### 4.2.1.16. UC16 - Visualizar módulos

Essa funcionalidade permite ao professor e aluno visualizarem os módulos associados às suas disciplinas.
##### 4.2.1.17. UC17 - Pesquisar disciplinas

Essa funcionalidade permite ao professor pesquisar dentre às suas disciplinas.
##### 4.2.1.18. UC18 - Pesquisar módulos

Essa funcionalidade permite ao professor e ao aluno pesquisarem por módulos das suas turmas e/ou disciplinas.
##### 4.2.1.19. UC19 - Pesquisar turmas

Essa funcionalidade permite ao professor e ao aluno pesquisarem por suas turmas.
##### 4.2.1.20. UC20 - Cadastrar Projeto

Essa funcionalidade permite ao professor cadastrar projetos nas suas turmas.
##### 4.2.1.21. UC21 - Editar projeto

Essa funcionalidade permite ao professor editar projetos nas suas turmas.
##### 4.2.1.22. UC22 - Apagar projeto

Essa funcionalidade permite ao professor apagar projetos nas suas turmas.
##### 4.2.1.23. UC23 - Verificar projeto

Essa funcionalidade obriga ao sistema que verifique se o projeto possui alguma entrega associada que não permita a sua deleção.
##### 4.2.1.24. UC24 - Visualizar projetos

Essa funcionalidade permite ao professor, aluno e usuário externo visualizar todos os projetos cadastrados na plataforma que possuam visibilidade ativa.
##### 4.2.1.25. UC25 - Filtrar projeto

Essa funcionalidade permite ao professor, aluno e usuário externo filtrar dentre os projetos cadastrados na plataforma que possuam visibilidade ativa.
##### 4.2.1.26. UC26 - Cadastrar entrega

Essa funcionalidade permite ao professor cadastrar entregas nas disciplinas e turmas que ele se relaciona no sistema.
##### 4.2.1.27. UC27 - Editar entrega

Essa funcionalidade permite ao professor editar entregas nas disciplinas e turmas que ele se relaciona no sistema.
##### 4.2.1.28. UC28 - Apagar entrega 

Essa funcionalidade permite ao professor apagar entregas nas disciplinas e turmas que ele se relaciona no sistema que não possuam entregáveis relacionados.
##### 4.2.1.29. UC29 - Visualizar entregas

Essa funcionalidade permite ao professor e ao aluno visualizar as entregas disponíveis nas disciplinas e turmas que ele se relaciona no sistema.
##### 4.2.1.30. UC30 - Cadastrar tema

Essa funcionalidade permite ao professor cadastrar os temas disponíveis para os projetos a serem desenvolvidos.
##### 4.2.1.31. UC31 - Editar tema

Essa funcionalidade permite ao professor editar os temas disponíveis para os projetos a serem desenvolvidos.
##### 4.2.1.32. UC32 - Apagar tema

Essa funcionalidade permite ao professor apagar os temas disponíveis para os projetos a serem desenvolvidos.
##### 4.2.1.33. UC33 - Visualizar temas

Essa funcionalidade permite ao professor e ao aluno visualizarem os temas disponíveis para os projetos a serem desenvolvidos.
##### 4.2.1.34. UC34 - Visualizar alertas

Essa funcionalidade permite ao aluno visualizar os alertas de entregas próximas que estejam relacionadas às turmas em que ele está cadastrado.
##### 4.2.1.35. UC35 - Personalizar Projetos

Essa funcionalidade permite ao professor modificar configurações de visualização e entregas dos projetos.
##### 4.2.1.36. UC36 - Cadastrar grupos 

Essa funcionalidade permite ao professor realizar o cadastro de grupos nas turmas.
##### 4.2.1.37. UC37 - Criar entregável

Essa funcionalidade permite ao aluno realizar entregas conforme a necessidade das disciplinas.
##### 4.2.1.38. UC38 - Editar entregável

Essa funcionalidade permite ao aluno editar entregas realizadas conforme a necessidade das disciplinas.
##### 4.2.1.39. UC39 - Definir participantes da entrega

Essa funcionalidade permite ao aluno selecionar as pessoas que de fato participaram da entrega realizada.
##### 4.2.1.40. UC40 - Visualizar histórico de grupo

Essa funcionalidade permite ao aluno e professor visualizar o histórico de um grupo.
##### 4.2.1.41. UC41- Visualizar calendário de entregas

Essa funcionalidade permite ao aluno e ao professor visualizar as entregas programadas em uma turma.
##### 4.2.1.42. UC42- Avaliar disciplina

Essa funcionalidade permite ao aluno avaliar a disciplina ao final do semestre a fim de indicar ao professor a satisfação sobre o seu andamento.
##### 4.2.1.43. UC43- Visualizar avaliação de disciplina

Essa funcionalidade permite ao aluno e ao professor visualizar a avaliação cadastrada na disciplina.
##### 4.2.1.44. UC44 - Não existe

***VERIFICAAAAR***
##### 4.2.1.45. UC45- Visualizar avaliação de entregável

Essa funcionalidade permite ao aluno e ao professor visualizar a avaliação do entregável de uma entrega.
##### 4.2.1.46. UC46- Atribuir feedback a alunos

Essa funcionalidade permite ao professor fornecer feedback do desempenho de um aluno nas entregas.
##### 4.2.1.47. UC47- Visualizar nota

Essa funcionalidade permite ao aluno visualizar a nota recebida ao final da disciplina.
##### 4.2.1.48. UC48- Visualizar feedback

Essa funcionalidade permite ao aluno visualizar o feedback recebido sobre as entregas realizadas ao longo da disciplina.
##### 4.2.1.49. UC49- Visualizar contribuição

Essa funcionalidade permite ao professor visualizar a contribuição dos alunos nas entregas da turma.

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