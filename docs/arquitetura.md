# Arquitetura do Sistema

Esta página descreve como o IFVest está construído: os componentes que formam a plataforma, como se comunicam, onde estão hospedados e como são entregues em produção.

!!! info "Fonte desta descrição"
    O conteúdo foi levantado diretamente do **repositório em produção** (`ifvest-monorepo`) — código-fonte, configurações de infraestrutura e pipeline de implantação. Onde a documentação de apoio da equipe diverge do código, **o código foi adotado**, conforme o [critério de evidência](planejamento.md#criterio-de-evidencia) desta documentação.

---

## Visão geral

O IFVest é uma aplicação web composta por um **frontend de página única** e uma **API REST**, mantidos no mesmo repositório (monorepo) e publicados sob um **único domínio**.

```mermaid
flowchart LR
    U["Usuário<br/>(navegador)"] -->|"HTTPS"| C["Caddy<br/>TLS e proxy reverso"]
    C -->|"/api · /static · /imgs · /health"| A["api<br/>FastAPI"]
    C -->|"demais caminhos"| W["web<br/>nginx + aplicação React"]
    A --> D[("db<br/>PostgreSQL 16")]
    W -.->|"autenticação"| F["Firebase<br/>Authentication"]
    A -.->|"verificação do token"| F
```

| Componente | Tecnologia | Papel |
|---|---|---|
| **Frontend** | React + TypeScript, construído com Vite | Interface do usuário, executada no navegador |
| **Backend** | Python + FastAPI | API REST com as regras de negócio |
| **Banco de dados** | PostgreSQL 16 | Persistência de todos os dados da plataforma |
| **Autenticação** | Firebase Authentication | Identidade dos usuários e emissão de tokens |
| **Proxy reverso** | Caddy | Certificado TLS e roteamento das requisições |

O repositório é organizado em duas aplicações independentes, cada uma com seus próprios testes, dependências e imagem de container, ao lado da infraestrutura e da documentação da equipe:

```text
ifvest-monorepo/
├── ifvest-backend/      # API FastAPI, modelos, serviços e migrations
├── ifvest-frontend/     # aplicação React
├── deploy/              # infraestrutura de produção
├── docs/                # guias da equipe, registros de decisão e auditorias
├── scripts/             # verificação de qualidade manual, em PowerShell
├── .github/workflows/   # integração contínua e implantação
└── .githooks/           # validações executadas antes de cada push
```

---

## Topologia de produção

A plataforma roda em uma **VPS única**, com quatro containers orquestrados por Docker Compose:

| Serviço | Imagem | Porta publicada | Função |
|---|---|---|---|
| `caddy` | Caddy 2 | **80 e 443** | Recebe todo o tráfego externo, emite o certificado TLS e distribui as requisições |
| `web` | nginx | nenhuma | Serve os arquivos estáticos da aplicação React |
| `api` | Python 3.12 | nenhuma | Executa a API FastAPI |
| `db` | PostgreSQL 16 | nenhuma | Banco de dados |

**Apenas o Caddy é acessível de fora.** Frontend, API e banco existem somente na rede interna do Compose — o banco de dados, em particular, não tem nenhuma porta exposta à internet.

O que precisa sobreviver à troca de versão fica em volumes do Docker: os dados do banco, as imagens das questões e os certificados emitidos pelo Caddy.

### Roteamento por caminho

Como frontend e API compartilham o mesmo domínio, o Caddy decide o destino de cada requisição pelo início do caminho:

| Caminho | Destino |
|---|---|
| `/api/*` | API — endpoints da aplicação |
| `/static/*` e `/imgs/*` | API — arquivos e imagens servidos pelo backend |
| `/health` | API — verificação de disponibilidade |
| qualquer outro | Frontend — a aplicação React assume o roteamento |

Estando tudo na mesma origem, **o navegador não precisa de CORS**: o frontend chama a API por caminhos relativos. A lista de origens permitidas continua configurada no backend como camada adicional de proteção: em produção, o próprio domínio, além dos endereços locais (`localhost`), que o código libera sempre, para o desenvolvimento.

O domínio de produção é **`ifvest.com.br`**, com certificado Let's Encrypt emitido e renovado automaticamente pelo Caddy. O endereço `www` redireciona permanentemente para o domínio principal.

---

## Backend

### Tecnologias

| Tecnologia | Versão mínima | Função |
|---|---|---|
| Python | 3.12 | Linguagem |
| FastAPI | 0.115 | Framework da API |
| Uvicorn | 0.32 | Servidor ASGI |
| SQLAlchemy | 2.0 | ORM, em modo assíncrono |
| asyncpg | 0.30 | Driver assíncrono do PostgreSQL |
| Alembic | 1.14 | Migrations do banco de dados |
| Pydantic | 2.10 | Validação de dados e esquemas da API |
| pydantic-settings | 2.7 | Configuração por variáveis de ambiente |
| firebase-admin | 6.5 | Verificação dos tokens de autenticação |
| python-multipart | 0.0.18 | Recebimento de arquivos enviados à API, como o `.zip` da importação de questões |

### Organização

```text
ifvest-backend/src/
├── api/v1/       # rotas: auth, users, features, question_bank, mocktests, essays, quiz, admin, question_imports
├── core/         # segurança, Firebase, catálogo de permissões, guarda dos módulos, paginação, limite de envio
├── models/       # modelos de dados (SQLAlchemy)
├── schemas/      # contratos de entrada e saída da API (Pydantic)
├── services/     # regras de negócio de cada módulo
└── scripts/      # rotinas auxiliares, como a carga de provas pelo terminal
```

O código segue uma **separação em camadas**: as rotas recebem e validam a requisição, os serviços aplicam as regras de negócio e os modelos representam as tabelas. As rotas dos módulos delegam aos serviços o acesso ao banco; as de sessão e de usuários, mais simples, e alguns trechos das rotas do quiz consultam o banco diretamente.

Toda a comunicação com o banco é **assíncrona**, o que permite à API atender várias requisições simultâneas sem bloquear enquanto aguarda o banco de dados.

---

## Frontend

### Tecnologias

| Tecnologia | Versão | Função |
|---|---|---|
| React | 19 | Biblioteca de interface |
| TypeScript | 5.7 | Linguagem, com tipagem estática |
| Vite | 6 | Ferramenta de build e servidor de desenvolvimento |
| React Router | 7 | Roteamento entre telas |
| Firebase SDK | 12 | Autenticação no navegador |
| react-markdown e remark-gfm | 10 e 4 | Exibição do conteúdo das questões em Markdown, com listas, tabelas e imagens |

### Organização

```text
ifvest-frontend/src/
├── core/                  # infraestrutura compartilhada
│   ├── api/               # cliente HTTP de acesso à API, com leitura da paginação
│   ├── auth/              # sessão, integração com o Firebase e nomes das permissões
│   ├── content/           # exibição das questões: enunciado, texto de apoio e alternativas
│   ├── features/          # leitura e aplicação das feature flags
│   ├── hooks/             # hooks reutilizáveis
│   ├── layout/            # estrutura visual comum às telas
│   └── types/             # tipos compartilhados
├── features/              # uma pasta por módulo
│   ├── auth/  home/  quiz/  essays/  mocktests/
│   ├── flashcards/  review/
│   ├── professor/         # área do professor
│   ├── admin/             # painel administrativo
│   └── underDevelopment/  # tela exibida para módulos ainda desativados
└── router/                # definição das rotas da aplicação
```

A organização é **por funcionalidade**: cada módulo da plataforma tem sua própria pasta, com telas, componentes e testes, enquanto `core/` concentra o que é compartilhado.

Três áreas reúnem as tarefas de gestão:

- **Área do Professor** — banco de questões, propostas de redação e fila de correção. Aparece para quem tem ao menos uma das permissões de conteúdo ou de redação. As abas de redação aparecem para todos que entram na área, mas mostram o aviso "Acesso Bloqueado", com o nome da permissão que falta, a quem não pode usá-las.
- **Auditoria de Questões** — página própria (`/auditoria`), em que as questões novas são conferidas e aprovadas, uma a uma ou em bloco. Aparece como a aba "Auditoria" do cabeçalho para quem tem a permissão de auditoria ou a de administrador, e não depende do Painel Administrativo.
- **Painel Administrativo** — visão geral com indicadores, usuários e permissões, moderação das denúncias de questões, importação de questões e controle dos módulos. Restrito à permissão de administrador.

Em produção, o frontend é compilado em arquivos estáticos e servido pelo nginx. Não há renderização no servidor: toda a interface é montada no navegador.

---

## Autenticação e autorização

A plataforma separa duas responsabilidades: **quem é o usuário** fica com o Firebase; **o que ele pode fazer** fica com o backend.

```mermaid
sequenceDiagram
    participant U as Usuário
    participant W as Frontend
    participant F as Firebase
    participant A as API
    participant D as Banco

    U->>W: entra com a conta Google
    W->>F: solicita autenticação
    F-->>W: token de identidade
    W->>A: POST /auth/login com o token no cabeçalho
    A->>F: verifica a assinatura do token
    A->>D: busca o usuário pelo e-mail (cria no primeiro acesso) e registra o acesso
    A-->>W: perfil e permissões
    W->>A: demais requisições, sempre com o token
```

O backend **nunca recebe a senha do usuário**. Ele recebe apenas o token emitido pelo Firebase, verifica sua autenticidade com o SDK administrativo e, a partir do e-mail contido nele, carrega as permissões do usuário no banco.

O login é feito **com a conta Google**, único método oferecido pela aplicação web. No primeiro acesso, a chamada a `/auth/login` cria o registro do usuário, com o apelido "Estudante", e atribui as permissões iniciais; até lá, as demais rotas protegidas respondem que o usuário não existe.

Cada entrada fica no **registro de acessos** (`access_logs`), com a data e a hora, o endereço IP e o navegador, guardado por 180 dias, conforme o Marco Civil da Internet: a própria rotina de login apaga os registros mais antigos. A exportação dos dados e a exclusão da conta pelo usuário também entram nesse registro; na exclusão, sem o vínculo com a conta apagada.

Antes de usar as telas internas, o usuário precisa aceitar os Termos de Uso e a Política de Privacidade, na janela de cadastro do primeiro acesso. A data e a versão do aceite ficam gravadas na conta.

O frontend não bloqueia telas por falta de sessão: quem abre uma tela sem ter entrado não recebe os dados, porque a API recusa as chamadas às rotas protegidas.

!!! note "Divergência: métodos de login"
    O README do backend descreve login por e-mail e senha além do Google. O código implementa apenas o Google: não há tela de cadastro nem de entrada por e-mail e senha. O backend aceita qualquer token do Firebase que contenha um e-mail, então os dois métodos continuariam compatíveis do lado da API. Esta página adota o estado verificado no código.

### Permissões

A autorização é feita por **permissões granulares**, sem papéis fixos. O catálogo atual tem oito permissões:

| Permissão | Autoriza |
|---|---|
| `admin_permission` | Administração da plataforma: painel, permissões e módulos. Quem a tem passa em todas as verificações |
| `create_question` | Cadastrar questões no banco |
| `edit_question` | Editar questões existentes: enunciado, alternativas, gabarito e taxonomia |
| `create_institutional_mocktest` | Criar simulados institucionais, que aparecem para todos os usuários |
| `manage_mocktests` | Editar e excluir simulados criados por outras pessoas |
| `create_essay_proposal_permission` | Criar e editar propostas de redação |
| `grade_essay_permission` | Corrigir redações |
| `audit_question` | Aprovar as questões pendentes de auditoria e editá-las antes da aprovação |

O catálogo fica num único arquivo do backend, lido pelas rotas, pelas permissões iniciais e pela lista oferecida no painel administrativo. A concessão recusa nomes que não estão nele.

As permissões iniciais são atribuídas no primeiro acesso, conforme o e-mail do usuário:

| E-mail | Permissões atribuídas |
|---|---|
| Administrador inicial, definido na configuração | Todas as oito |
| Demais | Nenhuma permissão especial |

Até o commit `e4d7eef`, de 18/11/2026, as contas do domínio `@ifsp.edu.br` recebiam também, na criação, as quatro permissões de conteúdo. Desde então, elas são concedidas por um administrador, e as contas criadas antes mantêm as que receberam.

As permissões iniciais valem **só na criação da conta**: as concessões e revogações feitas depois por um administrador permanecem nos acessos seguintes. A permissão de administrador do administrador inicial não pode ser revogada, e toda concessão e revogação fica no registro de auditoria.

Quando falta uma permissão, a API recusa a chamada informando **qual permissão está faltando** e orientando a procurar um administrador.

### Ambiente de desenvolvimento

Para desenvolver sem depender do Firebase, o backend aceita **tokens simulados** que representam perfis de teste — estudante, professor, corretor e administrador. O mecanismo só funciona com a opção ligada e fora do ambiente de produção: a configuração de implantação define o ambiente como produção, e nele o código ignora os tokens simulados mesmo que a opção seja ativada por engano.

---

## Feature flags

Os módulos da plataforma são ligados e desligados por **feature flags**, sem necessidade de alterar código ou refazer a implantação.

| Módulo | Funcionalidades controladas separadamente |
|---|---|
| **IFQuiz** | Pergunta do dia, ranking, loja de avatares, criação de quiz personalizado |
| **Redação** | Correção de redações, criação de propostas |
| **Simulados** | Simulado aleatório, caderno em PDF e gabarito |
| **Cadastro de questões** | — *(flag própria: o banco de questões é compartilhado pelos Simulados e pelo IFQuiz)* |
| **Flashcards** | — |
| **Revisão** | — |
| **Administração** | — |

As flags obedecem a uma **hierarquia**: desligar um módulo desliga automaticamente todas as suas funcionalidades. O estado de cada flag pode vir do banco de dados, quando alterado pelo painel administrativo, ou do valor padrão, definido por variável de ambiente. Sem alteração, valem os padrões do código: todos os módulos ligados, exceto Flashcards e Revisão. Toda alteração feita pelo painel fica no registro de auditoria.

O controle é aplicado **nas duas pontas**: o backend recusa, com o código 503, as chamadas a módulos e funcionalidades desligados, e o frontend oculta as telas dos módulos desligados — e as da Pergunta do Dia, do Ranking e da Correção de redações —, exibindo uma página "Em Breve" no lugar. Nas demais funcionalidades, a tela continua visível e a ação é recusada pela API (ver [Descrição das Funcionalidades — Módulos desligados](funcionalidades.md#modulos-desligados)). Há três exceções:

- o **painel administrativo** é controlado só pelo frontend — as rotas de administração não consultam a flag e continuam exigindo a permissão de administrador ou, na auditoria de questões, a de auditoria. A página de auditoria, separada do painel, não depende da flag;
- o **caderno em PDF** e o **gabarito** dos simulados são montados no navegador, e a flag deles só esconde os botões que os geram;
- **Flashcards** e **Revisão** ainda não têm rotas na API, e a flag deles controla só as telas. Os cartões dos Flashcards vêm de um catálogo mantido no próprio frontend.

Nas rotas de um módulo, a verificação do módulo vem **antes de tudo**: um módulo desligado responde 503 antes mesmo de identificar o usuário. Depois vêm a identificação, a permissão exigida e, por último, a flag da funcionalidade específica, quando houver.

Se a consulta às flags falhar, o frontend **não presume que os módulos estão ligados**: no lugar do módulo, exibe um aviso com a opção de tentar de novo.

!!! note "O que está ligado em produção"
    O código define quais flags existem e seus valores padrão; **quais estão ativas é estado da produção**, configurado no banco e no ambiente. A lista acima descreve o que a plataforma é capaz de controlar, e a consulta pública `/api/v1/features` informa, para cada flag, se ela está ligada e se o valor vem do banco ou do padrão.

    Na consulta de 18/11/2026, todos os módulos e funcionalidades estavam ligados, exceto a Revisão. Flashcards, Redação e Simulados tinham o valor definido pelo painel, e as demais flags seguiam o padrão do servidor. O resultado difere dos padrões do código só nos Flashcards, ligados pelo painel.

---

## Dados

O banco de dados tem **27 tabelas e 36 chaves estrangeiras**, organizadas em oito domínios:

| Domínio | Tabelas |
|---|---|
| Usuários e permissões | `users`, `permissions`, `user_permissions` |
| Taxonomia | `disciplines`, `subjects`, `topics` |
| Banco de questões | `multiple_choice_questions`, `alternatives`, `question_topics`, `question_imports` |
| Simulados | `fixed_mocktests`, `questions_mocktests`, `user_mocktests`, `user_mocktest_answers` |
| Quiz e gamificação | `quiz_history`, `question_history`, `items`, `transactions` |
| Redação | `proposals`, `support_texts`, `essays`, `gradings`, `essay_annotations` |
| Moderação e auditoria | `question_reports`, `audit_logs`, `access_logs` |
| Plataforma | `feature_flags` |

O diagrama completo, com colunas e relacionamentos por domínio, está em **[Modelo de Dados](modelo-de-dados.md)**.

### Armazenamento de arquivos

A plataforma usa **duas estratégias** para arquivos:

- **Imagens das questões** são gravadas como arquivos em um volume persistente e servidas pela API em `/static` e `/imgs`.
- **Fotos de perfil** e **imagens dos textos de apoio** das propostas de redação são gravadas **dentro do banco**, como dados binários.

Os arquivos `.zip` enviados na importação de questões ficam numa pasta própria da API, fora do volume das imagens e sem acesso pelo navegador, e são apagados quando a importação é aplicada ou 24 horas depois do envio.

O armazenamento no banco simplifica a implantação, mas aumenta o tamanho do banco e dos backups conforme o volume de imagens cresce.

### Carga do banco de questões

As provas entram no banco de duas formas, que aplicam as mesmas regras: um **script de carga executado na VPS** ou a **importação pelo Painel Administrativo**, que recebe as provas num arquivo `.zip`. Nos dois casos, a fonte são os arquivos JSON das provas, um por questão, mantidos fora do repositório:

- a **banca** vem do próprio arquivo, e a carga aceita provas de qualquer banca;
- só entram as **questões objetivas completas** — ao menos duas alternativas, todas com texto ou imagem, e exatamente uma correta; as demais ficam de fora e aparecem no relatório, com o motivo;
- os **textos compartilhados** por várias questões viram o texto de apoio de cada uma delas;
- as **imagens** são copiadas para o volume da API, e as que faltam na fonte são apontadas no relatório.

A carga é **segura para repetir**: uma questão é identificada por banca, ano, número e tipo, e nunca é duplicada. Por padrão, as que já existem são puladas. Com a opção de **atualizar as existentes**, a carga aplica as correções da fonte, mas preserva as questões corrigidas pela moderação, a menos que se peça para sobrescrevê-las. A carga nunca remove questões.

Antes de gravar, é possível **simular** a carga e conferir o relatório. No painel, a simulação é obrigatória: a importação só é aplicada a partir dela, em segundo plano, uma de cada vez. Cada questão atualizada a partir da fonte e cada importação aplicada ficam no registro de auditoria.

As questões inseridas pela carga ou pela importação entram **pendentes de auditoria**, como descrito a seguir.

### Auditoria das questões

Toda questão nova, cadastrada à mão ou trazida pela carga, entra no banco como **pendente de auditoria**. Ela só passa a ser usada no quiz, na Pergunta do Dia e nos simulados depois de aprovada por alguém com a permissão `audit_question`. A regra é aplicada no backend, nas consultas desses módulos: a busca do banco de questões entrega as pendentes apenas a quem cadastra, edita ou audita questões; para os demais, só as auditadas. Na interface, a lista da Área do Professor pede só as auditadas, e as pendentes são tratadas na página de auditoria.

A aprovação pode ser feita uma a uma ou em bloco, com até 100 questões por pedido. Ela exige que a questão tenha gabarito e grava quem aprovou e quando; no bloco, cada questão é avaliada à parte, e as que não podem ser aprovadas ficam de fora sem impedir as demais. Cada aprovação também fica no registro de auditoria. Editar uma questão já aprovada, pela moderação, pelo banco ou pela carga, não a devolve à auditoria.

### Migrations

A estrutura do banco é controlada pelo **Alembic**. Cada alteração nos modelos gera uma migration versionada, aplicada automaticamente na implantação. Atualmente há catorze:

| Migration | Alteração |
|---|---|
| Schema inicial | Criação das tabelas da plataforma |
| Feature flags | Tabela de controle dos módulos |
| Tags e títulos | Tags nas propostas de redação e título nos textos de apoio |
| Denúncias e auditoria | Tabelas de denúncias de questões e de registro de auditoria |
| Datas sem fuso horário | Alinha as datas das duas tabelas anteriores ao padrão das demais |
| Divisão das permissões de conteúdo | Cria as quatro permissões de conteúdo e dá a cada usuário as equivalentes das que já tinha |
| Remoção das permissões antigas | Remove as duas permissões genéricas que foram divididas |
| Simulados institucionais | Separa o simulado institucional, visível a todos, do simulado de treino, visível só a quem o criou |
| Permissão de simulado institucional | Renomeia `create_mocktest` para `create_institutional_mocktest`, mantendo quem já a tinha |
| Respostas das tentativas | Tabela com a resposta dada em cada questão das tentativas de simulado |
| Importações de questões | Tabela das importações feitas pelo painel, com as opções, a situação e o relatório |
| Resolução das questões | Coluna opcional com a resolução de cada questão, mostrada nos simulados em "Por que essa alternativa?" |
| Auditoria das questões | Colunas que indicam se a questão foi aprovada na auditoria, quando e por quem, e a permissão `audit_question` |
| LGPD e registro de acessos | Colunas do aceite dos termos e das preferências de privacidade em `users`, tabela `access_logs` e autoria opcional nas propostas e correções de redação, para que a exclusão de uma conta não apague o trabalho de outras pessoas |

As duas migrations das permissões de conteúdo seguem o padrão **expandir e contrair**: a primeira só acrescenta, para que a versão anterior da API continue funcionando durante a implantação; a segunda, aplicada numa implantação seguinte, remove o que deixou de ser usado.

Em produção, a criação automática de tabelas fica **desligada de propósito**: com ela ativa, uma migration esquecida passaria despercebida, porque a tabela seria criada de qualquer forma. A integração contínua confere, num PostgreSQL real, que as migrations sobem e descem sem erro e que o resultado corresponde aos modelos.

---

## API

A API segue o padrão **REST**, com troca de dados em JSON, e está versionada sob o prefixo `/api/v1`. Ela expõe **80 rotas**, contando cada combinação de método e caminho:

| Grupo | Rotas | Cobre |
|---|---|---|
| `quiz` | 19 | Partidas e retomada das partidas em aberto, pergunta do dia, filtros de montagem, ranking, loja e histórico |
| `users` | 14 | Perfil do usuário, aceite dos termos, exportação dos dados e exclusão da conta, foto de perfil, lista de usuários e permissões |
| `mocktests` | 13 | Montagem, resolução e correção de simulados, revisão das tentativas, gabarito, histórico e estatísticas |
| `admin` | 12 | Painel de indicadores, moderação das denúncias, auditoria das questões, inclusive em bloco, importação de questões e consulta ao registro de auditoria |
| `essays` | 11 | Propostas, redações e correções |
| `question-bank` | 6 | Busca e filtros, cadastro e edição de questões, e denúncias |
| `features` | 3 | Consulta e alteração das feature flags |
| `auth` | 2 | Sessão do usuário |

A especificação completa, com todos os parâmetros e respostas, está em **[Referência da API](api.md)**.

!!! note "A documentação interativa da API não é pública em produção"
    O FastAPI gera automaticamente uma interface interativa da API, mas em produção ela está **fechada de propósito**: as rotas de documentação não são encaminhadas ao backend. A especificação publicada nesta documentação foi gerada a partir do código-fonte, sem expor o ambiente de produção.

---

## Qualidade e testes

| | Backend | Frontend |
|---|---|---|
| **Testes** | pytest, com cobertura mínima de **90%**, contando os ramos | Vitest, com cobertura mínima de **90%** em linhas, ramos, funções e instruções |
| **Análise estática** | Ruff (lint e formatação) | ESLint e verificação de tipos do TypeScript |
| **Complexidade** | Complexidade ciclomática máxima 9 por função | Complexidade cognitiva máxima 9 (plugin SonarJS) |
| **Mutação** | mutmut, nos módulos de regra de negócio | Stryker |

Os testes **de ponta a ponta**, com Playwright, percorrem as jornadas da plataforma num navegador real, com backend e frontend rodando juntos sobre PostgreSQL.

### Integração contínua

Os workflows ficam em `.github/workflows/`, na raiz do monorepo. Desde 25/11/2026, a integração contínua está reunida num único workflow, **CI — Qualidade, Testes e E2E**, que roda a cada pull request e a cada push na `main` que altere o backend ou o frontend. A primeira etapa identifica qual das duas aplicações mudou, e só as verificações dela são executadas:

| Etapa | Roda quando muda | Verifica |
|---|---|---|
| Qualidade do backend | Backend | Auditoria de segurança das dependências, lint, formatação, testes com cobertura e build |
| Backend no PostgreSQL | Backend | Migrations, aplicadas e desfeitas, e compatibilidade com PostgreSQL |
| Imagem do backend | Backend | Build da imagem Docker, depois da etapa de qualidade |
| Qualidade do frontend | Frontend | Auditoria de segurança das dependências, lint, testes com cobertura e build da aplicação |
| Imagem do frontend | Frontend | Build da imagem Docker, depois da etapa de qualidade |
| E2E — Playwright | Backend ou frontend | Jornadas de ponta a ponta sobre PostgreSQL |

Os **testes de mutação** ficam num workflow à parte, **Mutation Testing**: por serem lentos, rodam toda segunda-feira e sob demanda, fora dos pull requests.

### Validação antes do push

O repositório inclui um **hook de pre-push** que identifica quais aplicações foram alteradas e executa, só para elas, as mesmas verificações da integração contínua: no backend, lint, formatação e testes com a cobertura mínima; no frontend, lint, testes com a cobertura mínima e o build, que inclui a verificação de tipos. O push é bloqueado se alguma falhar.

O hook também avisa quando a branch está atrás da `main` — a integração contínua testa o código já juntado com ela — e quando os testes de migrations e de PostgreSQL foram pulados, porque dependem de um banco PostgreSQL que normalmente só existe na integração contínua.

O hook é ativado automaticamente quando se roda `npm install` no frontend. Quem trabalha só no backend precisa ativá-lo uma vez, com `git config core.hooksPath .githooks`.

---

## Implantação

A implantação é feita por um **workflow do GitHub Actions**, **CD — Deploy Homologação e Produção**, que trabalha com dois ambientes:

| Ambiente | Quando é atualizado | Para que serve |
|---|---|---|
| **Homologação** | Automaticamente, a cada push na `main`, ou sob demanda | Ver a versão nova funcionando antes de levá-la ao público. Roda em paralelo com a produção, com banco de dados e arquivos próprios, isolados dos de produção |
| **Produção** | Apenas sob demanda, por decisão da equipe | A plataforma usada pelo público, em `ifvest.com.br` |

Nos dois casos, é possível atualizar a plataforma inteira ou apenas o frontend ou o backend. A implantação em produção **só começa se todas as verificações da integração contínua passaram no mesmo commit**; se alguma estiver pendente ou tiver falhado, ela é bloqueada antes de qualquer alteração no servidor.

```mermaid
flowchart LR
    S["Sincroniza o código<br/>com a VPS"] --> B["Constrói as<br/>imagens"]
    B --> D["Garante o banco<br/>disponível"]
    D --> M["Aplica as<br/>migrations"]
    M --> U["Sobe os<br/>containers"]
    U --> V["Verifica as rotas<br/>principais"]
```

A ordem é deliberada: **as migrations são aplicadas antes da nova versão subir**. Se uma migration falhar, a implantação é interrompida e a versão anterior continua no ar — a plataforma nunca fica rodando código novo contra um banco desatualizado.

Ao final, o workflow confere se a plataforma responde: na homologação, a API e o frontend; na produção, a página inicial, a verificação de disponibilidade e a consulta de feature flags, marcando a implantação como falha caso alguma não responda com sucesso.

A **verificação de disponibilidade** (`/health`) informa, além da situação e da versão da aplicação, o **commit** que está no ar. Assim, é possível confirmar em cada ambiente qual versão do código está rodando.

⬜ *Confirmar com a equipe de infraestrutura (Eixo 4) se a homologação já está no ar: o código de `d1b08df` a configura, mas esta documentação não verificou o ambiente em funcionamento.*

---

## Operação e segurança

| Aspecto | Configuração |
|---|---|
| **Backup** | Cópia completa do banco diariamente às 3h, com retenção de 14 dias e procedimento de restauração documentado |
| **Firewall** | Apenas as portas 22 (SSH), 80 e 443 aceitam conexões |
| **Acesso ao servidor** | Somente por chave SSH, com bloqueio automático por uma hora após cinco tentativas falhas em dez minutos |
| **Cabeçalhos HTTP** | HSTS, bloqueio de incorporação em outros sites, proteção contra interpretação indevida de conteúdo, política de referência restrita e ocultação da identificação do servidor |
| **Credenciais** | Arquivos de configuração e credenciais do Firebase existem apenas no servidor e nunca são sincronizados pela implantação |
| **Logs** | Rotação automática dos logs dos containers e do acesso ao Caddy |

---

## Fontes desta página

| Conteúdo | Fonte | Data |
|---|---|---|
| Stack, organização e dependências | Código-fonte do `ifvest-monorepo` (`requirements.txt`, `package.json`, estrutura de `src/`) | set/2026, revisto em out/2026 |
| Topologia, roteamento, segurança e backup | Configuração de produção (`deploy/docker-compose.prod.yml`, `deploy/Caddyfile`, `deploy/README.md`) | set/2026, revisto em nov/2026 |
| Autenticação e permissões | `src/core/security.py`, `firebase.py`, `permissions.py` e `permission_catalog.py`; `ifvest-frontend/src/core/auth/` | set/2026, revisto em nov/2026 |
| Registro de acessos e aceite dos termos | Migration `e4f5a6b7c8d9`; `src/api/v1/auth.py`, `src/services/access_log_service.py` e `user_lgpd_service.py` (commit `e4d7eef`, de 18/11/2026); Política de Privacidade da plataforma (`/privacidade`) | nov/2026 |
| Feature flags | `src/services/feature_flags_service.py`, `src/core/feature_guard.py`, `src/config.py` e `ifvest-frontend/src/core/features/` | set/2026, revisto em out/2026 |
| Estado das flags em produção | Consulta pública `GET /api/v1/features` em `ifvest.com.br`, feita pelo responsável pela documentação | 18/11/2026 |
| Modelo de dados e migrations | Metadados dos modelos SQLAlchemy e migrations do Alembic, lidos diretamente do código | nov/2026 |
| Carga do banco de questões | `docs/atualizar-questoes-na-vps.md` e `docs/importar-questoes-pelo-painel.md` | out/2026 |
| Auditoria das questões | Migration `d3e4f5a6b7c8`; `src/services/question_audit_service.py`, `question_bank_service.py`, `quiz_filters.py` e `src/api/v1/question_bank.py` e `admin.py`; página `/auditoria` do frontend (commit `b0a5e5f`, de 17/11/2026) | nov/2026 |
| API | Especificação OpenAPI gerada a partir do código-fonte | nov/2026 |
| Qualidade e integração contínua | `.github/workflows/ci-qualidade-e-testes.yml` e `mutation.yml` (commit `d1b08df`, de 25/11/2026), `.githooks/pre-push` e `docs/quality-gates-2026-09-27.md` | set/2026, revisto em nov/2026 |
| Implantação e homologação | Workflow `.github/workflows/cd-deploy-homolog-e-producao.yml`, `deploy/docker-compose.homolog.yml` e `ifvest-backend/src/main.py` (commit `d1b08df`, de 25/11/2026) | set/2026, revisto em nov/2026 |

!!! note "Divergência na documentação de implantação"
    A documentação de implantação do repositório registra, entre seus pontos em aberto, a ausência de migrations — mas o próprio repositório já contém as migrations do Alembic, e a seção anterior do mesmo documento descreve seu funcionamento. Menciona ainda um script de implantação que não está no repositório, substituído pelo workflow do GitHub Actions. Esta página adota o estado verificado no código.
