# Revisão de Conteúdo

O módulo de **Revisão** (`/revisao`) vai reunir os materiais de estudo teóricos da plataforma, um por tópico, para você estudar a teoria antes de praticar nos demais módulos.

!!! warning "Módulo implementado no código, ainda desligado na plataforma"
    As telas de **Revisão** do estudante entraram no código do IFVest V3 em 17/11/2026, mas o módulo continua desligado na plataforma em produção, e a API ainda não tem as rotas dos materiais. O link **Revisão** do cabeçalho fica riscado e sem clique, o cartão da página **Início** fica cinza, com o selo *"Temporariamente desabilitado"*, e o endereço `/revisao` mostra a página **Em Breve**.

    Por isso, esta página ainda não tem tarefas. Ela será escrita a partir do código quando o módulo for ligado.

---

## O que já está definido

O que a equipe definiu para o módulo e o que o código já tem estão registrados fora dos guias:

- [Descrição do Sistema — Revisão de Conteúdo](../../descricao-do-sistema.md#revisao-de-conteudo): um material único por tópico, escrito em Markdown, com autoria colaborativa e histórico de alterações.
- [Requisitos Funcionais — RFG11 a RFG13](../../requisitos/funcionais.md#rfg11): acesso aos materiais pela hierarquia de conteúdo, formatos dos materiais e autoria pelos professores.
- [Descrição das Funcionalidades — Previstas ou desativadas](../../funcionalidades.md#previstas-ou-desativadas): as telas que já estão no código.

O lado dos professores está em [Guia do Professor — Materiais de Revisão](../professor/materiais-de-revisao.md).

A versão anterior desta página, que descrevia o módulo da plataforma anterior e o design proposto pelo subprojeto de frontend, está preservada no histórico do repositório.

---

## Fontes desta página

| Conteúdo | Fonte | Data |
|---|---|---|
| Situação do módulo no V3 | Código do frontend do `ifvest-monorepo` (commit `0335118`, de 17/11/2026): rotas `/revisao`; flag `module_revisao`, na consulta pública `GET /api/v1/features` em `ifvest.com.br` | 18/11/2026 |
| Rotas da API | [Referência da API](../../api.md), gerada do código do backend (commit `e4d7eef`, de 18/11/2026): não há rotas de materiais | nov/2026 |
| Comportamento de um módulo desligado | [Descrição das Funcionalidades — Módulos desligados](../../funcionalidades.md#modulos-desligados) | nov/2026 |
