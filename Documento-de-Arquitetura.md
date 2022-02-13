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

ALU UnB é uma plataforma desenvolvida para oferecer suporte à disciplinas baseadas em métodos ativos de ensino, em específico na metodologia de Aprendizado Orientado a Projetos. Além disso, uma das propostas da plataforma é que a mesma possa ser futuramente extendida para uso com outras metodologias semelhantes, como a baseada em problema. Sendo assim, funcionará como um centralizador do controle de entregas, prazos e feedbacks a fim de satisfazer a necessidade dos professores de acompanhar as atividades das suas disciplinas e dos alunos de acompanhar os incrementos entregues em um só local.

Pensando nisso, esse documento expõe toda a lógica de construção da plataforma através dos casos de uso, diagramas de classe e pacote e demais informações técnicas relativas às tecnologias utilizadas, ao banco de dados, desempenho ou qualidade.

### 2. Representação da Arquitetura

A arquitetura da plataforma contempla dois ambientes diferentes, sendo estes uma API, responsável pelo controle dos dados e regras de negócios e o frontend que definirá a interação com o usuário. Nesse sentido, a API utilizará a tecnologia Django REST API que se baseia no modelo ou padrão arquitetural MVT que consiste em 3 camadas: Model, View e Template. Nesse modelo a model trata as regras de negócio, a view realiza o controle e o template dispõe as informações.

No FrontEnd será utilizado o ReactJs, uma biblioteca eficiente para a componentização de layouts em javascript. Dessa forma, ReactJS proporciona o desenvolvimento de componentes reaproveitáveis formados por marcação, estilo e comportamento. Assim, é possível desfrutar de uma maior facilidade para conectar os elementos e, na plataforma ALUnB desempenhará o papel de unir o Template à view. Na figura 1 abaixo está explícita a comunicação entre o frontEnd e o Backend.

Figura 1

![](https://github.com/ActLearningUnB/ALU-Docs/blob/master/arquiteturaMVC.png)

Segue abaixo uma explicação simplificada de cada uma das camadas do MVT:

#### 2.1 Model 

Consiste na camada responsável por representar e validar os dados a partir das informações obtidas do mundo real.

#### 2.2 Template

Consiste na interface que possibilita a interação do usuário com o sistema, realizando a renderização de páginas, informações e gráficos, não tendo qualquer responsabildiade com o processamento lógico dos dados.

#### 2.3 View

Camada responsável pela recepção e interpretação das requisições realizando o controle da comunicação e dos dados fornecidos pela model para o template.

### 3. Restrições e Metas Arquiteturais


### 4. Visão de Casos de Uso
#### 4.1. Atores

  #### 4.2. Descrição dos Casos de Uso
  
#### 4.3. Diagrama de Casos de Uso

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

### 8. Qualidade
