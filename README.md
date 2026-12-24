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
Porque começamos a falar de engenharia de IA somente agora?

1. Recursos de IA de uso geral
2. Aumento dos investimentos em IA
3. Baixa barreira de entrada para a construção de aplicações de IA

- Porque o termo engenharia de IA?
    - Porque a maioria das pessoas que trabalham com IA utilizam esse termo

### Casos de uso dos modelos de fundação
Pode ser dividida em três partes:
- Experiência do cliente
- Produtividade do funcionário
- Otimização de processos

A IA deve ser utilizada quando ela consegue agilizar um trabalho em pelo menos 50%. Empresas preferem utilizar a IA internamente do que usar externamente. É interessante ver que o maior caso de uso da IA é em redes sociais.

### Codificação
Muito comum a utilização de IA na programação. Exemplos:
- Extração de dados
- Conversão de inglês para código
- Imagem gera código
- Conversão de um framework para outro
- Documentação
- Testes
- Mensagens de commit

A IA vai acabar substituindo o desenvolvedor com o tempo. Por enquanto ela é melhor com tarefas de frontend do que com tarefas de backend. Ela ainda tem dificuldade em fazer tarefas muito complexas.

### Produção de imagem e video
A maioria dos aplicativos já tem IA. Propagandas e videos de promoções utilizam IA para deixar a qualidade melhor.

### Escrita
Na escrita sempre foi utilizado no auto complete. Escritores também já utilizam IA para criar suas histórias. Tudo que tem relação com criar texto está utilizando IA. A parte ruim é que o conteúdo que está sendo gerado por IA será consumido por IA e isso pode atrapalhar na evolução da IA.

### Educação
Os estudantes utilizavam a IA para fazer trabalhos. Foi banido por um tempo mas voltou depois para ajudar a aprender mais rápido. Muitas empresas estão perdendo suas receitas pois as pessoas estão usando IA para fazer a mesma coisa.

### Bots de conversa
Bots de namoro. Simulação de uma sociedade. Suporte ao cliente. NPCs de jogos agora tem mais inteligencia por causa da IA.

### Agregação de informações
Resumos de textos. Pode ser usado para entender qual funcionalidade está sendo mais usada. Ganhar vantagem sobre um cliente ou concorrente.

### Organização de dados
Adicionar legenda em fotos e videos. Caso não seja encontrada uma imagem numa pesquisa ela pode ser gerada. Estimado 12,81 bilhões de dolares até 2030.

### Automação de fluxo de trabalho
Tudo que for possível ser automatizado será automatizado. 

### Planejando aplicações de IA
É fácil fazer um aplicativo com IA. O dificil é gerar renda com esse aplicativo.

### Avaliação do caso de uso
Porque construir uma aplicação?

1. Se não fizer, concorrentes podem tornar obsoleto
2. Se não fizer, perde oportunidade de ganhar mais
3. Ainda não tem certeza mas não quer ficar para tras

### Papel da IA e dos humanos na aplicação
Pontos chave:
- Crítico ou complementar
- Reativo ou proativo
- Dinâmico ou estatico

Papel dos humanos:
- Utilizar IA para dar uma resposta
- IA faz tarefas simples e o humano tarefas complexas
- IA responde todas solicitações sem interferencia humana

Se 95% das respostas da IA atendem as necessidades de quem está requisitando então não precisa de um humano ajudando a IA.

### Defensibilidade do produto de IA
Se é fácil de fazer quer dizer que qualquer um pode fazer. O valor de um software está em três pontos. Tecnologia, dados e distribuição. Produtos pequenos podem ser parte de um produto grande.

### Definindo expectativas
Você precisa definir o que a IA irá resolver e quais são os criterios que serão validados para verificar se ela está gerando o resultado esperado ou não.

### Planejamento de etapas
É melhor automatizar 30% do que esperar a IA evoluir para automatizar 60%. Um software pode ser feito num final de semana mas um produto pode demorar anos para ser desenvolvido.

### Manutenção
O custo de raciocinio da IA cai ao passar do tempo. Tem que sempre ficar alerta entre fazer sua própria IA e usar a IA de outras empresas. Um país pode bloquear a utilização de uma IA também. Ao utilizar IA você pode perder a propriedade intelectual daquele produto.

### Stack da engenharia de IA
IA gerou muito hype e medo de ficar de fora. Isso criou cargos em empresas especificos para trabalhar com IA.

### As três camadas da stack de IA
Existem três camadas:
- Desenvolvimento de aplicações
- Desenvolvimento de modelos
- Infraestrutura

Github tem 920 repositorios com mais de 500 estrelas feitos com IA em 2024. Nas empresas ainda é necessário que o que for feito com IA seja validado para ter certeza que está seguindo um caminho correto.

### Engenharia de IA versus engenharia de ML
As diferenças são:

1. ML foca em treinamento, IA foca em utilização
2. IA consome mais recursos porque precisa de contexto grande.
3. A avaliação na engenharia de IA é mais complexa

### Desenvolvimento de modelos
Principais pontos:
- Modelagem e treinamento
- Engenharia de dataset
- Otimização de inferência

Na parte de modelagem de treinamento não precisamos nos aprofundar para conseguir utilizar a IA mas é sempre um conhecimento valioso.

Diferenças entre treinamento, pré-treinamento, ajuste fino e pós-treinamento
- Treinamento sempre envolve a mudança dos pesos do modelo
- Pré-treinamento é treinar um modelo a partir do zero
- Ajuste fino é continuar treinando um modelo que já teve o seu pré-treinamento
- Pós-treinamento é quando o treinamento é realizado pelos próprios desenvolvedores do modelo

Engenharia de prompt é diferente de treinamento

Engenharia de dataset seria a curadoria dos dados que serão utilizados num treinamento. Engenharia de ML utiliza dados tabulares enquanto os modelos de fundação utilizam dados não estruturados. 

Otimização de inferência é tornam os dados mais rápidos e baratos. O objetivo é reduzir a latência das respostas até 100ms porque o usuário reclama da lentidão da IA. 

### Desenvolvimento de aplicações
Dividida em três partes
- Avaliação
- Engenharia de prompt
- Interface de IA

A avaliação visa mitigar riscos e identificar oportunidades. O processo normal da avaliação tem uma lista para um DE/PARA mas no caso de respostas abertas não tem como fazer isso pois as respostas são infinitas. 

Na engenharia de prompt fazemos a IA ter comportamentos a partir da entrada. Não é importante ter somente uma boa pergunta mas também saber direcionar a IA para fazer o que queremos.

Interface de IA é uma forma dos usuários interagirem com a IA. Antigamente somente empresas conseguiam colocar IA nos seus produtos mas agora com modelos de fundação qualquer pessoa pode colocar IA nos seus produtos. 

### Engenharia de IA versus engenharia full-stack
Antigamente IA era feita com python e agora está indo para o frontend com node. O pessoal do frontend consegue criar demos mais rápido que o pessoal do python. Quem consegue entregar mais rápido tem mais vantagem na era da IA.

### Resumo
O objetivo do capitulo era explicar como a IA surgiu e uma visão geral de como fazer aplicações com esses modelos de IA. Também falou se precisamos construir algo com IA. 

## Capítulo 2 - Entendendo os modelos de fundação
Não precisamos criar um do zero mas precisamos saber como eles funcionam. O capítulo vai focar em como é feito o levantamento de dados para o treinamento dos modelos. Os modelos tem que se adaptar as preferências humanas mas precisamos entender o que são preferências humanas.

O conceito de amostragem é o mais subestimado da IA mas é um dos mais importantes.

### Dados de treinamento
É dificil pegar dados de treinamento com qualidade. A maioria das coisas que estão na internet são fake news e dados sem confiabilidade. As empresas fazem um filtro para melhorar a qualidade dos dados. É melhor treinar um modelo com poucos dados mas dados de qualidade do que pegar muitos dados com qualidade baixa.

### Modelos multilingues
Inglês é o idioma mais comum da internet com quase metade dos dados disponiveis. A IA funciona melhor em inglês por esse motivo. A dificuldade de uma linguagem também influencia no aprendizado da IA. A tradução das outras linguas para inglês e depois de volta para essa lingua não é boa porque pode ocorrer perda de informação no fluxo.

Modelos podem ser mais lentos e mais caros para outras linguas sem ser o inglês. A linguagem escolhida pode deixar a utilização mais cara também por consumir mais tokens.

### Modelos especificos de dominio
Modelos de uso geral tem um desempenho melhor de acordo com os dados que foram utilizados para treinar eles. Dados que não estão disponiveis na internet tornam o treinamento especifico da IA mais caro. Então a IA consegue responder coisas simples pois existem dados simples de graça na internet. Já para coisas complexas ele não vai saber responder pois não teve esse tipo de dado no seu treinamento.

### Modelagem
É preciso decidir alguns parametros do modelo antes de realizar o seu treinamento para saber de antemão o que esperar do modelo.

### Arquitetura do modelo
A padrão era o Transformer que utiliza o mecanismo de atenção. 

### Arquitetura transformer
Foi criada a seq2seq em 2014 para melhorar o tradutor do google. Ela gera resultados a partir da entrada. Como é sequencial ela é lenta. Já a transformer resolve esses dois problemas com o mecanismo de atenção. A entrada pode ser processada asincrona mas a saída continua sequencial. 

Transformer é dividida em duas etapas. Pré-processamento e decodificação. Mecanismo de atenção utiliza query ou consulta, uma chave e um valor. Esse mecanismo da valor para tokens e utiliza os de maior valor para gerar o próximo token.

Quanto maior for a resposta mais dificil é de utilizar o transformer por causa do tamanho do contexto. A saída é feita juntando vários pedacinhos para gerar a resposta final.

O mecanismo transformer utiliza vários blocos transformer em que cada bloco possui o módulo de atenção e o módulo MLP. Os principais valores de um modelo transformer são:
- Dimensão do modelo
- Número de blocos
- Dimensão da camada feedfoward
- Tamanho do vocabulario

### Outras arquiteturas de modelo
seq2seq fez sucesso durante 4 anos (2014 a 2018). GANs de 2014 a 2019. Transformer está desde 2017 até hoje. Um modelo popular atualmente é o RWKV onde ele não tem limite de contexto mas não garante bom desempenho. SSMs foi introduzido em 2021 com:
- S4 para tornar o SSM mais eficiente
- H3 que é semelhante ao mecanismo de atenção só que melhor
- Mamba escala o SSM para 3 bilhões de parametros
- Jamba intercala o mamba com transformer para escalar ainda mais o SSM

Se algum dia o transformer for superado algumas coisas do livro podem cair por terra mas mesmo assim vários conceitos ainda serão utilizados pela nova arquitetura.

### Tamanho do modelo
Quanto maior a quantidade de parametros melhor é o aprendizado de um modelo. Modelos esparsos são modelos com muitos zeros que ocupam muito espaço mas exigem menos computação que um modelo denso. Se os dados que forem utilizados para o treinamento forem repetidos não adianta nada ter muitos parametros. Os LLMs utilizam trilhões de tokens para realizar seus treinamentos.

O número de tokens de um dataset não é igual ao número de tokens de treinamento. Se um dataset tem 1 trilhão de tokens mas o modelo passa por ele duas vezes quer dizer que o número de tokens de treinamento foi de 2 trilhões. Quantidade, qualidade e diversidade são as palavras chave para um bom dataset.

FLOP é uma unidade de medida melhor para os modelos. Eles medem o requisito de computação para uma tarefa. 

Três valores representam a escala de um modelo:
- Número de parametros
- Número de tokens que foram utilizados no treinamento
- Número de FLOPs

Escala inversa é o que foi descoberto quando fizeram modelos com mais dados e mais tempo de treinamento descobrindo que os modelos ficavam obcecados pelos dados e geravam valor moral próprio e desejo de não serem desligados. 

### Lei da escala: construindo modelos computacionalmente ótimos
1. Desempenho depende de tamanho
2. Quanto maior mais capacidade computacional é exigida
3. Computação custa caro

Parei na página 86

