# Painel SEI

O Painel SEI é um complemento/extensão de navegador projetado para incrementar a experiência de um usuário do Sistema Eletrônico de Informações (SEI). Ele fornece um painel lateral inteligente que extrai e exibe dados contextuais da página SEI que estiver ativa, oferecendo visões “Num Relance”, dados gerencial e resumos dos processos. Com o uso de IA, o painel transforma longos históricos de trâmites em relatórios e resumos concisos, permitindo que os usuários compreendam o estado e o conteúdo de um ou múltiplos processos.

## 🎯 Visão Geral e Objetivos

### Elevator Pitch

O **Painel SEI** é um complemento/extensão de navegador projetado para incrementar a experiência de um usuário do Sistema Eletrônico de Informações (SEI)  fornecendo um painel lateral inteligente que extrai e exibe dados contextuais da página SEI que estiver ativa, oferecendo visões “Num Relance”, dados gerencial e resumos dos processos. Com o uso de IA, o painel transforma longos históricos de trâmites em relatórios e resumos concisos, permitindo que os usuários compreendam o estado e o conteúdo de um ou múltiplos processos.

### O Problema a ser Resolvido

A interface padrão do SEI, embora funcional, é distribuída em múltiplas telas e carece de uma visão consolidada. Usuários frequentemente gastam um tempo considerável navegando entre a caixa de entrada, a visão de processos e os documentos internos para entender o panorama geral de suas tarefas. Atividades como verificar o status de múltiplos processos, identificar pendências ou obter um resumo rápido de um processo longo são manuais e ineficientes.

### A Solução Proposta

O Painel SEI atua como um "copiloto" inteligente, fornecendo as informações certas no momento certo através de um painel lateral sempre acessível, c**entralizando a informação, sincronizando com o contexto, automatizando a extração de dados e acelerarando a compreensão dos processos com uso de IA**

### Público-Alvo

Gestores e Fiscais de Contrato, Equipes administrativas e Servidores públicos em geral  que utilizam o SEI.

### Objetivos Principais

- **Reduzir o tempo de navegação:** Diminuir o número de cliques necessários para acessar informações que se deseja para um processo.
- **Aumentar a produtividade:** Fornecer uma visão "at-a-glance" fornecendo informações essenciais rapidamente e de forma facilmente compreensível
- **Melhorar a tomada de decisão:** Oferecer resumos e relatórios inteligentes que facilitam a compreensão rápida do contexto e das pendências de um processo.
- **Reduzir a carga cognitiva:** Simplificar a interface complexa do SEI em um painel claro e objetivo.
- **Conversar com o Contexto**: oferecer um chat de IA com o contexto carregado

## 📋 Product Requirements Document (PRD)

## **Requisitos Funcionais**

### 01. Detecção e Gerenciamento de Sites SEI

- O sistema deve ser capaz de identificar se a aba ativa do navegador é um site SEI válido, verificando o título da página e a existência de elementos HTML específicos (ex: divInfraBarraSistema).
- O sistema deve armazenar localmente uma lista de todas as URLs de sites SEI já visitados pelo usuário.
- Quando o nome de um órgão for obtido após o login, ele deve ser associado à URL correspondente e exibido na lista (ex: "CONSELHO DA JUSTIÇA FEDERAL"). Caso contrário, apenas a URL deve ser exibida.
- O painel deve fornecer um menu dropdown (combobox) permitindo ao usuário selecionar um dos sites SEI armazenados, fazendo com que a aba atual navegue para a URL selecionada.

### 02. Sincronização de Contexto do Painel Lateral

- **Estado Inicial:** Se nenhum site SEI foi detectado ainda, o painel deve exibir uma mensagem instrutiva para o usuário navegar até um site SEI.   
- **Estado de Seleção:** Se sites SEI já foram detectados, mas a aba atual não é um deles, o painel deve exibir o seletor de sites SEI.
- **Estado de Login:** Se a aba atual está na página de login de um site SEI, o painel deve exibir o nome/URL do órgão e uma mensagem solicitando que o usuário se autentique.
- **Estado Autenticado (Dashboard):** Se a aba atual está em um site SEI e o usuário está autenticado, o painel deve exibir o dashboard de processos.
- **Estado de Processo Aberto:** Se a aba atual está na página de visualização de um processo específico, o painel deve exibir a visão detalhada do processo.

### 03. Dashboard de Processos

- Aparece quando a pagina do SEI estiver logado, mas não estiver com nenhum processo aberto.
- O painel deve extrair e exibir as informações do usuário logado: Nome do Órgão, Setor atual e Nome do Usuário.
- O painel deve exibir duas listas distintas de processos:
    1. Processos Abertos na Unidade.
    2. Processos Fechados com Acompanhamento Especial.
- Exibir um campo texto para iniciar uma conversa com a IA
- O número de cada processo na lista deve ser um link que, ao ser clicado, navega a aba principal do navegador para a página daquele processo.

### 04. Visão Detalhada do Processo

- Quando o usuário estiver na página de um processo, o painel deve exibir o número do processo em destaque.
- O painel deve listar todos os documentos da árvore do processo, mantendo a mesma ordem de exibição do SEI.
- Para cada documento, devem ser exibidas as seguintes informações: Nome do documento, ID SEI, Sigla do setor criador, e Volume.
- **Interatividade da Lista de Documentos:**
    - O ID SEI deve ser um link que abre o documento em uma nova aba.
    - Ao passar o mouse sobre um documento, um tooltip deve exibir metadados adicionais: Data de criação, Usuário criador, etc.
    - Um menu de contexto (clique direito) deve oferecer as opções: Selecionar (na página principal), Abrir, Copiar Texto Limpo, Download Markdown, Download Raw.

### 05. Funcionalidades de IA

- **Resumo Curto do Processo:** O sistema deve ser capaz de gerar uma frase de aproximadamente 20 palavras que resuma do que se trata o processo.
- **Relatório de Situação:** O sistema deve gerar um relatório conciso e objetivo contendo:
    - O objetivo central do processo.
    - Um resumo do trâmite.
    - O estado atual.
    - Pendências identificadas.
- Exibir um campo texto para iniciar uma conversa com a IA


## Regras de Negócio e Requisitos Não-Funcionais

- **Caching e Sincronização Assíncrona:**
    - Todas as informações extraídas (lista de processos, detalhes de documentos) devem ser salvas em um storage local do navegador para rápido carregamento da interface.
    - A atualização desses dados deve ocorrer de forma assíncrona, em segundo plano, para não travar a experiência do usuário.
    - Deve haver um ícone de "sincronizando" visível nas seções do painel enquanto a extração de dados estiver em andamento.
    - Por padrão, a sincronização automática de dados da pagina principal, deve ocorrer em um intervalo de tempo pré-definido (ex: a cada 5 minutos) para evitar sobrecarga.
- **Persistência de Dados:** O estado da aplicação, incluindo a lista de sites SEI visitados e os dados em cache, deve ser persistido localmente no navegador.

## 🎨 Design System & Mockups

### **1. Princípios de Design**

- **Clareza:** A interface deve ser livre de distrações, priorizando a informação mais relevante para o contexto do usuário.
- **Consistência:** A aparência deve ser consistente em todas as as telas e estados da extensão, e também deve ser consistente com a página original do SEI, devendo parecer uma extensão natural e moderna do SEI, não um sistema completamente estranho. A paleta de cores e a tipografia devem ser profissionais e sóbrias.
- **Eficiência:** O design deve otimizar o fluxo de trabalho, garantindo que as ações mais comuns para um contexto específico sejam rápidos e acessíveis.
- **Integração Nativa:** Embora seja uma ferramenta externa, o design deve parecer uma extensão natural e moderna do SEI, não um sistema completamente estranho. A paleta de cores e a tipografia devem ser profissionais e sóbrias.

### **Paleta de Cores**

A Paleta original do SEI:

**#ffffff**
**#91bb25**
**#0494c7**
**#155f9b**
**#001a23**

<img width="1080" height="1080" alt="image" src="https://github.com/user-attachments/assets/ef3e0cee-0753-48e2-9225-e114817a3680" />
