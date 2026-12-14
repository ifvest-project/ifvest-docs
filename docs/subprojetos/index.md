# Subprojetos do IFVest

Esta seção detalha os subprojetos vinculados ao IFVest no ciclo de 2026 do projeto de extensão, confirmados como atuais em outubro de 2026.

A maior parte deles atua sobre a própria plataforma e está organizada em **quatro eixos de desenvolvimento**, que refletem as principais frentes de trabalho e as equipes envolvidas. Há ainda subprojetos que, em vez de evoluir a plataforma, **geraram produtos de software próprios** — estes possuem página individual, por exigirem descrição de sistema e arquitetura próprias.

## Produtos gerados por subprojetos

| Produto | Descrição | Situação |
|---|---|---|
| [IFVest Reader](ifvest-reader.md) | Aplicativo leitor de PDF voltado ao estudo, com anotações, categorias e leitura em voz alta | Em desenvolvimento — versão 0.1.0 |

---

## Eixo 1: Interface e Modernização (Frontend)

Este eixo foca na experiência do usuário, no design da interface e na modernização da arquitetura frontend da plataforma, com a migração para tecnologias mais recentes e a implementação de uma nova identidade visual.

### Projetos Principais:

*   **Refatoração para React e Redesign da Interface:** Liderado por Isabella e Maria Luiza.
    *   **Objetivo:** Atualizar a identidade visual do IFVest, refatorar o frontend para React e aprimorar a experiência do usuário, com foco em componentização e responsividade.
    *   **Destaques:** Desenvolvimento de nova identidade visual no Figma, criação de componentes reutilizáveis, integração com Google Authentication e redesenho de módulos como autenticação, perfil do usuário e revisão de conteúdo.

*   **Continuidade e Aprimoramento do Módulo Quiz:** Liderado por Helena.
    *   **Objetivo:** Dar continuidade ao IFQuiz na nova plataforma, revendo os requisitos e as telas do módulo.
    *   **Destaques:** Levantamento dos requisitos funcionais e não-funcionais do IFQuiz, telas do módulo no Figma, definição dos filtros de questões com as equipes do banco de questões e início da documentação da API no Swagger.

---

## Eixo 2: Qualidade, Testes e Acessibilidade

Este eixo é dedicado a garantir a qualidade do software, a robustez dos sistemas através de testes abrangentes e a acessibilidade da plataforma para todos os usuários, seguindo as melhores práticas e normas técnicas.

### Projetos Principais:

*   **Testes Não-Funcionais:** Liderado por Caio Polidoro.
    *   **Objetivo:** Avaliar e garantir o desempenho, capacidade e confiabilidade da plataforma através de testes não-funcionais.
    *   **Destaques:** Utilização de ferramentas como Jest (testes de unidade), Selenium (testes funcionais) e JMeter (testes de desempenho) para medir métricas críticas do sistema.

*   **Testes Funcionais e Mutantes:** Liderado por Vinicius Akio Hayashi e Caio.
    *   **Objetivo:** Assegurar a correção das funcionalidades do sistema e a eficácia dos testes através de testes funcionais e de mutação.
    *   **Destaques:** Criação de fluxogramas de testes, implementação de testes unitários e exploração de testes mutantes com ferramentas como Stryker para aumentar a cobertura e a qualidade dos testes.

*   **Implementação de Melhorias de Acessibilidade:** Liderado por Rafaela.
    *   **Objetivo:** Tornar a plataforma IFVest acessível a todos os usuários, independentemente de suas capacidades, seguindo normas e diretrizes de acessibilidade.
    *   **Destaques:** Estudo de normas de acessibilidade, benchmark de ferramentas e aplicação de ESLint e Axe Core para identificar e corrigir problemas de acessibilidade na interface.

*   **Avaliação da Experiência do Usuário:** Liderado por Gabriel Ribeiro.
    *   **Objetivo:** Sistematizar a coleta de informações para avaliar a experiência do usuário, quanto à usabilidade e à acessibilidade, e apoiar os testes de banco de dados.
    *   **Destaques:** Estudo de técnicas e normas para questionários de experiência do usuário, benchmarking de padrões de questionários e elaboração de um roteiro de testes.

---

## Eixo 3: Inteligência Artificial e Recomendação

Este eixo explora a aplicação de inteligência artificial para personalizar a experiência do usuário, otimizar a entrega de conteúdo e automatizar processos pedagógicos, como a correção de redações e sistemas de recomendação.

### Projetos Principais:

*   **Revisão Sistemática da Literatura sobre IA aplicada à Educação:** Liderado por Isabelle Moura.
    *   **Objetivo:** Realizar uma pesquisa aprofundada sobre o uso de IA na educação para fundamentar futuras implementações na plataforma IFVest.
    *   **Destaques:** Metodologia baseada em PRISMA e análise bibliométrica com Bibliometrix, com foco em personalização, acessibilidade e eficácia pedagógica.

*   **Sistemas de Recomendação aplicados à IFVest:** Liderado por João Pedro Veríssimo.
    *   **Objetivo:** Desenvolver e integrar sistemas de recomendação para oferecer conteúdo e atividades personalizadas aos estudantes.
    *   **Destaques:** Análise de dados de uso para sugerir simulados, materiais de revisão e flashcards relevantes para o perfil de cada aluno.

*   **Aplicação de Redes Neurais para Correção Automatizada de Redações:** Liderado por Arthur e Douglas (com Guilherme no desenvolvimento do módulo).
    *   **Objetivo:** Implementar um módulo de correção automática de redações utilizando redes neurais e processamento de linguagem natural.
    *   **Destaques:** Levantamento de funcionalidades por perfil, desenho de telas, validação com especialistas, modelagem de dados e exploração de OCR para redações manuscritas.

---

## Eixo 4: Infraestrutura, APIs e Segurança

Este eixo garante a robustez, a segurança e a conformidade legal da infraestrutura da plataforma, além de desenvolver APIs para integração com serviços externos e aprimorar a gestão de dados.

### Projetos Principais:

*   **Adequação do Cadastro da IFVest à LGPD:** Liderado por Wilker.
    *   **Objetivo:** Garantir a conformidade do sistema de cadastro do IFVest com a Lei Geral de Proteção de Dados (LGPD).
    *   **Destaques:** Reestruturação do banco de dados do cadastro com Firebase e formalização de bases legais para tratamento de dados. No IFVest V3, o Firebase é usado só na autenticação (ver [Eixo 4](infra-e-seguranca.md#adequacao-do-cadastro-da-ifvest-a-lgpd)).

*   **Criação de Tags para Integração com API do ENEM e Estruturação do Banco de Dados das Questões:** Liderado por Victor.
    *   **Objetivo:** Criar tags para a integração com a API do ENEM e estruturar o banco de dados das questões, para suportar a categorização e a busca.
    *   **Destaques:** Criação de tags para questões, estudo de APIs externas, definição do contrato de dados em JSON com as equipes de extração de provas e modelagem de um banco de questões escalável em PostgreSQL.

*   **API para Extração de Questões da Unicamp:** Liderado por Henrique Mosson Zaianz.
    *   **Objetivo:** Extrair as questões das provas da Unicamp, em PDF, e estruturá-las em JSON para alimentar o banco de questões.
    *   **Destaques:** Extração de texto e figuras com bibliotecas de leitura de PDF e OCR, formato e tipagem dos dados documentados com Pydantic, validação dos dados extraídos e testes com provas da FUVEST. A estrutura do JSON foi repassada à extração de outros vestibulares.

*   **API para Extração de Questões de Outros Vestibulares:** Liderado por Thales Vialta da Silva Cardoso.
    *   **Objetivo:** Estender a extração de questões a outros vestibulares, como a FUVEST, no mesmo formato de dados.
    *   **Destaques:** Início da extração dos dados das provas, levantamento de algoritmos de OCR e testes com bibliotecas de extração em Python. O tratamento das alternativas em imagem está em andamento.

*   **Reestruturação da Plataforma:** Liderado por Jorge.
    *   **Objetivo:** Coordenar a refatoração que deu origem ao IFVest V3, com o backend e o banco de dados reescritos em Python.
    *   **Destaques:** Definição, com as equipes, do Python com FastAPI como padrão do backend, infraestrutura inicial de integração contínua, com Docker e verificações de qualidade, e organização das tarefas com ferramentas de gerenciamento de projetos.
