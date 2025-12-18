# Visão Geral

O projeto TaskBoost é um assistente virtual desenvolvido em Python que utiliza a abordagem **RAG (Retrieval-Augmented Generation)** para responder perguntas com base em documentos internos da empresa.
Para viabilizar essa arquitetura, foram escolhidos pacotes que atendem aos seguintes requisitos:

* Interface web interativa e simples
* Integração com modelos de linguagem (LLMs)
* Processamento e indexação de documentos
* Busca semântica eficiente
* Gerenciamento de estado e desempenho
* Organização e segurança de configurações sensíveis

Cada biblioteca foi selecionada para cumprir um papel específico dentro dessa arquitetura.

---

## Streamlit

### Por que foi escolhido?

O Streamlit foi escolhido por permitir a criação rápida de aplicações web interativas usando apenas Python, sem a necessidade de frameworks frontend como React ou Vue., além de ser fácil domínio.

### Como é utilizado no projeto?

* Criação da interface do chat
* Gerenciamento do histórico de conversa
* Controle de estado da aplicação (tema claro/escuro, histórico, cache)
* Customização visual com CSS
* Criação da sidebar com informações institucionais

### Benefícios para o projeto

* Reduz drasticamente o tempo de desenvolvimento
* Facilita testes e iterações rápidas
* Ideal para aplicações de IA e protótipos funcionais
* Integração nativa com estados e cache

---

## python-dotenv (dotenv)

### Por que foi escolhido?

O python-dotenv permite carregar variáveis de ambiente a partir de um arquivo `.env`, evitando que informações sensíveis fiquem visíveis no código.

### Como é utilizado no projeto?

* Carregamento da chave da API da OpenAI
* Separação entre código e configurações sensíveis

### Benefícios para o projeto

* Aumenta a segurança
* Facilita o versionamento do código
* Permite ambientes diferentes (desenvolvimento, produção)

---

## warnings (biblioteca padrão)

### Por que foi escolhida?

Utilizada para suprimir warnings desnecessários durante a execução da aplicação.

### Como é utilizada no projeto?

* Ignora alertas que não impactam diretamente a execução
* Mantém o log e a interface mais limpos

---

## LangChain

O LangChain é o núcleo da arquitetura RAG do projeto e é utilizado através de múltiplos módulos especializados.

---

### langchain_community.document_loaders (PyPDFDirectoryLoader)

#### Por que foi escolhido?

Permite carregar automaticamente múltiplos arquivos PDF de um diretório e transformá-los em documentos processáveis.

#### Como é utilizado no projeto?

* Leitura de documentos internos da empresa
* Conversão de PDFs em objetos de texto estruturados
* Base para criação dos embeddings

#### Benefícios

* Automatiza a ingestão de documentos
* Facilita a escalabilidade (novos PDFs podem ser adicionados sem alterar o código)

---

### langchain_community.embeddings (OpenAIEmbeddings)

#### Por que foi escolhido?

Utiliza modelos de embeddings da OpenAI, reconhecidos por sua alta qualidade em tarefas de busca semântica.

#### Como é utilizado no projeto?

* Conversão de textos dos documentos em vetores numéricos
* Conversão das perguntas do usuário em vetores comparáveis

#### Benefícios

* Permite busca por significado, não apenas palavras-chave
* Fundamental para o funcionamento do RAG

---

### langchain_community.vectorstores (Chroma)

#### Por que foi escolhido?

O Chroma é um banco vetorial leve, rápido e com suporte à persistência local.

#### Como é utilizado no projeto?

* Armazena os embeddings dos documentos
* Realiza buscas de similaridade semântica
* Persiste os dados em disco para evitar reprocessamento

#### Benefícios

* Melhora significativamente a performance
* Evita custo e tempo de reindexação
* Ideal para projetos pequenos e médios

---

### langchain_community.llms (OpenAI)

#### Por que foi escolhido?

Permite integração direta com os modelos de linguagem da OpenAI dentro do ecossistema LangChain.

#### Como é utilizado no projeto?

* Geração das respostas finais do assistente
* Recebe contexto dos documentos recuperados
* Controla parâmetros como temperatura

#### Benefícios

* Interface padronizada
* Fácil troca de modelo no futuro
* Integração direta com chains e prompts

---

### langchain.chains.question_answering (load_qa_chain)

#### Por que foi escolhido?

Facilita a criação de um fluxo de perguntas e respostas baseado em documentos recuperados.

#### Como é utilizado no projeto?

* Combina documentos relevantes com a pergunta do usuário
* Envia tudo para o modelo de linguagem
* Retorna uma resposta contextualizada

#### Benefícios

* Implementa o padrão RAG de forma simples
* Mantém a lógica clara e organizada

---

### langchain.prompts (PromptTemplate)

#### Por que foi escolhido?

Permite criar prompts estruturados, reutilizáveis e parametrizáveis.

#### Como é utilizado no projeto?

* Define a personalidade do assistente
* Controla tom, regras e limitações
* Injeta contexto e pergunta dinamicamente

#### Benefícios

* Padroniza respostas
* Facilita manutenção e ajustes de comportamento
* Evita respostas fora do escopo dos documentos

---

## ChromaDB (persistência local)

### Por que foi escolhido?

A persistência local do Chroma permite armazenar o índice vetorial em disco.

### Como é utilizada no projeto

* Reutiliza embeddings já processados
* Carrega automaticamente o índice ao iniciar a aplicação

### Benefícios

* Redução de custos com API
* Inicialização mais rápida
* Melhor experiência do usuário

---

## Integração entre os Pacotes

O fluxo de integração funciona da seguinte forma:

1. Streamlit recebe a pergunta do usuário
2. A pergunta é transformada em embedding pela OpenAIEmbeddings
3. O Chroma realiza a busca semântica nos documentos
4. Os documentos mais relevantes são enviados ao LangChain
5. O PromptTemplate organiza o contexto e a pergunta
6. O modelo OpenAI gera a resposta final
7. Streamlit exibe a resposta e mantém o histórico

Essa integração garante respostas contextualizadas, confiáveis e alinhadas aos documentos internos da empresa.

---

## Conclusão

A escolha dos pacotes foi feita com foco em:

* Simplicidade de implementação
* Escalabilidade
* Manutenibilidade
* Qualidade das respostas
* Rapidez no desenvolvimento

O conjunto dessas bibliotecas permite que o TaskBoost Assistente funcione como um assistente inteligente, confiável e preparado para crescer conforme novos documentos e funcionalidades sejam adicionados.
