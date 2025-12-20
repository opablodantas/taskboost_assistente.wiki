Esta seção do código é responsável por renderizar a interface principal do chat, capturar a pergunta do usuário, acionar o processamento da resposta e exibir todo o histórico da conversa de forma organizada e visualmente consistente.

---

### Exibição do Título da Aplicação

```python
if st.session_state.tema == "Claro":
    st.markdown(
        '<div class="titulo-personalizado">TaskBoost - Seu Assistente Virtual</div>',
        unsafe_allow_html=True
    )
else:
    st.title("TaskBoost - Seu Assistente Virtual")
```

O título da aplicação é exibido de forma condicional, de acordo com o tema selecionado.

* No tema claro, é utilizado `st.markdown` com HTML e CSS personalizados para aplicar um estilo próprio definido anteriormente
* No tema escuro, é utilizado `st.title`, garantindo boa legibilidade sem a necessidade de estilização adicional

Essa abordagem permite maior controle visual no tema claro, sem comprometer a simplicidade no tema escuro.

---

### Campo de Entrada de Mensagem (Chat Input)

```python
pergunta = st.chat_input("Digite aqui...")
```

Esse componente cria o campo de entrada de texto do chat.

Características principais:

* Interface nativa de chat do Streamlit
* Captura a mensagem do usuário
* Retorna o texto somente quando o usuário envia a mensagem

Esse método simplifica a implementação de chats interativos e melhora a experiência do usuário.

---

### Processamento da Pergunta do Usuário

```python
if pergunta:
```

Esse bloco garante que o processamento só ocorra quando o usuário realmente enviar uma pergunta, evitando execuções desnecessárias.

---

### Indicador Visual de Processamento

```python
with st.spinner("Pensando..."):
```

O spinner informa visualmente ao usuário que a aplicação está processando a solicitação.

Isso é importante para:

* Melhorar a experiência do usuário
* Evitar a sensação de travamento
* Indicar que o sistema está ativo

---

### Geração da Resposta do Assistente

```python
resposta = obter_resposta(pergunta)
```

Essa linha chama a função responsável por:

* Buscar documentos relevantes no banco vetorial
* Enviar contexto e pergunta ao modelo de linguagem
* Retornar a resposta final gerada pelo assistente

---

### Atualização do Histórico de Conversa

```python
st.session_state.chat_history.append(("usuário", pergunta))
st.session_state.chat_history.append(("assistente", resposta))
```

Após o processamento:

* A pergunta do usuário é adicionada ao histórico
* A resposta do assistente também é registrada

Esse histórico é armazenado no `session_state`, garantindo persistência durante a sessão.

---

### Renderização do Histórico de Conversa

```python
for autor, mensagem in st.session_state.chat_history:
```

Esse loop percorre todas as mensagens já trocadas na conversa e as renderiza na interface.

---

### Mensagens do Usuário

```python
if autor == "usuário":
    st.markdown(
        f'<div class="chat-bubble user-bubble">{mensagem}</div>',
        unsafe_allow_html=True
    )
```

As mensagens do usuário:

* São exibidas com estilo visual próprio
* Utilizam a classe CSS `user-bubble`
* Permitem fácil diferenciação em relação às respostas do assistente

---

### Mensagens do Assistente

```python
else:
    st.markdown(
        f'<div class="chat-bubble ai-bubble">{mensagem}</div>',
        unsafe_allow_html=True
    )
```

As mensagens do assistente:

* Utilizam a classe CSS `ai-bubble`
* Mantêm consistência visual com o tema selecionado
* Garantem leitura clara e organizada

---

### Papel dessa Seção na Aplicação

Essa parte do código é responsável por:

* Exibir a interface principal do chat
* Capturar entradas do usuário
* Acionar o pipeline de IA
* Manter e exibir o histórico da conversa
* Garantir uma experiência fluida e intuitiva

Ela representa o ponto final do fluxo da aplicação, conectando interface, lógica e inteligência artificial em uma experiência completa para o usuário.

---

Com isso, a documentação do código do **TaskBoost – Assistente Virtual** fica completa, cobrindo:

* Interface visual e temas
* Base de conhecimento e embeddings
* Modelo de linguagem e prompt
* Recuperação de respostas (RAG)
* Fluxo de conversa e experiência do usuário
