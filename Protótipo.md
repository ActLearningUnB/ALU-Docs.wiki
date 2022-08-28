Para orientar o desenvolvimento através de uma representação visual do sistema, foi desenvolvido o protótipo de alta fidelidade. essa prática auxiliou a equipe a se manter alinhada e a seguir a identidade da plataforma de maneira consistente. Entretanto, para agilizar o processo, não foram desenhados em detalhes os inputs. 

Inicialmente temos a página inicial do sistema, que apresenta a login para professores e alunos e o link de projetos no canto superior direito para acesso do usuário externo. É preciso lembrar que o usuário externo não tem login, e por tanto, só acessa a página de projetos disponível sem a necessidade de permissão. Segue abaixo o protótipo da tela inicial do sistema:

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/Login.png]]

Acessando o link de projetos, o usuário, mesmo sem login é enviado à página de projetos desenvolvidos e divulgados pelas disciplinas, caso o usuário deseje acessar as entregas e demais funcionalidades específicas, é preciso que realizem o login. A seguir serão apresentadas às páginas conforme o perfil de usuário.

1. Usuário Externo 

Logo ao entrar em "Projetos" o usuário externo será redirecionado para a página a seguir.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/prototipo-externo-1.png]]

Caso o usuário deseje clicar em um desses projetos, o visualizará conforme a configuração estabelecida pelo professor, seguindo de forma simplificada o modelo abaixo.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/prototipo-externo-2.png]]

2. Aluno 

Após realizar o login com um perfil de aluno o usuário terá acesso à uma página com uma lista de turmas em que ele está inscrito.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/Minhas%20Turmas-aluno-0.png]]

Ao selecionar uma turma em que está inscrito, o aluno é levado para a página interna da turma. 

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/minha%20turna%20x-aluno-1.png]]

Ao clicar em "entregas", no menu lateral direito o aluno é levado para uma página com todas as entregas da turma, conforme protótipo abaixo.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/minha_turma%20x-aluno-2.png]]

Caso o usuário acesse uma entrega, através de qualquer link, o aluno terá acesso à página interna desta, conforme o protótipo a seguir: 

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/minha_turma%20x-aluno-3.png]]

O aluno possui o direito de visualizar as notas e feedback da entrega, caso ele tente acessar essa página obterá o seguinte resultado de layout:

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/minha_turma%20x-aluno-4-feedback-entrega.png]]

A partir de qualquer página do sistema é possível que o aluno pesquise uma turma, seja uma que o mesmo já esteja cadastrado ou qualquer outra presente no sistema. Ao pesquisar uma turma no campo de pesquisa, será apresentada uma lista de turmas conforme a tela abaixo: 

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/aluno-busca%20de%20turmas.png]]

Para ter acesso à uma turma, é preciso que seja realizada uma inscrição. Ao clicar clicar para se inscrever numa turma, será aberto um popup para inserção de senha: 

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/inscricao-turma.png]]

O aluno pode ainda avaliar as disciplinas das quais ele participou no semestre, sendo assim, a página de avaliação de disciplinas, terá a seguinte estrutura: 

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/aluno-avalia-diciplina.png]]

Como forma de programação e acompanhamento pessoal o aluno tem acesso ao calendário de entregas, que fornece de forma resumida uma agenda com todas as entregas que ele precisa realizar e/ou já realizou. Essa funcionalidade pode ser observada abaixo:

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/auno-calendario-entregas.png]]

3. Professor

Assim como o aluno, para acessar as suas funcionalidades o professor precisa realizar o login. Após realização do login na plataforma, a primeira página do professor será uma lista das suas disciplinas. Nela, ele ainda poderá criar uma nova disciplina ou acessar uma disciplina de forma direta. 

Abaixo uma imagem desta página home. 

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-home-0.png]]

Havendo a necessidade, por hora, o professor poderá criar uma nova disciplina. 
O protótipo desta página seguirá o molde abaixo.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-criar-diciplina-2.png]]

Ao entrar em uma disciplina o professor poderá visualizar todas as turmas daquela disciplina, conforme protótipo.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-turmas-1.png]]

Além disso, o professor, ao acessar a edição da disciplina o professor terá acesso à edição, inclusive do template inicialmente configurado.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-editar-disciplina-3.png]]

O professor poderá, por consequência, visualizar os detalhes de uma disciplina.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-disciplina%20-%20detalhes.png]]

Caso o professor acesse a página de entregas, a partir de uma disciplina, ele poderá visualizar a lista de todas as entregas desta.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-disciplina%20-%20entregas-4.png]]

Além do mais, será possível que ele cadastre uma nova entrega, seja para a disciplina (aplicável em todas as turmas) ou diretamente para uma turma específica.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-cadastrar-entrega-5.png]]

A página da turma terá um botão para adição de um módulo, tarefas ou material de apoio,  conforme mostrado abaixo,

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-disciplina-6.png]]

Para que o professor possa visualizar todas as avaliações feitas pelos alunos a respeito de uma disciplina, ele terá uma página específica com essas informações.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-avalia%C3%A7%C3%B5es-disciplina-7.png]]

Assim como o aluno, o professor terá acesso à um calendário com todas as informações sobre as entregas das disciplinas que ele ministra. 

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-calendario-9.png]]

A fim de realizar a avalição das tarefas fornecendo notas e feedbacks a plataforma apresentará a seguinte página com as entregas pendentes de avaliações individuais e em grupo, com um link para o que foi entregue.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-avalia-atividade-10.png]]

Ao escolher pelo cadastro de material o professor terá acesso à um campo de descrição, anexo e data.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-cadastra-material-%2011.png]]

No caso de entregas realizadas em grupo, a tela a ser vista conterá essas informações, com as participações de cada membro do grupo e os feedbacks fornecidos pelo professor.

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-entrega-atividade-grupo-12.png]]

Além do cadastro do módulo, o professor poderá visualizar os dados de um módulo conforme página a seguir. 

[[https://github.com/ActLearningUnB/ALU-Docs/blob/master/professor-cadastra-m%C3%B3dulo-13.png]]

É preciso salientar que ao longo do desenvolvimento, aspectos de usabilidade foram modificados, configurando esse protótipo como um protótipo de média fidelidade, contando com alguns componentes mais genéricos conforme apresentado.


| Data | Autor | Alteração |
| --------- | ---------- | ---------- |
| 15/03/2021 | Lucas | Primeira versão fluxo aluno |
| 22/03/2021 | Adrianne e Lucas | Revisão do fluxo |
| 24/04/2021 | Adrianne e Lucas | Primeira versão fluxo professor |
| 05/09/2021 | Lucas | Adição do fluxo do usuário externo |
| 22/02/2022 | Adrianne e Lucas | Revisão fluxo professor e usuário externo |



