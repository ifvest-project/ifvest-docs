# Planejamento da Documentação

Este documento apresenta o mapeamento de toda a documentação a ser produzida para o projeto IFVest, organizando os itens por ordem de produção com base em suas dependências, e registrando as normas e os critérios adotados.

A ordem não é arbitrária — ela segue o princípio de que **você não consegue documentar algo que ainda não entendeu**. Para escrever como um usuário usa o sistema, você precisa antes saber o que o sistema faz. Para saber o que ele faz, você precisa antes entender como está construído. E assim por diante.

!!! info "A documentação descreve o IFVest V3"
    Desde 18/09/2026, a plataforma em produção é o **IFVest V3**, desenvolvido do zero e publicado no lugar da versão anterior, no mesmo endereço, com stack, modelo de dados e organização de perfis diferentes. Esta documentação descreve o V3.

    O conteúdo produzido para a versão anterior está preservado no histórico do repositório, com a etiqueta `legado-v2`, e a trajetória da plataforma está no [Registro de Versões](versoes.md). O que a troca de plataforma mudou na documentação está em [O que a mudança de plataforma afeta](#o-que-a-mudanca-de-plataforma-afeta).

---

## O que está sendo documentado

O **IFVest V3** é uma aplicação educacional de apoio à preparação para o ENEM e vestibulares, com ferramentas de prática para estudantes e de gestão acadêmica para professores.

| | |
|---|---|
| **Frontend** | React e TypeScript, construído com Vite |
| **Backend** | Python com FastAPI |
| **Hospedagem** | Servidor próprio (VPS), sob o domínio `ifvest.com.br` |
| **Banco de dados** | PostgreSQL |
| **Autenticação** | Firebase |
| **Infraestrutura local** | Docker Compose |

Duas características do domínio orientam toda a documentação:

- **Hierarquia de conteúdo** — todo material e questão obedece à estrutura **Disciplina → Assunto → Tópico**.
- **Permissões granulares (RBAC)** — o sistema não se apoia apenas nos cargos de aluno e professor: há uma camada de permissões específicas, atribuídas por administradores, que controlam ações individuais.

Estão em produção os módulos **IFQuiz**, **Simulados**, **Redação** e **Flashcards**, o **Banco de Questões**, a **Auditoria de Questões**, a **Área do Professor** e o **Painel Administrativo**. A **Revisão de Conteúdo** tem telas no código, mas está desligada e ainda não tem rotas na API (ver [Descrição do Sistema — Módulos](descricao-do-sistema.md#modulos)).

---

## Legenda de Status

| Ícone | Status |
|-------|--------|
| ⬜ Pendente | Ainda não iniciado |
| 🟡 Em andamento | Em processo de produção |
| ✅ Concluído | Disponível na documentação |

Esta legenda indica o **andamento da produção de cada documento**. Dentro dos guias de usuário, os mesmos ícones aparecem com outro significado — o de indicar a situação de cada funcionalidade na plataforma —, conforme a legenda própria de cada guia.

---

## Diagrama de Dependências

O diagrama abaixo mostra as quatro fases da documentação e as dependências entre os itens. As setas indicam que um item depende do anterior para ser produzido.

```mermaid
flowchart TD
    subgraph F1["📘 FASE 1 — Base"]
        A["✅ Descrição do Sistema"]
        B["✅ Arquitetura do Sistema"]
    end

    subgraph F2["📙 FASE 2 — Conteúdo"]
        C["✅ Especificação de Requisitos"]
        D["✅ Subprojetos e Projetos Paralelos"]
    end

    subgraph F3["📒 FASE 3 — Detalhamento"]
        E["✅ Descrição das Funcionalidades"]
        F["✅ Referência à API (OpenAPI)"]
        G["✅ Registro de Versões"]
    end

    subgraph F4["📗 FASE 4 — Usuário"]
        J["✅ Conta e Perfil"]
        I["🟡 Guias por módulo"]
        L["✅ Glossário"]
    end

    A --> C
    A --> D
    A --> E
    B --> C
    B --> E
    B --> F
    C --> E
    D --> E
    E --> J
    E --> I

    style F1 fill:#dbeafe,stroke:#2563eb,color:#1e3a5f
    style F2 fill:#fef9c3,stroke:#ca8a04,color:#713f12
    style F3 fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    style F4 fill:#dcfce7,stroke:#16a34a,color:#14532d
```

---

## Fases em Detalhe

### 📘 Fase 1 — Base

!!! info "Por que vem primeiro?"
    Estes são os documentos fundacionais. Qualquer outro item da documentação depende de ter a visão geral do sistema e sua arquitetura claramente definidas. Sem isso, não é possível especificar requisitos, descrever funcionalidades nem orientar usuários.

| Item | Descrição | Status |
|------|-----------|--------|
| Descrição do Sistema | O que é o IFVest, qual problema resolve, quem usa, quais módulos existem e como o conteúdo e as permissões estão organizados. | ✅ Concluído |
| Arquitetura do Sistema | Como o sistema está organizado: frontend em React, backend em FastAPI, banco PostgreSQL, autenticação Firebase, topologia de produção e implantação. Inclui o modelo de dados, a referência da API e os diagramas C4. | ✅ Concluído |

---

### 📙 Fase 2 — Conteúdo

!!! info "Por que vem em segundo?"
    Com a base definida, é possível registrar formalmente o que o sistema deve fazer e mapear o que está sendo desenvolvido pelas frentes de trabalho. Esses dois itens alimentam diretamente o detalhamento da fase seguinte.

| Item | Descrição | Status |
|------|-----------|--------|
| Especificação de Requisitos | Consolidação do que o sistema deve fazer (requisitos funcionais) e como deve se comportar (desempenho, acessibilidade, segurança). Organizada em dois níveis: requisitos da plataforma, a partir da especificação anterior atualizada para o IFVest V3, e requisitos por módulo, a partir do levantamento preenchido pelas equipes dos subprojetos. Os requisitos do IFVest Reader, aplicativo à parte, estão registrados com a situação a verificar. | ✅ Concluído |
| Subprojetos e Projetos Paralelos | Frentes de trabalho do projeto e produtos que se integram ao ecossistema, como o leitor de PDFs educacionais e o extrator de questões por IA. | ✅ Concluído |

---

### 📒 Fase 3 — Detalhamento

!!! info "Por que vem em terceiro?"
    Com sistema, arquitetura e requisitos documentados, é possível detalhar cada funcionalidade, referenciar a documentação de API e registrar o histórico de mudanças. Estes itens são a ponte entre a estrutura técnica e o uso do sistema.

| Item | Descrição | Status |
|------|-----------|--------|
| Descrição das Funcionalidades | O que cada módulo faz, com a Revisão de Conteúdo registrada como módulo previsto. Produzida a partir do código, antes da nova especificação de requisitos; a situação de cada requisito na plataforma é registrada na própria especificação. | ✅ Concluído |
| Referência à API (OpenAPI) | Especificação OpenAPI gerada a partir do código-fonte, publicada de forma estática e interativa. | ✅ Concluído |
| Registro de Versões | Histórico das mudanças relevantes na plataforma, incluindo a transição da versão anterior para o IFVest V3. | ✅ Concluído |

---

### 📗 Fase 4 — Usuário

!!! info "Por que vem por último?"
    A documentação de usuário só pode ser produzida quando as funcionalidades estão descritas e os requisitos consolidados. Só então é possível escrever guias de uso precisos e completos.

    A referência à API **não é pré-requisito** desta fase: ela documenta o sistema para quem desenvolve, enquanto os guias documentam o uso da plataforma para quem estuda e ensina. As duas seguem em paralelo.

!!! note "Os guias foram revisados com a interface entregue"
    Os guias foram escritos antes da entrega do IFVest V3, com o material de design da frente de interface como base da **camada de interface** de cada tarefa (ver [Separação entre o estado atual e o estado previsto](#separacao-entre-o-estado-atual-e-o-estado-previsto)). Em outubro de 2026, foram revisados com base no código da interface entregue: telas, botões e mensagens passaram a ser os da plataforma em produção, e o que o design previa e não foi implementado ficou registrado em cada página. Em novembro de 2026, ganharam as páginas de Redação e o Guia do Administrador, escritos já a partir do código, e as páginas de Flashcards foram reescritas a partir do código do módulo. No mesmo mês, os guias ganharam as capturas de tela, tiradas na plataforma em produção e no ambiente local da equipe, cada uma com texto alternativo.

    As páginas da Revisão de Conteúdo, módulo ainda desligado, ficam nos guias sem tarefas, com o que o código já tem e links para o que a equipe definiu. Serão escritas a partir do código quando o módulo for ligado.

| Item | Descrição | Status |
|------|-----------|--------|
| Conta e Perfil | Tarefas comuns a todos: entrar com a conta Google, completar o cadastro e aceitar os termos, sair, ligar o alto contraste, consultar o perfil, alterar o apelido, acompanhar a atividade, sair do ranking, exportar os dados e excluir a conta. Seção única, referenciada pelos demais guias. | ✅ Concluído |
| Guias por módulo | Passo a passo das ações de cada módulo, organizadas por objetivo do usuário e com indicação da permissão exigida, quando houver. IFQuiz, Simulados, Redação, Flashcards, Banco de Questões, Auditoria de Questões e Painel Administrativo documentados para o IFVest V3, com capturas de tela; falta a validação com usuários, adiada para 2027, para ser feita junto com a validação da plataforma com os estudantes. | 🟡 Em andamento |
| Glossário | Termos da plataforma e explicação de como os conteúdos e as permissões estão organizados. | ✅ Concluído |

!!! note "A estrutura dos guias acompanha o modelo de permissões"
    A versão anterior separava os guias por cargo — um para o aluno, outro para o professor. Como o IFVest V3 adota **permissões granulares** sobre os cargos, a organização por perfil deixa de ser suficiente: uma mesma tarefa pode estar disponível a usuários diferentes conforme as permissões que possuem.

    Os guias passam, portanto, a se organizar **por módulo e por tarefa**, indicando em cada uma, no campo **Acesso**, a permissão exigida. A divisão entre o Guia do Aluno e o Guia do Professor foi mantida como porta de entrada por público: o Guia do Professor reúne as tarefas que dependem de permissões de conteúdo e de redação, e o Guia do Administrador, as do Painel Administrativo, que dependem da permissão de administrador.

---

## O que a mudança de plataforma afeta

A substituição da plataforma não descarta a documentação já produzida. O que se mantém é o que descreve o **propósito** do sistema; o que se refaz é o que descreve sua **construção**.

| Item | Situação |
|---|---|
| Descrição do Sistema | Aproveitada em grande parte — mudam os módulos, a hierarquia de conteúdo e a organização de perfis |
| Especificação de Requisitos | Aproveitada como base dos requisitos da plataforma — entram as permissões granulares, os simulados e a Redação — e complementada pelos requisitos por módulo, levantados com as equipes |
| Diagrama C4 de Contexto | Aproveitado com ajustes |
| Diagramas C4 de Contêineres e Componentes | Refeitos — descrevem uma estrutura que deixa de existir |
| Arquitetura do Sistema | Refeita — a stack é outra |
| Descrição das Funcionalidades | Refeita — derivada do código da versão anterior |
| Guias de Uso | Refeitos, reaproveitando o material de design da frente de interface |
| Registro de Versões | Preservado e ampliado — a transição passa a fazer parte do histórico |
| Glossário | Aproveitado em parte — a hierarquia de conteúdo mudou de ordem |
| Normas, critérios e método | Integralmente preservados |

!!! note "Uma condição diferente, e melhor"
    A documentação da versão anterior foi produzida **anos depois** do sistema, por leitura de código e de relatórios. A do IFVest V3 é produzida **junto com o desenvolvimento**, com acesso às decisões enquanto são tomadas.

    Isso desloca o principal risco: deixa de ser a reconstrução de conhecimento perdido e passa a ser o acompanhamento de um sistema em construção acelerada. Os critérios registrados abaixo — evidência confirmada, separação de camadas e registro de divergências — respondem a esse risco.

---

## Como a documentação é produzida

A ordem das fases responde *o que* documentar primeiro. Esta seção registra *como* cada item é produzido — os critérios aplicados de forma uniforme em toda a documentação.

### Critério de evidência

**Nada é documentado sem fonte confirmada.** Cada informação registrada tem origem rastreável em uma destas fontes:

| Fonte | Uso |
|---|---|
| Código-fonte dos repositórios | Comportamento implementado: rotas, modelos de dados, validações e regras de acesso |
| Documento de onboarding e decisões de projeto | Escopo, stack, regras de negócio e definições acordadas pela equipe |
| Material da frente de design | Interface prevista antes da entrega do V3 e registro do que o design previa e não foi implementado |
| Especificação OpenAPI | Contrato da API entre backend e frontend |
| Registros de reunião | Decisões que alteram escopo, atribuições ou funcionamento |

Quando uma informação não pode ser confirmada, ela **não é inferida**: registra-se uma pendência explícita no lugar, indicando o que falta e com quem esclarecer.

### Separação entre o estado atual e o estado previsto

O sistema é documentado enquanto está sendo construído. Por isso, cada informação é classificada em uma de duas camadas:

- **Camada estável** — objetivo, pré-requisitos e sequência de passos de cada tarefa. Descreve o que o usuário faz, não a tela em que faz, e por isso sobrevive a mudanças de interface.
- **Camada de interface** — telas, botões e caminhos de navegação. É a parte volátil. Antes da entrega do V3, aparecia identificada como prevista, com a fonte citada e a ressalva de que o design podia mudar. Desde outubro de 2026, descreve a interface entregue, conferida no código, no commit citado nas Fontes de cada página.

Essa separação é o que permitiu produzir documentação útil antes da entrega das funcionalidades, sem produzir material descartável, e atualizar os guias com rapidez quando a interface foi entregue.

### Registro de divergências

Quando duas fontes se contradizem — por exemplo, um documento de projeto descrevendo um comportamento e o código implementando outro —, a divergência é **registrada na própria página**, com a indicação de qual fonte foi adotada e por quê. Divergências não são resolvidas silenciosamente.

### Formato e publicação

A documentação é produzida em formato **docs-as-code**: o conteúdo é escrito em Markdown, versionado em repositório Git e mantido junto ao projeto, o que permite revisar alterações, recuperar versões anteriores e atualizar documentação e software no mesmo fluxo de trabalho.

A publicação utiliza o **MkDocs** com o tema Material, que converte os arquivos-fonte em um site navegável com busca e sumário. Os diagramas de arquitetura são igualmente descritos em texto, com **PlantUML**, e renderizados na geração do site.

---

## Norma de referência

Esta estrutura foi definida com base na **ISO/IEC/IEEE 15289:2019** — norma internacional que especifica o conteúdo mínimo dos itens de documentação ao longo do ciclo de vida de sistemas de software —, complementada por:

- **ISO/IEC/IEEE 12207:2017** — *Software life cycle processes*. Estabelece a documentação como parte integrante do ciclo de vida do software, e não como produto separado. É a norma cujos processos a 15289 mapeia.
- **ISO/IEC/IEEE 26514:2022** — *Design and development of information for users*. Orienta a estrutura e o conteúdo da documentação de usuário produzida na Fase 4.
- **ISO/IEC/IEEE 26513:2017** — *Requirements for testers and reviewers of information for users*. Orienta a validação dos guias com usuários, adiada para 2027.

Para a acessibilidade, a documentação toma como referência a **WCAG 2.2** e a **ABNT NBR 17225:2025**, no nível AA, sem declaração de conformidade (ver [Guias de Uso — Normas de referência](guias/index.md#normas-de-referencia)).

A 15289, a 12207 e a 26514 permitem **adaptação ao contexto do projeto**, desde que a seleção dos itens produzidos e omitidos seja registrada. Os itens adotados e as páginas em que estão vêm a seguir, e depois os não adotados.

### Itens da norma adotados

Cada item de informação da ISO/IEC/IEEE 15289 adotado corresponde a uma ou mais páginas desta documentação:

| Item de informação (seção da norma) | Páginas | Status |
|---|---|---|
| *Concept of operations* (10.8) | [Descrição do Sistema](descricao-do-sistema.md) e [Descrição das Funcionalidades](funcionalidades.md) | ✅ Concluído |
| *System architecture description* (10.58) | [Arquitetura do Sistema](arquitetura.md) e [Diagramas C4](c4/contexto.md) | ✅ Concluído |
| *Database design description* (10.14) | [Modelo de Dados](modelo-de-dados.md) | ✅ Concluído |
| *Interface description* (10.28) | [Referência da API](api.md) | ✅ Concluído |
| *System requirements specification* (10.60) | [Requisitos Funcionais](requisitos/funcionais.md) e [Requisitos Não Funcionais](requisitos/nao-funcionais.md) | ✅ Concluído |
| *Configuration status report* (10.11), em parte: o histórico de versões | [Registro de Versões](versoes.md) | ✅ Concluído |
| *User documentation* (10.67), com a ISO/IEC/IEEE 26514 | [Guias de Uso](guias/index.md) e [Glossário](guias/glossario.md) | 🟡 Em andamento |
| Sem item correspondente na norma | [Subprojetos](subprojetos/index.md) | ✅ Concluído |

O *Concept of operations* também prevê a análise de impactos e de custo e viabilidade, que esta documentação não cobre.

### Itens da norma não adotados

A ISO/IEC/IEEE 15289 relaciona dezenas de itens de informação, ligados a todos os processos do ciclo de vida. Os grupos abaixo ficam fora desta documentação:

| Grupo | Itens da norma | Motivo |
|---|---|---|
| Acordo e aquisição | *Contract*, *acquisition plan*, *proposal*, *request for proposal* | Não se aplicam: o IFVest é um projeto de extensão, sem contratos nem fornecedores |
| Gestão do projeto | *Project management plan*, *development plan*, *progress report*, *risk management plan* | Ficam com a coordenação do projeto e com cada subprojeto |
| Verificação e validação | *Verification plan*, *validation plan*, *test procedure*, *test report* | São do Eixo 2 — Qualidade, Testes e Acessibilidade. A Arquitetura resume os testes e a integração contínua |
| Configuração e mudanças | *Configuration management plan*, *change request*, *problem report* | São feitas no repositório do código, no GitHub, e os relatos de problemas vão direto às equipes |
| Implantação e operação | *Installation report*, *maintenance procedure*, *transition plan*, *service level agreement* | Ficam no repositório do código, para quem mantém o servidor. A Arquitetura resume a implantação, e a transição para o IFVest V3 está no Registro de Versões |
| Qualidade e processos | *Quality management plan*, *life-cycle policy*, *process description*, *improvement plan* | São voltados a organizações com sistemas de gestão formais |
| Segurança da informação | *Information security plan* | É do Eixo 4 — Infraestrutura, APIs e Segurança. Por ser pública, esta documentação não publica detalhes de segurança |
| Treinamento | *Training plan*, *training documentation* | Não há treinamento formal: os Guias de Uso cumprem esse papel |

---

## Resumindo

O IFVest será considerado documentado quando qualquer pessoa de fora conseguir responder, apenas lendo esta documentação:

**O que é este sistema? Como ele está construído? O que ele faz? O que ele deve fazer? Como eu uso? O que mudou até agora?**
