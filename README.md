# Engenharia de IA
Resumo do livro Engenharia de IA - Construindo aplicações com modelos de fundação

# Prefácio
ChatGPT trouxe a parte de IA para um novo nível mas as coisas que ele usa já existem à muito tempo, somente a escala que cresceu. O livro foi criado para trazer essa experiência de como utilizar a IA de forma correta.

# Sobre o que é este livro
Responde várias dúvidas como:
- Devo construir essa aplicação de IA?
- Avaliar a aplicação usando IA?
- O que causa alucinações e como evitar?
- Práticas de engenharia de prompt
- Por que RAG funciona?
- O que é um agente?
- Quando fazer o ajuste fino num modelo?
- De quantos dados preciso?
- Como tornar o modelo mais rápido, barato e seguro?
- Como criar loop de feedback para melhorar o modelo?

As ferramentas se tornam obsoletas mas a fundação fica para sempre. Como saber se algo vai durar em três passos?
- Validar se um problema irá desaparecer com métodos melhores ou é por causa das limitações da IA
- Consultar especialistas sobre o problema
- Se algo já existe há algum tempo é suposto que ele vai continuar existindo

# O que esse livro não é?
- Não é um tutorial. 
- Não aborda a teoria de ML

# Para quem é este livro
Qualquer pessoa que quer usar IA para resolver seus problemas. Trata dos seguintes assuntos:
- Melhoria em projetos de IA com dificuldade em alucinação, segurança, latência e custos
- Automatizar o desenvolvimento da equipe com IA
- Montar uma equipe que utiliza IA para melhorar resultados financeiros
- Pessoas que querem trabalhar com IA

# Navegando nesse livro
Se já tiver familiaridade com um assunto pode pular um capitulo. Ajuda a ver se um projeto realmente precisa de IA. Ajuda a entender como a IA funciona. A avaliação é uma das partes mais dificeis da engenharia de IA. Essa avaliação é feita em 3 partes:
- Instruções para o modelo
- Contexto que ele pode utilizar
- O próprio modelo

Depois o livro fala sobre prompts e como pessoas estão se aproveitando deles. Existem dois tipos de modelos RAG e agêntico.

Capítulo 7 para sobre ajustes finos e como fazer para que não consuma muita memória. 

Capítulo 8 fala sobre qualidade de dados e como avaliar eles

Capítulo 9 fala sobre deixar barato e rápido

O último capítulo é a construção de uma aplicação completa usando IA.

# Usando exemplos de código
Tem código num repositorio do github para ser usado durante a leitura do livro. Pode usar os dados do livro para tirar dúvidas mas não pode usar os dados para ganhar dinheiro sem citar o livro ou código que está no livro.

## Capítulo 1 - Introdução à construção de aplicações de IA com modelos de fundação
Escala é a palavra para descrever IA depois de 2020. A IA está agilizando bastante as coisas mas está gerando novos desafios também.

### Surgimento da engenharia de IA
Surgiram em 1950 e foram se acumulando até chegar no chatGPT

### Dos modelos de linguagem aos grandes modelos de linguagem
Conseguiram crescer somente com autosupervisão. 

### Modelos de linguagem
Tenta prever qual será a próxima palavra. A entropia é utilizada para isso. Modelos podem ter mais de uma lingua. Unidade básica é o token. 100 tokens equivalem a 75 palavras.

O método de tokenização e o tamanho de um modelo é definido por quem criou o modelo. Existem dois tipos de modelos:
- Modelo de linguagem mascarado
    - Funciona tentando preencher lacunas
- Modelo de linguagem autoregressivo
    - Utiliza informação anterior para tentar adivinhar o próximo token

Um modelo capaz de gerar saídas é chamado de IA generativa. Como é uma previsão ela pode acertar ou errar. Pior do que isso ela pode responder com outra pergunta.

### Autosupervisão
Ao invés de pegar dados para o modelo, o próprio modelo pega esses dados. É muito caro fazer as coisas na mão para identificar se uma coisa é realmente uma coisa. 

Com os dados de entrada o próprio modelo pode fazer isso. Esses dados estão em todos os lugares na internet. O tamanho de um modelo pode variar de acordo com o tempo pois o que pode ser grande hoje pode ser considerado pequeno amanhã. Modelos grandes precisam de mais dados. 

### Dos grandes modelos de linguagem aos modelos de fundação
A IA tem que saber processar coisas além do texto. Modelos grandes como chatGPT e o Gemini são chamados de modelos de fundação. Modelo multimodal é um modelo que consegue trabalhar com mais de uma modalidade de dados.

Novamente foram pegos dados de imagens da internet para gerar um banco de dados para a IA aprender. Modelos de uso geral são bons em várias tarefas mas eles podem ser especializados para tarefas especificas caso necessário.

Tecnicas para fazer com que o modelo faça o que queremos é chamada de engenharia de prompt. RAG é Retrieval Augmented Generation ou Geração Aumentada por Recuperação que é um processo de pegar dados do banco de dados para melhorar uma resposta. O último jeito de melhorar uma resposta é o ajuste fino.

A IA agiliza a entrega de demandas em produção. Fica a decisão de construir seu próprio modelo ou usar um que já existe.

### Dos modelos de fundação à engenharia de IA

Parei na página 30

