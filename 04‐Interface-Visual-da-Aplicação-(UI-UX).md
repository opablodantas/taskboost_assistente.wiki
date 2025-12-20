
Esta seção do código é responsável por toda a camada visual da aplicação TaskBoost, incluindo tema claro/escuro, layout da página, estilização dos componentes e organização da interface do usuário utilizando Streamlit e CSS customizado.

---

### Inicialização do Tema na Sessão

```python
if "tema" not in st.session_state:
    st.session_state.tema = "Claro"
```

Aqui é utilizado o `st.session_state` para armazenar o tema selecionado pelo usuário (Claro ou Escuro).
Isso garante que o tema escolhido persista durante toda a navegação do usuário na aplicação, mesmo após interações como envio de mensagens no chat.

Caso o tema ainda não exista na sessão, ele é inicializado como **Claro** por padrão.

---

### Configuração Geral da Página

```python
st.set_page_config(
    page_title="TaskBoost - Assistente IA",
    page_icon="🤖",
    layout="wide",
)
```

Essa configuração define os parâmetros globais da página:

* `page_title`: título exibido na aba do navegador
* `page_icon`: ícone da aplicação
* `layout="wide"`: utiliza a largura total da tela, melhorando a experiência visual em monitores maiores

Essa etapa é essencial para padronizar a identidade visual da aplicação.

---

### Estilização Condicional por Tema

O código utiliza **CSS customizado** injetado via `st.markdown` para alterar completamente a aparência da aplicação de acordo com o tema selecionado.

#### Tema Escuro

```python
if st.session_state.tema == "Escuro":
```

No tema escuro:

* Fundo da aplicação é definido como preto
* Texto principal em branco
* Balões de chat (usuário e assistente) possuem fundo azul escuro
* Bordas arredondadas e espaçamento são aplicados para melhorar a legibilidade

Essa abordagem melhora o conforto visual em ambientes com pouca luz.

---

#### Tema Claro

```python
else:
```

No tema claro:

- Fundo branco
- Texto preto
- Mensagens do usuário em azul claro
- Mensagens do assistente em cinza claro
- Um título personalizado é criado com fonte maior e negrito

Esse tema prioriza clareza e contraste, sendo ideal para uso prolongado durante o dia.

---

### Componentes Visuais de Chat

```css
.chat-bubble {
    padding: 10px 15px;
    border-radius: 12px;
    margin: 5px 0;
}
```

A classe `chat-bubble` define o padrão visual das mensagens no chat:

* Espaçamento interno confortável
* Bordas arredondadas para aparência moderna
* Margem vertical para separar as mensagens

As classes `user-bubble` e `ai-bubble` permitem diferenciar visualmente as mensagens do usuário e do assistente.

---

### Sidebar (Barra Lateral)

```python
with st.sidebar:
```

A sidebar funciona como área de navegação e identidade visual da aplicação.

Dentro dela são exibidos:

- Logo da TaskBoost
- Frase institucional da empresa
- Texto de boas-vindas ao usuário
- Controle de seleção de tema

Essa separação mantém a interface principal limpa e organizada.

---

### Controle de Tema via Selectbox

```python
tema = st.selectbox(
    "🎨 TEMA",
    ["Claro", "Escuro"],
    index=0 if st.session_state.tema == "Claro" else 1
)
st.session_state.tema = tema
```

Esse componente permite que o usuário altere o tema da aplicação em tempo real.

O valor selecionado é imediatamente salvo no `session_state`, garantindo que:

- O tema seja aplicado instantaneamente
- A escolha do usuário seja mantida durante a sessão

---

### Separador Visual

```python
st.markdown("---")
```

Esse separador cria uma linha horizontal na sidebar, ajudando na organização visual dos elementos e melhorando a hierarquia da informação.

---

### Conclusão

Essa parte do código é responsável por:

- Gerenciar o tema visual da aplicação
- Aplicar estilos personalizados via CSS
- Organizar o layout da página
- Melhorar a experiência do usuário com uma interface clara, moderna e responsiva

A separação entre lógica de negócio e camada visual torna o projeto mais organizado, escalável e fácil de manter, além de reforçar a identidade visual da TaskBoost.
