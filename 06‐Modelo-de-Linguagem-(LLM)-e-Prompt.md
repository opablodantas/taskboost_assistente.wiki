Esta seção do código define como o assistente virtual da TaskBoost se comporta, como ele recebe contexto dos documentos e de que forma gera respostas para o usuário. Aqui são configurados o **prompt**, o **modelo de linguagem** e a **cadeia de pergunta e resposta** do LangChain.

---

### Definição do Prompt Base

```python
template = """
Você é o assistente virtual da TaskBoost, uma empresa especializada em automatização de tarefas e criação de relatórios para pequenos negócios.
...
"""
```

O `template` define o prompt principal que orienta o comportamento do modelo de linguagem.

Esse texto funciona como uma **instrução fixa**, garantindo que o modelo:

* Assuma o papel de assistente virtual da TaskBoost
* Responda com tom profissional, claro e amigável
* Seja objetivo, mas natural na conversa
* Não invente informações que não estejam nos documentos
* Baseie suas respostas exclusivamente no contexto fornecido

Esse tipo de prompt é fundamental para manter consistência, identidade e confiabilidade nas respostas do assistente.

---

### Uso de Variáveis no Prompt

```python
Documentos disponíveis: {context}
Pergunta do usuário: {question}
Resposta do assistente:
```

O prompt utiliza duas variáveis dinâmicas:

* `{context}`: recebe os trechos de documentos recuperados do banco vetorial
* `{question}`: recebe a pergunta feita pelo usuário

Essas variáveis permitem que o modelo:

* Tenha acesso ao conteúdo relevante antes de responder
* Gere respostas contextualizadas
* Evite respostas genéricas ou fora do escopo dos documentos

Esse padrão é característico de sistemas baseados em RAG (Retrieval-Augmented Generation).

---

### Criação do PromptTemplate

```python
prompt = PromptTemplate(
    input_variables=["context", "question"],
    template=template,
)
```

O `PromptTemplate` do LangChain formaliza o prompt e define explicitamente quais variáveis ele espera receber.

Isso traz benefícios como:

* Maior organização do código
* Validação automática das entradas
* Facilidade para manutenção e ajustes futuros no texto do prompt

Esse objeto será reutilizado sempre que uma nova pergunta for processada.

---

### Inicialização do Modelo de Linguagem (LLM)

```python
llm = OpenAI(
    openai_api_key=OPENAI_API_KEY,
    temperature=0.7
)
```

Aqui é instanciado o modelo de linguagem da OpenAI que será responsável por gerar as respostas.

Principais parâmetros:

* `openai_api_key`: chave de autenticação da API
* `temperature=0.7`: define o nível de criatividade das respostas

Uma temperatura intermediária como 0.7 equilibra:

* Respostas naturais e fluidas
* Consistência e precisão das informações

Isso evita respostas excessivamente robóticas ou criativas demais para um contexto corporativo.

---

### Criação da Cadeia de Pergunta e Resposta

```python
chain = load_qa_chain(
    llm,
    chain_type="stuff",
    prompt=prompt
)
```

Essa linha cria a cadeia de Question Answering (QA) utilizando o LangChain.

Componentes principais:

* `llm`: modelo de linguagem configurado
* `chain_type="stuff"`: todos os documentos recuperados são inseridos diretamente no prompt
* `prompt`: template que define como o contexto e a pergunta serão apresentados ao modelo

O tipo `stuff` é adequado quando:

* O volume de texto recuperado é controlado
* Deseja-se simplicidade e menor complexidade na cadeia
* O foco é clareza e rapidez na resposta

---

### Papel dessa Seção no Sistema

Essa parte do código é responsável por:

* Definir a personalidade e o tom do assistente
* Garantir respostas baseadas nos documentos da empresa
* Integrar o modelo de linguagem ao fluxo de recuperação de contexto
* Evitar alucinações e respostas fora do escopo

Ela é o elo entre a base de conhecimento vetorial e a experiência conversacional do usuário.
