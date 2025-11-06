# Arquitetura e Decisões Técnicas (O Como)

## ⚙️ Arquitetura do Sistema

```mermaid
flowchart TD
    subgraph "Browser Tab"
        A[Página SEI]
    end

    subgraph "Extensão Painel SEI"
        B(Content Script)
        C(Background Script - Orquestrador)
        D(Side Panel - UI)
        E(chrome.storage.local)
        G[IndexedDB - Arquivos]


        H(AiManager)
        DOC(DocManager)
        M(PromptManager)
    end
    
    E@{ shape: cyl}
    G@{ shape: cyl}


    A -- Interage com/Lê o DOM --> B
    B -- Envia Dados/Eventos --> C
    D -- Envia Ações do Usuário --> C

    C -- Salva/Lê Configurações/Metadados --> E    
    
    C -- Atualiza Estado/Dados --> D
    C -- Solicita Processamento de IA --> H
    C -- Solicita Processamento de Documento --> DOC    
    C -- Solicita Construção de Prompt --> M
    
    DOC -- Salva/Lê Arq PDF (Blobs) --> G
```

```mermaid
flowchart TD
    subgraph "Background Script"


        H(AiManager)
        I{IAiService - Interface}
        K[GeminiService]
        L[ManualWebService]
    end
    
   
    H -- Usa --> I
    I -- Implementado por --> K
    I -- Implementado por --> L


    K -- Comunica com --> N[API Gemini]
    L -- Abre Página para Interação --> O[Página Web da IA]
```

### **Descrição dos Componentes**

#### **1. Content Script (content.js)**

- **Responsabilidade:** único componente que tem acesso direto ao DOM da página SEI. Atua como os "olhos e ouvidos" da extensão. Realiza a **detecção de contexto, extração de dados (Scraping)** e **injeção de comandos.**
- **Comunicação:** exclusivamente com o Background Script através do chrome.runtime.sendMessage

#### **2. Background Script (background.js / Service Worker)**

- **Responsabilidade:** opera em segundo plano, independentemente de qualquer aba específica, orquestrando toda a lógica de negócio. Realiza a **Coordenação entre os componentes, gerenciamento de estado, lógica de negócio e comunicação externa.**
- **Comunicação:** Utiliza a API chrome.runtime.onMessage.addListener para ouvir eventos e chrome.runtime.sendMessage para enviar atualizações ao Side Panel. Interage diretamente com a Storage API (chrome.storage).

##### **2.1. AiManager**

- **Responsabilidade:** **Strategy**, abstraindo a complexidade de qual provedor de IA está sendo usado. Sua principal função é ler a configuração do usuário (qual IA foi selecionada, chaves de API) armazenada no chrome.storage.local e instanciar o serviço correspondente que implementa a interface IAiService.
- **Comunicação:** É invocado pelo orquestrador do Background Script quando uma tarefa de processamento de linguagem é necessária. Ele lê as configurações do chrome.storage.local e delega a execução para um dos serviços concretos (ex: GeminiService).

###### **2.1.1 IAiService**

- **Responsabilidade:** interface que todos os serviços de IA devem seguir.
- **Comunicação:** Não se comunica diretamente, mas serve como um blueprint para as classes de serviço (GeminiService, ManualWebService, etc.).

##### **2.2. PromptManager**

- **Responsabilidade:** desacopla a lógica de construção de prompts do resto do código. Ele centraliza todos os templates de prompts, permitindo que sejam facilmente editados, versionados e até mesmo personalizados pelo usuário no futuro, sem a necessidade de alterar o código-fonte da aplicação.
- **Comunicação:** É utilizado pelo orquestrador do Background Script para preparar a instrução que será enviada ao AiManager. Ele não possui estado nem se comunica com APIs externas ou com o storage; sua função é puramente de transformação de dados.

##### **2.3. DocManager**

- **Responsabilidade:** Gerencia o ciclo de vida de um documento, desde a sua **obtenção no SEI** até o **armazenamento e processamento local**. Ele atua como a autoridade central para qualquer operação relacionada a arquivos: **Busca e Download, Gerenciamento de Cache, Processamento e Extração**
- **Comunicação:**
    - **Interna:** É invocado pelo orquestrador do Background Script com solicitações de alto nível (ex: "me dê o texto do documento X"). Ele, por sua vez, interage diretamente com a API do IndexedDB para operações de cache.
    - **Com o Content Script:** Quando um documento precisa ser baixado do SEI, o DocManager envia uma mensagem ao Content Script ativo na aba do SEI, instruindo-o a buscar o arquivo e retornar os dados. Ele então recebe o Blob do arquivo como resposta para processamento e armazenamento.

#### **3. Side Panel (sidepanel.html, sidepanel.js)**

- **Responsabilidade:** é a "face" da extensão, ou seja, toda a interface gráfica com a qual o usuário interage. Realiza r**enderização da UI e interações com usuário.**
- **Comunicação:** envia mensagens ao Background Script para notificar sobre as ações do usuário. O Side Panel não contém lógica de negócio complexa; ele apenas reflete o estado gerenciado pelo Background Script e delega as ações a ele.
- **Tecnologia:** construído com HTML, CSS e **React**

#### **4. Storage (chrome.storage.local)**

- **Responsabilidade:** **Persistência de Dados** e **Acesso Rápido** a forncendo cache enquanto uma nova sincronização ocorre em segundo plano.
- **Tecnologia:** usa **chrome.storage.local** em vez de localStorage porque é assíncrono, é otimizado para extensões e está disponível no Background Script (Service Worker), o que é um requisito para as versões mais recentes do Chrome (Manifest V3).

#### **5. Cache de Documentos (IndexedDB)**

- **Responsabilidade:** Servir como um cache robusto e de alta capacidade para arquivos binários (PDFs) extraídos do SEI. Realiza a**rmazenamentos de arquivos** possibilitando cache.
- **Tecnologia:**  usado o **IndexedDB** porque foi projetado para armazenar grandes quantidades de dados, superando em muito os limites do chrome.storage e a**rmazenamento de binários.**

## **💾 Modelo de Dados e Storage**

### **1. chrome.storage.local - Metadados e Estado da Aplicação**

Este armazenamento é usado para dados leves, no formato JSON, que precisam ser acessados rapidamente pelo Background Script para controlar a lógica da extensão e renderizar a interface no Side Panel.

```json
{
  "seiSites": [
    {
      "url": "[[url do site SEI. ex: https://sei.cjf.jus.br]]",
      "name": "[[nome do orgão. ex: CONSELHO DA JUSTIÇA FEDERAL]]"
    }
  ],
  "cache": {
    "[[url do site SEI]]": {
      "[[usuário. ex: Ricardo Bernardes (ricardo.santos)]]": {
        "[[sigla do setor. ex: SESINF]]": {    
          "dashboard": {
            "...": "...",
            "openProcess": ["[[número do processo]]", ...]
            "lastSync": "2025-11-05T14:30:00.000Z"
          },
		      "process": [
		          "[[processNumber do processo]]": {
		            "url": "[[url do processo]]",
                "documents": ["[[seiId do documento]]"]
		            "lastSync": "2025-11-05T14:30:00.000Z"
		          }
		        ],		        
		      ],
		      "documents": [
	          "[[seiId do documento]]": {
                "processNumber": "[[número do processo]]"
                "pdfKey": "[[número da chave do documento no IndexedDB]]"
	              "...": "...",
	              "lastSync": "2025-11-05T14:30:00.000Z"
	          }
		      ]
        }
      }
    }
  }
}
```

### **2. IndexedDB - Cache de Arquivos PDF**

O IndexedDB é usado exclusivamente para armazenar os arquivos de documentos.

- **Nome do Banco de Dados:** PainelSEIDB
- **Nome do Object Store:** pdfCache
- **Chave (Key):** Um identificador único para o documento. Para evitar colisões entre diferentes sistemas SEI, a chave será uma concatenação: "`url do site SEI`|`seiId do processo`|`seiId do documento`".
- **Valor (Value):** Um objeto contendo o arquivo e metadados relevantes.

```json
{
  "raw": Blob,
  "siteUrl": "https://sei.cjf.jus.br/sei/",
  "seiId": "9876543",
  "processNumber": "12345.67890/2023-11",  
  "plain": "",
  "fetchedAt": "2025-11-05T14:40:00.000Z"
}
```

## 🛠️ Stack de Tecnologia

Esta seção descreve as principais tecnologias e ferramentas escolhidas para o desenvolvimento, construção e empacotamento da extensão "Painel SEI".

**1. Ambiente de Execução e Linguagem**: Node.js (LTS): O projeto utiliza a versão de Suporte de Longo Prazo (LTS) mais recente do Node.js. Ele serve como o ambiente de execução para todas as ferramentas de desenvolvimento, incluindo o gerenciador de pacotes e o sistema de build.

**2. Interface do Usuário (UI)**: React: A interface do Side Panel é construída com React. A escolha se baseia na sua arquitetura baseada em componentes, que permite criar uma UI modular, reutilizável e de fácil manutenção. O uso de Hooks simplifica o gerenciamento de estado e a lógica dos componentes, resultando em um código mais limpo e declarativo.

**3. Processo de Build**: Vite: Para transformar o código React (JSX/TSX) em arquivos estáticos (JavaScript, CSS) que o navegador entende, utilizamos o Vite.

## 🧪 Estratégia de Testes

Para garantir a qualidade, a estabilidade e prevenir regressões, o projeto "Painel SEI" adota uma estratégia de testes em múltiplas camadas. Cada camada foca em uma parte específica do sistema, usando as ferramentas mais adequadas para cada cenário.
A base do nosso ferramental de testes será o Vitest, um executor de testes moderno e extremamente rápido que se integra perfeitamente com o Vite, nosso sistema de build.

**1. Testes Unitários**: Verificar a menor parte "testável" do código de forma isolada. Ferramentas: Vitest

**2. Testes de Integração / Componentes**: Garantir que diferentes unidades do código funcionem corretamente em conjunto. Para a UI, isso significa testar componentes React e suas interações. Para a lógica de fundo, significa testar a comunicação entre os diferentes managers. O que testar: Componentes React (Side Panel): Verificar se os componentes renderizam corretamente com base nas props recebidas, se os eventos de clique funcionam e se a comunicação com o Background Script (via mocks) é disparada corretamente. Comunicação entre Módulos: Testar a colaboração entre o orquestrador do Background Script e os managers (AiManager, DocManager). Por exemplo, verificar se ao receber um evento "processar documento", o orquestrador invoca o DocManager e o AiManager na ordem correta. Ferramentas: Vitest: Como executor principal. React Testing Library (RTL): Para testar os componentes React da perspectiva do usuário, interagindo com eles como um usuário faria. Mocks: Usaremos o vi.mock do Vitest para simular as APIs do Chrome (chrome.storage, chrome.runtime.sendMessage) durante os testes, isolando a lógica da aplicação do ambiente real da extensão.

**3. Testes End-to-End (E2E)**: Simular a jornada completa de um usuário real no navegador. É a camada final de validação, que testa a extensão em um ambiente o mais próximo possível do de produção. Ferramentas: Playwright: Um framework moderno para automação de navegador que possui excelente suporte para testar extensões do Chrome. Ele nos permite controlar o navegador, interagir com a UI da extensão e verificar o resultado final de forma automatizada.

