## Índice Analítico
  - 1 [Rich Picture](#1-rich-picture)
    - 1.1 [ActLearning UnB](#11-actlearning-unb)
    - 1.2 [Artefatos](#12-artefatos)
      - 1.2.1 [Geral](#121-geral)
      - 1.2.2 [Aluno](#122-aluno)
      - 1.2.3 [Professor](#123-professor)
      - 1.2.4 [Externo](#124-externo)
      - 1.2.5 [Montagem Grupos](#125-montagem-grupos)
      - 1.2.6 [Entregas](#126-entregas)
    - 1.3 [Requisitos](#13-requisitos)

## 1 Rich Picture

A modelagem de um programa envolve diferentes aspectos ligadas, principalmente, ao cliente, sendo necessário conhecer as suas ideias e visão do produto a ser desenvolvido. Assim, procura-se utilizar uma linguagem mais próxima a pessoas que não são técnicas, a fim de essas compreendam a ideia do sistema. Nesse sentido, o rich picture é um artefato que permite introduzir novas ideias e melhorar o entendimento da equipe de desenvolvimento sobre o problema a ser sanado.

De modo geral ele serve para compilar ideias e tornar mais claros os papeis e sua atividades dentro do ecossistema estudado. Pode ser feito a mão ou utilizando ferramentas gráficas. Os que serão apresentados foram primeiramente feitos a mão e depois digitalizados. 

### 1.1 ActLearning UnB

Observou-se que o sistema estudado possui três principais atores, sendo eles : Aluno, professor e usuário externo. A abordagem para elaboração dos rich pictures consistiu na produção de um rich picture geral considerando o papel de cada um dos atores. E então foi melhor especificado a ação de cada ator no sistema com rich pictures específicos. Além disso, verificou-se que a principal atividade consiste na realização das entregas e montagem dos grupos, sendo assim desenvolvidos rich pictures específicos para esses casos. 

### 1.2 Artefatos
#### 1.2.1 Geral 
#### 1.2.2 Aluno

![aluno](https://i.imgur.com/GfP0vBw.png)

#### 1.2.3 Professor

![Professor](https://i.imgur.com/eSdYFhV.png)

#### 1.2.4 Externo

![Externo](https://i.imgur.com/P3WOrKX.png)

#### 1.2.5 Montagem Grupos

![Grupo](https://i.imgur.com/PT1ZAt6.png)

#### 1.2.6 Entregas

![Entrega](https://i.imgur.com/DB9WVgc.png)


### 1.3 Requisitos 

O processo de elaboração dos rich pictures trouxe atenção para alguns requisitos do sistema. Os mesmos estão relacionados abaixo. 

| # | Requisito | Observação |
| :-: | - | -- |
| 1 | Cadastro de usuários | É preciso que existam 3 diferentes perfis: Usuário externo, professor e aluno |
| 2 | Autenticação usuário | |
| 3 | Cadastro e edição de disciplina | Fornecer informações da disciplina como senha de acesso, bibliografia, entre outros |
| 4 | Configuração do semestre | O professor irá definir configurações específicas do semestre vigente, como número de grupos, número máximo de componentes, se ele irá definir os temas ou serão livres, etc |
| 5 | Inscrição na disciplina | Ao configurar a disciplina o professor irá fornecer uma chave de acesso por meio da qual o aluno poderá se inscrever |
| 6 | Avaliação de disciplina | Os alunos poderão avaliar a disciplina após conclusão | 
| 7 | Cadastro, edição, visualização de projetos | | 
| 8 | Cadastro, edição de temas | Os projetos a serem desenvolvidos devem possuir temas que serão definidos pelo professor e com a possibilidade de serem propostos pelos alunos |
| 9 | Cadastro, edição, visualização de entregas | No decorrer do projeto, podem ser definidas datas de entrega de versão específicas ou de certos artefatos para avaliação |
| 10 | Vinculação de entregas | As entregas são vinculadas ao grupo,retirando a necessidade de entrega por aluno ou entrega repetida | 
| 11 | Composição, edição de grupos | Alunos podem propor formações de grupos a partir das definições do professor |
| 12 | Avaliação de entregas | |
| 13 | Feedback do projeto | |
| 14 | Propor tema | Caso o professor deseje, e possível que os alunos proponham temas para os projetos a serem desenvolvidos. Estas propostas são aceitas ou recusadas pelo professor |
| 15 | Realizar entrega | Os alunos poderão realizar entregas de artefatos ou links nas datas definidas pelo professor |
| 16 | Avaliação de membros do grupo em entrega | Além da avaliação da entrega, pode ser realizada a avaliação individual de cada aluno do grupo | 
| 17 | Criação, visualização de alertas de entrega | Entregas dentro do projeto possuem datas, e para auxiliar os alunos, o sistema notifica a proximidade da data de entrega |

## Histórico de versão
| Data | Autor | Alteração |
| --------- | ---------- | ---------- |
| 18/02/2021 | Adrianne | Primeira versão do documento |
| 19/02/2021 | Lucas | Revisão do documento e digitalização dos diagramas |
| 08/02/2022 | Lucas | Terceira versão - Transferência pra wiki e ajustes finos |