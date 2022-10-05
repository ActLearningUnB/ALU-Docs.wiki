A proposta deste projeto surgiu dos professores orientadores Dra. Milene Serrano e Dr. Maurício Serrano. A proposta original consistiu no desenvolvimento de uma plataforma para condução de disciplinas orientadas a projetos. Como recursos iniciais básicos do sistema foram sugeridos os seguintes requisitos: 

- Autenticação de usuários (professores, alunos ou visitantes);
- Criação, edição, listagem e deleção de registros de disciplinas e conteúdos associados (ex. módulos conforme ocorre em Paradigmas de Programação);
- Criação, edição, listagem e deleção de registros de Projetos (associados à disciplina e módulo da disciplina);
- Upload de materiais básicos (plano de ensino, cronograma, referências, etc);
- Personalização de projetos (Uso de templates para facilitar a padronização);

Em termos de módulos, foram apresentados os seguintes: 

1. Módulo de Autenticação e Autorização
- Autenticação de Usuários (professores, alunos e visitantes)
2. Módulo de Cadastros:
- Registro do Semestre;
- Registro das Disciplinas;
- Registro dos Módulos das Disciplinas (conteúdos das entregas dos projetos), e
- Registro dos Projetos (projetos por módulo, com participantes identificados).
3. Módulo Elementar:
- Upload dos Planos de Ensino e Cronogramas (por semestre e por disciplina).
4. Módulo Personalização
- Inicialização dos Projetos (pode ser com um template padrão), e
- Personalização dos Projetos (com base no template padrão, viabilizar personalização - ex.mudança de cor, podem até utilizar um Decorator).

## Requisitos 

A partir das sugestões, levantam-se os seguintes requisitos: 

| # | Requisito | Observação |
| :-: | ------ | ------ |
| 1 | Autenticação de usuários | |
| 2 | Criação, edição, listagem e deleção de disciplinas | |
| 3 | Criação, edição, listagem e deleção de Módulos | Criação, edição e deleção dos módulos que integram o semestre |
| 4 | Upload de materiais | Upload de materiais de apoio, links úteis, cronogramas, planos de ensino, etc | 
| 5 | Criação, edição, listagem e deleção de Projetos | |
| 6 | Template de Projetos | Definição de um estilo padrão para os projetos |
| 7 | Personalização de Projetos | A partir da criação do template padrão, será possível realizar alterações específicas para cada projeto | 
| 8 | Criação, edição, listagem e deleção Semestre | Configurações específicas do semestre atual, como número de grupos, número máximo de componentes, se ele irá definir os temas ou serão livres, etc  | 
| 9 | Associação de participantes aos projetos | Os participantes poderão ser divididos em grupo, pertencentes aos projetos |

## Histórico de versão
| Data | Autor | Alteração |
| --------- | ---------- | ---------- |
| 18/02/2020 | Adrianne | Primeira versão do documento |
| 22/02/2021 | Adrianne | Segunda versão - Revisão do documento |
| 08/02/2022 | Lucas | Terceira versão - Transferência pra wiki e ajustes finos |