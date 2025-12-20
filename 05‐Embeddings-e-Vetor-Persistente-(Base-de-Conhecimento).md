Esta seção do código é responsável por criar, carregar e manter a base de conhecimento do assistente virtual da TaskBoost. Ela utiliza embeddings de linguagem e um banco vetorial persistente para permitir buscas semânticas eficientes nos documentos da empresa.

---

### Diretório de Persistência do Vetor

```python
persist_directory = "db_chroma"
```

Essa variável define o diretório local onde o banco vetorial será armazenado no disco.

* O banco é persistente, ou seja, não é recriado a cada execução da aplicação
* Isso reduz tempo de inicialização e custo computacional
* Garante que os embeddings já gerados sejam reutilizados

---

### Modelo de Embeddings

```python
embedding_model = OpenAIEmbeddings(
    openai_api_key=OPENAI_API_KEY
)
```

Aqui é inicializado o modelo responsável por transformar textos em vetores numéricos (embeddings).

Esses vetores representam o significado semântico do conteúdo dos documentos e permitem:

* Busca por similaridade semântica
* Recuperação de informações relevantes mesmo sem correspondência exata de palavras
* Melhor compreensão do contexto das perguntas do usuário

A chave da OpenAI é utilizada para acessar o serviço de geração de embeddings.

---

### Cache de Recursos com Streamlit

```python
@st.cache_resource
def carregar_ou_criar_index():
```

O decorator `st.cache_resource` indica ao Streamlit que o retorno dessa função deve ser armazenado em cache.

Isso significa que:

* O índice vetorial será carregado apenas uma vez por sessão
* Evita recarregamentos desnecessários do banco vetorial
* Melhora significativamente a performance da aplicação

Esse tipo de cache é ideal para objetos pesados, como bancos vetoriais e modelos.

---

### Carregamento de Índice Existente

```python
if os.path.exists(persist_directory):
    return Chroma(
        persist_directory=persist_directory,
        embedding_function=embedding_model
    )
```

Se o diretório definido para persistência já existir, o código:

* Assume que o banco vetorial já foi criado anteriormente
* Carrega o índice existente diretamente do disco
* Reassocia o modelo de embeddings ao banco

Isso permite reutilizar todos os documentos previamente processados sem necessidade de reindexação.

---

### Criação do Índice a Partir de Documentos

```python
else:
    loader = PyPDFDirectoryLoader("arquivos/")
    documentos = loader.load()
```

Caso o diretório de persistência ainda não exista, o código entra no fluxo de criação inicial do índice.

Nessa etapa:

* Todos os arquivos PDF presentes na pasta `arquivos/` são carregados
* Cada PDF é convertido em documentos de texto utilizáveis pelo LangChain

---

### Geração e Persistência do Banco Vetorial

```python
return Chroma.from_documents(
    documentos,
    embedding_model,
    collection_name="tb-index",
    persist_directory=persist_directory
)
```

Aqui o banco vetorial é criado a partir dos documentos carregados.

Esse processo envolve:

* Geração de embeddings para cada trecho de texto
* Armazenamento dos vetores em um banco Chroma
* Definição de um nome de coleção para organização interna
* Persistência dos dados no diretório local

Após essa etapa, o banco vetorial fica disponível para reutilização em execuções futuras.

---

### Inicialização do Índice

```python
index = carregar_ou_criar_index()
```

Essa linha executa a função responsável por:

* Carregar o banco vetorial existente, se já houver
* Criar um novo banco vetorial, caso contrário

O objeto `index` passa a ser o principal ponto de acesso para buscas por similaridade, sendo utilizado posteriormente para recuperar documentos relevantes com base nas perguntas do usuário.

---

### Conclusão

Essa parte do código é fundamental para o funcionamento do assistente baseado em documentos, pois:

* Cria a memória semântica da aplicação
* Permite buscas inteligentes e contextuais
* Evita retrabalho com embeddings já gerados
* Garante performance e escalabilidade

Sem esse mecanismo, o assistente não teria capacidade de responder com base no conteúdo real da empresa, apenas em conhecimento genérico do modelo.
