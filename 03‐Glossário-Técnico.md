Este glossário tem como objetivo explicar, de forma simples, os principais termos técnicos utilizados no projeto.

---

## LLM (Large Language Model)

Um **LLM** é um modelo de inteligência artificial treinado para entender e gerar texto de forma parecida com a de um ser humano. Ele aprende analisando uma enorme quantidade de textos e, com isso, consegue entender perguntas feitas em linguagem natural, produzir respostas coerentes, manter um tom de conversa adequado e mais outras habilidades como se fosse humano  

No projeto, o LLM é o “cérebro” que lê a pergunta do usuário e gera a resposta final.

---

## RAG (Retrieval-Augmented Generation)

**RAG** é uma técnica que combina dois passos:

1 - **Buscar informações relevantes** em documentos próprios do sistema  
2 - **Gerar uma resposta** usando essas informações como base  

Em vez de responder apenas com base no que “aprendeu no treino”, o modelo primeiro consulta os documentos da empresa (PDFs, arquivos, etc.) e só depois responde. Isso permite que o assistente responda com base em informações reais da empresa, evite inventar respostas e que seja mais confiável e atualizado

---

## Embeddings

**Embeddings** são representações numéricas do texto.

Em termos simples cada frase ou parágrafo é transformado em uma sequência de números já que uma máquina não entende texto, somente números e esses números representam o significado do texto, não apenas as palavras. Isso permite que o sistema compare perguntas com documentos e encontre textos que falam do mesmo assunto, mesmo usando palavras diferentes  

As embeddings são essenciais para que o sistema entenda “sobre o que” o texto está falando.

---

## Vetor Persistente (Vector Store Persistente)

Um **vetor persistente** é o local onde as embeddings ficam armazenadas de forma permanente.

Isso significa que os documentos são processados uma única vez isso faz com que as representações numéricas ficam salvas no disco e assim o sistema não precisa recalcular tudo sempre que é iniciado  

No projeto, isso torna o sistema:

- Mais rápido  
- Mais eficiente  
- Menos custoso  

---

## Prompt

Um **prompt** é o conjunto de instruções que orienta como a inteligência artificial (nesse caso, o nosso assistente) deve se comportar e responder.

Ele define, por exemplo:

- Quem é o assistente  
- Qual o tom da resposta  
- O que ele pode ou não fazer  
- Como usar as informações disponíveis  

No projeto, o prompt garante que o assistente:

- Fale como um representante da empresa  
- Seja claro e profissional  
- Não invente informações  

---
