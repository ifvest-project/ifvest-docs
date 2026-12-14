# Materiais de Revisão

O módulo de **Revisão** vai reunir os materiais de estudo teóricos que os professores escrevem, um por tópico, para os estudantes lerem antes de praticar nos demais módulos.

!!! warning "Módulo implementado no código, ainda desligado na plataforma"
    Em 10/11/2026, entraram no `main` do `ifvest-monorepo` duas telas de administração da Revisão, em `/admin/revisao`, que não aparecem no menu:

    - a página de administração, com a lista de materiais, o histórico de acessos e um carrossel de matérias;
    - a criação de materiais, com o título, a matéria, o link de uma videoaula, o texto e exercícios de fixação escolhidos no banco de questões. Desde 17/11/2026, ela lista como matérias e tópicos as disciplinas e os assuntos do banco de questões.

    Os materiais ainda não podem ser gravados, porque a API não tem as rotas de materiais, e o módulo continua desligado. Por isso, esta página ainda não tem tarefas. Ela será escrita a partir do código quando o módulo for ligado.

⬜ *A confirmar com a equipe, quando o módulo for ligado: qual permissão dará acesso à criação e à edição dos materiais.*

---

## O que já está definido

O que a equipe definiu para o módulo e o que o código já tem estão registrados fora dos guias:

- [Descrição do Sistema — Revisão de Conteúdo](../../descricao-do-sistema.md#revisao-de-conteudo): um material único por tópico, escrito em Markdown, com autoria colaborativa, histórico de alterações e a marcação de auditoria pendente depois de cada edição.
- [Requisitos Funcionais — RFG11 a RFG13](../../requisitos/funcionais.md#rfg11): acesso aos materiais pela hierarquia de conteúdo, formatos dos materiais e autoria pelos professores.
- [Descrição das Funcionalidades — Previstas ou desativadas](../../funcionalidades.md#previstas-ou-desativadas): as telas que já estão no código.

O lado dos estudantes está em [Guia do Aluno — Revisão de Conteúdo](../aluno/revisao.md).

A versão anterior desta página, que descrevia o módulo da plataforma anterior, o design proposto pelo subprojeto de frontend e a discussão sobre a divisão das tarefas entre professor e administrador, está preservada no histórico do repositório.

---

## Fontes desta página

| Conteúdo | Fonte | Data |
|---|---|---|
| Telas de administração da Revisão | Página de administração e tela de criação de materiais, incorporadas ao `main` em 10/11/2026 pelos ramos `feat/tela-revisao-conteudo` e `feat/admin-criar-material`: código do frontend do `ifvest-monorepo` (commits `f98a6a0` e `0335118`, de 17/11/2026), conferido com as rotas do backend | nov/2026 |
| Situação do módulo no V3 | Flag `module_revisao`, na consulta pública `GET /api/v1/features` em `ifvest.com.br` | 18/11/2026 |
| Rotas da API | [Referência da API](../../api.md), gerada do código do backend (commit `e4d7eef`, de 18/11/2026): não há rotas de materiais | nov/2026 |
