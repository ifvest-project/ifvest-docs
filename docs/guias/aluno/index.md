# Guia do Aluno

Este guia ensina, tarefa por tarefa, como usar o IFVest para estudar: praticar no IFQuiz e nos Simulados, treinar redação, acompanhar o seu desempenho e cuidar da sua conta.

!!! info "Versão documentada"
    O guia descreve o **IFVest V3**, em produção, conferido no código em novembro de 2026. A página de **Revisão de Conteúdo** registra um módulo que já tem telas no código, mas segue desligado na plataforma, e ainda não tem tarefas. Ver [Qual versão da plataforma estes guias descrevem](../index.md#qual-versao-da-plataforma-estes-guias-descrevem).

---

## Para quem é este guia

Estudantes que usam o IFVest para se preparar para o ENEM e os vestibulares. Nenhum conhecimento técnico é necessário — basta um navegador de internet, uma conta Google e acesso à plataforma em `ifvest.com.br`.

**O que este guia não cobre:** as funções de criação e gestão de conteúdo — questões, simulados institucionais, propostas e correção de redações —, que dependem de permissões específicas e estão no [Guia do Professor](../professor/index.md), e a administração da plataforma, no [Guia do Administrador](../administrador/index.md).

---

## Mapa da plataforma

Visão rápida do que o estudante encontra no IFVest:

| Módulo | O que você faz nele | Situação |
|---|---|---|
| **IFQuiz** | Jogar quizzes, responder à Pergunta do Dia, ganhar pontos e patentes, disputar o ranking | ✅ Disponível |
| **Simulados** | Montar, resolver e revisar simulados, imprimir o caderno e o gabarito, acompanhar as estatísticas | ✅ Disponível |
| **Redação** | Escrever redações sobre as propostas publicadas e receber a correção pelas competências do ENEM | ✅ Disponível |
| **Flashcards** | Estudar com cartões de pergunta e resposta, por disciplina, assunto e subassunto | ✅ Disponível |
| **Revisão** | Ler materiais de estudo organizados por tópico | 🔵 Implementado, ainda desligado |

Os termos usados na plataforma — disciplina, assunto, tópico, patente, sequência diária, simulado institucional — estão explicados no [Glossário](../glossario.md).

---

## Acessibilidade

Os ajustes de acessibilidade registrados até aqui foram feitos na versão anterior da plataforma; a interface do V3 ainda não tem avaliação registrada. Os detalhes estão em [Acessibilidade da plataforma](../index.md#acessibilidade-da-plataforma).

---

## Como ler as tarefas deste guia

Cada tarefa segue a mesma estrutura — status, acesso, objetivo, pré-requisitos, passos e observações —, explicada em [Como ler as tarefas](../index.md#como-ler-as-tarefas), com a legenda de status.

---

## Estrutura do guia

Antes de começar, as tarefas de conta são comuns a todos: [Acesso e Conta](../conta/acesso.md) e [Perfil e Seus Dados](../conta/perfil.md).

| Página | Conteúdo | Situação |
|---|---|---|
| [IFQuiz](ifquiz.md) | Montar e jogar quizzes, Pergunta do Dia, sequência, patentes, ranking e loja | ✅ Disponível |
| [Simulados](simulados.md) | Montar, resolver, revisar e imprimir simulados; acompanhar o desempenho; denunciar erros | ✅ Disponível |
| [Redação](redacao.md) | Escolher um tema, escrever e enviar a redação, acompanhar a correção | ✅ Disponível |
| [Flashcards](flashcards.md) | Escolher o que estudar e estudar os cartões | ✅ Disponível |
| [Revisão de Conteúdo](revisao.md) | Registro do módulo planejado | 🔵 Implementado, ainda desligado |
| [Glossário](../glossario.md) | Termos da plataforma e organização dos conteúdos | ✅ Disponível |

---

## Conformidade com as normas

Este guia é o item **"Documentação de Usuário"** previsto no mapeamento da **ISO/IEC/IEEE 15289:2019** adotado pelo projeto (ver [Planejamento da Documentação — Itens da norma adotados](../../planejamento.md#itens-da-norma-adotados)): a 15289 exige que o item exista e define seu papel — *explicar como usar, não o que existe*; a estrutura e o conteúdo seguem a **ISO/IEC/IEEE 26514:2022** — *Design and development of information for users* (edição vigente, que substituiu a ISO/IEC 26514:2008 e renomeou o escopo de "documentação de usuário" para "informação para usuários").

Ambas as normas permitem **adaptação ao contexto do projeto** (*tailoring*), desde que a seleção de elementos aplicados e adiados seja registrada. Este é o registro:

| Elemento da 26514 | Onde está | Situação |
|---|---|---|
| Análise de público-alvo e tarefas | Seção "Para quem é" + inventário de tarefas por módulo | ✅ Aplicado |
| Informação instrucional (tarefas passo a passo) | Corpo das páginas de módulo | ✅ Aplicado: IFQuiz, Simulados, Redação, Flashcards e conta, conferidos no código do V3 |
| Informação conceitual (o que cada módulo é) | "Mapa da plataforma" + introdução de cada página | ✅ Aplicado |
| Solução de problemas | Seção "Erros e situações comuns" de cada página | ✅ Aplicado |
| Mensagens de erro (textos exatos) | Nas tabelas de erros, conferidas no código | 🟡 Aplicado onde há mensagem definida |
| Informação de referência | Coberta fora do guia pela [Descrição das Funcionalidades](../../funcionalidades.md) | ✅ Coberto pela Fase 3 |
| Glossário | Página [Glossário](../glossario.md) | ✅ Aplicado |
| Informação de acessibilidade da plataforma | [Seção comum aos guias](../index.md#acessibilidade-da-plataforma) | 🟡 Normas de referência identificadas; a interface do V3 ainda não foi avaliada |
| Ilustrações | Capturas de tela nas tarefas | ✅ Aplicado: telas do V3, capturadas em novembro de 2026 |
| Acessibilidade da documentação | [Convenções comuns aos guias](../index.md#convencoes-de-acessibilidade-destes-guias) | ✅ Aplicado: capturas com texto alternativo e marcadores sempre com a palavra |
| Tarefas de conta e perfil | [Seção Conta](../conta/acesso.md), comum a todos | ✅ Aplicado |
| Validação com usuários | Prevista conforme a **ISO/IEC/IEEE 26513** (testes e revisão de documentação) | ⬜ Pendente — adiada para 2027, para ser feita junto com a validação da plataforma com os estudantes |
