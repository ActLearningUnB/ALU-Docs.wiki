# Documento de Visão 

## Índice

1. [Introdução](#1-introdu%C3%A7%C3%A3o)
2. [Posicionamento](#2-posicionamento)
3. [Descrição dos Envolvidos e dos Usuários](#3-descri%C3%A7%C3%A3o-dos-envolvidos-e-dos-usu%C3%A1rios)
4. [Visão Geral do Produto](#4-vis%C3%A3o-geral-do-produto)
5. [Recursos do Produto](#5-recursos-do-produto)
6. [Restrições](#6-restri%C3%A7%C3%B5es)
7. [Intervalos de Qualidade](#7-intervalos-de-qualidade)

### 1. Introdução

O documento de visão define o escopo e o propósito de alto nível de um programa, produto ou projeto. Uma declaração clara do problema, da solução proposta e dos recursos de alto nível de um produto ajudam a estabelecer expectativas e reduzir riscos.

#### 1.1. Finalidade

Objetiva-se por meio deste documento apresentar a plataforma ActLearning UnB e determinar de forma sucinta a sua utilidade e funcionalidades em alto nível. Com esse intuito, será feita uma exposição detalhada do projeto, informando os diferenciais ofertados pela aplicação nos tópicos de descrição do problema, oportunidade de negócios, descrição dos envolvidos, restrições do projeto e outros. Espera-se que o leito possa entender a proposta do sistema e como o mesmo pode ser aplicado.

#### 1.2. Escopo

As inovações presenciadas desde a revolução industrial foram também praticadas na educação através da reformulação do ensino conhecido como tradicional. Essas transformações deram origem a metodologias de ensino centradas no indivíduo como agente ativo no processo de aprendizagem, conhecidas como metodologias ativas de ensino. Estas apresentaram inúmeros resultados positivos, entretanto, os profissionais que se dispuseram a utilizá-las enfrentaram dificuldades diversas. 

Uma dessas dificuldades diz respeito ao processo de acompanhamento dos projetos e das contribuições de cada usuário. Além disso, tornou-se complicado aos alunos acompanharem os feedbacks das suas atividades e terem clareza no seu avanço da disciplina. Isto porque, não há plataformas preparadas para lidar com o ensino ativo.

Pensando em satisfazer a necessidade dos professores de realizar o acompanhamento dos projetos e atividades das suas disciplinas e dos alunos em acompanhar melhor suas entregas, tudo em um mesmo lugar, idealizou-se o ActLearning UnB.

A plataforma a ser desenvolvida tem como objetivo oferecer suporte à disciplinas baseadas em métodos ativos de ensino, com foco na Metodologia de Aprendizado Orientado a Projetos. Mas além disso, pretende-se que a plataforma possua estrutura necessária para ser extendida para outras metodologias semelhantes, como por exemplo , a baseada em problema. Dessa forma, ela irá centralizar o controle de entregas, os prazos e os feedbacks obtidos no processo.


#### 1.3. Referências Bibliográficas

Template do documento. Disponível em : :https://www.ibm.com/support/knowledgecenter/SSWMEQ_4.0.6/com.ibm.rational.rrm.help.doc/topics/r_vision_doc.html . Acesso em: 22/02/2021.

#### 1.4. Visão Geral

O documento encontra-se organizado conforme o template fornecido pela IBM com o objetivo de possibilitar um melhor acesso às informações disponíveis. Apresenta-se inicialmente a motivação para implementação do sistema que levou ao desenvolvimento da proposta. Então são expostos os envolvidos na realização do projeto, explicitando a equipe de desenvolvimento e o valor que será agregado aos usuários por meio da plataforma. Logo, neste documento são retratadas todas as funcionalidades da plataforma e demais requisitos fundamentais para a documentação do mesmo.

### 2. Posicionamento

#### 2.1. Oportunidade de Negócios

As metodologias ativas de ensino e aprendizagem ganharam espaço nos diversos graus de formação. Entretanto, as variações no processo de passagem de conhecimento não foram devidamente acompanhadas pela evolução dos softwares. Dessa forma, apesar de existirem diferentes sistemas que contemplem partes do processo, como por exemplo versionamento de código ou gerenciamento de projetos e entregas, essas informações não encontram-se integradas e não fornecem devido suporte, sendo esta necessidade atendida pelo ActLearning UnB.

Isso porque a partir dele o professor poderá gerenciar os projetos das suas disciplinas e turmas de acordo com os módulos contemplados, acompanhar e avaliar as entregas realizadas, os grupos estabelecidos, assim como gerenciar os feedbacks e notas dos alunos. Enquanto isso, os alunos poderão acompanhar as suas entregas nas disciplinas, por projeto desenvolvido, com alertas por entregas atrasadas, ter acesso aos seus feedbacks de forma mais consistente, assim como acompanhar os grupos dos quais faz parte. Além disso, os projetos resultantes serão divulgados para o publico externo de acordo com a decisão dos professores.  

Esta solução poderá ser comercializada e tem o potencial de se tornar o sistema de acompanhamento de disciplinas de métodos ativos de outras universidades. Além disso, pode ser desenvolvida e integrada a outras plataformas já existentes, como por exemplo, os repositórios de código existentes.


#### 2.2. Descrição do problema

|  |  |  
|--------- | ------ | 
| O problema consiste | na dificuldade dos professores em gerenciar disciplinas com métodos ativos de ensino e nos alunos em acompanhar sua evolução nestas disciplinas. |
| que afeta | a experiência do aluno e a avaliação dos professores |
| cujo o impacto é | um grande tempo gasto no mapeamento das contribuições dos alunos pelo professor e na confusão dos alunos sobre suas entregas.|
| e uma boa solução seria | uma plataforma capaz de gerenciar atividades em grupo de forma democrática, que mapeie as contribuições e forneça um fácil compartilhamento de feedbacks e orientações.|

#### 2.3. Sentença de Posição do Produto

|  |  |  
--------- | ------ |
| Para | professores que utilizam metodologias ativas de ensino baseadas em projeto |
| Que | desejam tornar o gerenciamento dos projetos mais eficiente |
| O ActLeaning UnB | é uma plataforma Web de código fechado e gratuito.|
| Que | torna melhor o processo de entregas e avaliação no acompanhamento de projetos no contexto das disciplinas.|
| Diferente de | plataformas existentes que não foram desenvolvidas com esse propósito, como o github e o moodle que contemplam parte das necessidades de maneira descentralizada|
| Nosso Produto  | irá fornecer entregas melhor definidas, rastreadas e avaliadas ao longo do desenvolvimento dos projetos, reunindo de maneira centralizada o acompanhamento tanto para o professor quanto para o aluno, tornando o processo mais efetivo. |

### 3. Descrição dos Envolvidos e dos Usuários
#### 3.1. Resumo dos Envolvidos

Estão envolvidos no projeto os seguintes: 

Nome | Descrição | Responsabilidade
--------- | ------ | -------
| Equipe de Desenvolvimento  | Estudantes da Universidade de Brasília, orientandos da Prof Dra. Milene Serrano e do Prof. Dr Maurício Serrano na disciplina de Trabalho de Conclusão de Curso. | Desenvolver e implantar o Software descrito neste documento.  |
| Cliente  | Professores Orientadores do Trabalho de Conclusão de Curso | Descrever os problemas e validar o projeto. |

#### 3.2. Resumo dos Usuários

Nome | Descrição
--- | ---
Professor | Indivíduo que realiza a gestão dos projetos oriundos de disciplinas com métodos ativos de ensino e que necessitam de uma plataforma para análise de entregas das equipes. |
Aluno | Indivíduo que realiza projetos e entregas no sistema e que necessitam de uma plataforma para acompanhar disciplinas orientadas a projetos das quais participa. |
Externo | Indivíduo que não possui login no sistema mas visualiza projetos concluídos e pode avaliá-los. |

#### 3.3. Ambiente do Usuário

Sendo a plataforma web, para utilização o usuário precisará apenas de um navegador e internet disponíveis. Como sugestão de uso: Google Chrome e Mozilla Firefox.

#### 3.4. Perfis dos Envolvidos
##### 3.4.1. Equipe de Desenvolvimento

| | |
--------- | ------ |
| Representantes | Adrianne Alves da Silva e Lucas Vitor de Paula | 
|Descrição | Desenvolvedores de Software |
| Tipo | Discentes da disciplina Trabalho de Conclusão de Cursto. | 
|Responsabilidades| Desenvolver e implantar o software descrito neste documento. |
|Critérios de sucesso | Entregar as funcionalidades solicitadas |
|Envolvimento | Alto |

##### 3.4.2. Cliente

| | |
--------- | ------ |
| Representantes | Profª Drª Milene Serrano e Profº Drº Maurício Serrano | 
|Descrição | Cliente que gerou a demanda |
| Tipo | Professores Orientadores | 
|Responsabilidades| Descrever solicitação e validar |
|Envolvimento | Alto |

#### 3.5. Perfis dos Usuários
##### 3.5.1. Professor

|  |  |  
--------- | ------ | 
| Representantes | Professores da Universidade de Brasília |
| Tipo | Professores que utilizam metodologias ativas de ensino, especificamente baseadas em projeto.|
| Responsabilidades| Não possui responsabilidades quanto à subsistência da aplicação, entretanto, necessita realizar o  cadastro das disciplinas que ministra, as turmas, equipes e projetos a serem acompanhados.
| Critérios de sucesso | Permite ao professor acompanhar desempenho das equipes e individuais, gerenciando feedbacks e avaliações.|
| Envolvimento | Alto |


##### 3.5.2. Aluno

|  |  |  
--------- | ------ | 
| Representantes | Alunos da Universidade de Brasília |
| Tipo | Alunos matriculados em disciplinas que usam metodologias ativas de ensino e já cadastradas na plataforma.|
| Responsabilidades| Realizar entregas dos projetos dos quais participa |
| Critérios de sucesso | Permite ao aluno acompanhar os seus projetos e entregas. |
| Envolvimento | Alto |

##### 3.5.3. Externo

|  |  |  
--------- | ------ | 
| Representantes | Pessoas não matriculadas no sistema  |
| Tipo | Interessados em conhecer os projetos desenvolvidos por alunos da universidade de Brasília no contexto das disciplinas com métodos ativos.|
| Responsabilidades| Nenhuma relacionada à existência do sistema, mas pode visualizar e avaliar projetos |
| Critérios de sucesso | Permite ao usuário externo avaliar os projetos e ideias desenvolvidas |
| Envolvimento | Baixo |

#### 3.6. Principais necessidades dos usuários ou envolvidos
#### 3.7. Alternativas e concorrência
##### 3.7.1. Moodle

O Moodle consiste em um software opensource destinado à produção de cursos que
foi desenvolvido para apoiar a filosofia correspondente à educação socioconstrutivista.
Esta filosofia engloba quatro conceitos principais, são eles: construtivismo, construcionismo, construtivismo social e comportamento conectado e separado. O primeiro deles
defende a construção do conhecimento de forma ativa, de acordo com a interação com o
meio. A segunda retrata que a aprendizagem é de fato efetiva quando produz algo para
a experiência do outro. O terceiro trata do benefício do aprendizado colaborativo e, o
último retrata a importância de tentar entender o ponto de vista do outro no processo de
aprendizagem (MOODLE, 2020).

A ferramenta engloba um grande número de funcionalidades relatadas no site oficial. Os módulos apresentados são: Módulo Tarefa, Módulo Chat, Módulo Pesquisa de Opinião, Módulo Fórum, Módulo Questionário, Módulo Recursos, Módulo Pesquisa de Avaliação e Módulo Laboratório de Avaliação. 

##### 3.7.2. Github

O Github consiste em uma plataforma de hospedagem de código para controle de
versão e colaboração que possui recursos gratuitos, comuns aos seus propósitos e recursos pagos, como por exemplo o Single sign-on. Ele permite o trabalho colaborativo e a
distância. Nessa plataforma, os projetos são desenvolvidos em seus repositórios simultaneamente, e estão sujeitos a controle de acesso e visibilidade.

##### 3.7.3. TeamWork

O TeamWork, por sua vez, é uma plataforma de gestão de projetos que combina
recursos para fornecer fluxos de trabalho mais inteligentes. Possui recursos para melhorar
a comunicação da equipe e ampliar o foco de execução dos projetos em diferentes versões, como por exemplo o TeamWork for Enterprise. Esta ferramenta fornece suporte,
blog, gerenciamento de times, acompanhamento das tarefas do projeto, entre outros.

##### 3.7.4. Edmodo

O Edmodo, por fim, é uma rede global de comunicação que procura englobar
todos os estudantes por meio de atividades interativas com os professores através de
planners. Nele, os alunos conseguem se comunicar entre si e com os professores, a fim de
resolver possíveis problemas, retirar dúvidas e compartilhar conteúdos. Além disso, é uma
ferramenta gratuita e disponível para todos.

### 4. Visão Geral do Produto
#### 4.1. Perspectiva do produto

O sistema terá a função de auxiliar professores, que ministrem disciplinas orientada a métodos ativos de ensino, no acompanhamento dos projetos e entregas realizadas ao longo do semestre corrente. O mesmo fornecerá o gerenciamento das entregas, módulos e avaliações a fim de centralizar informações, em um único sistema web, fornecendo dados a respeito da participação de cada aluno nas entregas e feedback do professor.

#### 4.2. Resumo dos recursos

| **Benefício** | **Recursos de suporte** |
| --- | --- |
| Acompanhamento de contribuição dos alunos | Relação da participação de cada aluno nas entregas.|
| Gerenciamento de grupos | Registro da formação de grupos e trocas de componentes |
| Rápida visualização de feedbacks | Feedbacks individuais das entregas, feedback dos projetos finais |
| Gerenciamento de entregas | Entregas em grupo e individuais de acordo com a natureza, código ou artefatos, calendário com datas de entrega  |
| Gerenciamento de turmas | Cálculo da nota final de cada usuário das turmas cadastradas segundo entregas realizadas |
| Personalização de Projetos | Modelo padrão de projeto e possibilidade de ajuste de visualização e de estrutura |
| Aviso de entregas | Alerta de entregas próximas ou atrasadas |

### 5. Recursos do Produto

* Inscrever em uma disciplina cadastrada no sistema
* Cadastrar, editar, apagar senha de acesso à turma
* Logar, cadastrar no sistema
* Editar cadastro no sistema
* Apagar usuário do sistema
* Visualizar usuários cadatrados no sistema
* Cadastrar, editar, apagar disciplina no sistema
* Visualizar disciplinas por usuário
* Visualizar todas as disciplinas cadastradas no sistema
* Cadastrar, editar, apagar módulo de uma disciplina
* Visualizar módulos de uma disciplina 
* Pesquisar por disciplinas, módulos ou turmas
* Cadastrar, editar, apagar projeto de uma disciplina
* Visualizar e filtrar projetos de uma disciplina;
* Cadastrar, editar, apagar entrega no sistema
* Visualizar entregas realizadas
* Cadastrar, editar, apagar um tema no sistema
* Visualizar temas cadastrados
* Alertar sobre entregas atrasadas ou próximas 
* Visualizar alertas
* Personalizar projetos
* gerenciar propostas de projeto
* Gerenciar grupo de alunos de um projeto
* Realizar, editar entregável individual ou em grupo
* Definir participantes da entrega
* Guardar histórico de grupo
* Visualizar datas de entregas criadas
* Visualizar avaliação de disciplina
* Visualizar entregas e entregáveis por módulo
* Visualizar avaliação de entregável
* Atribuir nota e feedback para membros do grupo
* Visualizar nota individual
* Visualizar feedback do projeto
* Avaliar disciplina
* Visualizar nota final do semestre
* Votar em projeto
* Visualizar contribuição individual de cada membro da equipe em projeto
* Visualizar projetos finalizados e filtrá-los
* Mostrar projetos finalizados por ordem de pontuação
* Definir data final do projeto
* Cadastrar definição de grupo e projeto do semestre

### 6. Restrições

Para utilização do produto descrito neste documento, o usuário manipulará dados do sistema armazenados em nuvem, implicando assim em certas limitações, tais como:

* O usuário deve dispor de acesso a internet;
* O usuário deve dispor de um navegador;
 
### 7. Intervalos de Qualidade
#### 7.1. Restrições de Implementação

A plataforma deve possuir estrutura pronta para possível expansão para outras metodologias ativas de ensino, como por exemplo, a baseada em problemas. Além disso, devem ser utilizados padrões de projeto e de qualidade de código, a fim de facilitar evoluções futuras.

Além disso, a plataforma seguirá arquitetura definida no documento de arquitetura, previamente documentada.

#### 7.2. Requisitos do Sistema

O sistema poderá ser acessado por qualquer computador que possua um browser(Mozilla Firefox ou Google Chrome) e acesso à internet, compatível com os sistemas operacionais Linux, Windows ou Mac. Além disso, o mesmo poderá ser utilizado em dispositivos móveis utilizando o navegador.

#### 7.3. Requisitos de _Design_

O sistema deverá apresentar um visual intuitivo que facilite o acesso às funcionalidades através de caminhos curtos. Além disso, ele deve ser auto explicativo para o usuário e seguir os padrões determinados através dos protótipos.

#### 7.4. Requisitos de Portabilidade

Visto que a plataforma consiste em uma aplicação web, ela poderá ser utilizada em quaisquer computadores com navegadores como chrome, mozilla e firefox quanto em dispositivos móveis, desde que o mesmo possua browser disponível.

#### 7.6. Requisitos de Privacidade

O sistema deve garantir que os projetos sejam acessados adequadamente de acordo com os níveis de acesso adequados de cada usuário.

## Histórico de versão
| Data | Autor | Alteração |
| --------- | ---------- | ---------- |
| 22/03/2021 | Adrianne | Primeira versão do documento, tópicos 1 a 4 |
| 24/03/2021 | Adrianne e Lucas | Tópicos 5 a 7.6 |
| 07/09/2021 | Lucas | Revisão |
| 07/09/2021 | Adrianne | Transferência pra wiki e ajustes de escrita |


