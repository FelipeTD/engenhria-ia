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

Um modelo computacionalmente ótimo é um modelo que consegue o melhor desempenho dado um orçamento fixo. O número de tokens de treinamento tem que ser 20 vezes o tamanho do modelo.

O custo para atingir um determinado desempenho está diminuindo com o tempo. Quanto mais perto de 100% de precisão mais caro ele fica. 

### Extrapolação da escala
Um parametro pode ser aprendido durante o treinamento. Um hiperparametro é colocado pelo usuário ao configurar o modelo. São utilizados modelos menores para teste e depois pegam os melhores hiperparametros para colocar em modelos grandes. 

### Gargalos de escala
Quantidade de dados e energia eletrica. Tudo que você colocou na internet já foi consumido por uma IA. Um modelo que pegou uma postagem que foi excluida consegue fornecer esses dados para as pessoas sem o seu consentimento. Se os dados que forem utilizados para o treinamento são dados gerados pela IA isso pode afetar na qualidade dos modelos futuros.

Quando os dados publicos acabarem, os melhores modelos irão utilizar dados proprietários para melhorar seus modelos. Os treinamentos de modelos de IA vai fazer o custo da energia subir no mundo todo. 

### Pós-treinamento
Fazer com que a IA responda de forma a ser uma conversa. Colocar restrições para respostas graves envolvendo coisas que seres humanos acham erradas. O SFT melhora a parte da conversa. Para a parte humana utiliza RL, RHLF, DPO e RLAIF.

2% é pós-treinamento e 98% é pré-treinamento. Pré-treinamento pode ser considera a criação de um monstro. Esse monstro é submetido a um controle de qualidade. No final se coloca um rosto bonito no monstro para que ele consiga interagir com o usuário.

### Ajuste fino supervisionado
Uma pergunta pode ser respondida de três formas. Com outra pergunta, perguntas complementares e respondendo a pergunta. A IA é incentivada a realmente responder a pergunta. Para aprender precisamos de bons professores, para a IA aprender ela precisa de bons rotuladores.

### Ajuste fino de preferências
Com grandes poderes vem grandes responsabilidades. Responder questões que tem várias opiniões é um desafio para uma IA. Para tentar tratar esses problemas é utilizado o RLHF e o DPO. 

### Modelo de recompensa
Pode ser por nota de 1 a 10 ou por resposta vencedora e resposta perdedora. O processo de duas respostas custa 3,5 dolares enquanto escrevem respostas custa 25 dolares.

### Ajuste fino utilizando o modelo de recompensa (MR)
O ajuste fino baseado em preferencias irá mudar com o tempo. Algumas empresas utilizam o melhor de N que será explicado.

### Amostragem
Toda resposta de IA é uma propabilidade

### Aspectos básicos da amostragem
Um exemplo é se um email tem 90% de chance de ser um spam e o modelo foi marcado para qualquer email com 50% ou mais esse email vai ser marcado como spam. Escolher sempre o resultado mais provavel é chamado de amostragem gananciosa. Isso torna o modelo chato.

### Estrategias de amostragem
Pode fazer com que a IA gere respostas mais relevantes.

### Temperatura
Se seguir um padrão de resposta comum vai gerar respostas comuns. A temperatura pode ser utilizada para gerar tokens mais raros ao inves de tokens comuns. A temperatura pode ser controlada para selecionar uma resposta ou outra. As respostas que os modelos conseguem não são disponibilizadas pois podem ser utilizadas para replicar os modelos.

### Top-K
Reduz o workload sem prejudicar a resposta. 

### Top-P
Conhecido como amostragem de núcleo. Permite uma seleção de valores mais dinamica.

### Condição de parada
Pode ser um limite de tokens ou uma palavra ou token especifico. Pode gerar respostas incompletas.

### Computação em tempo de teste
Ao inves de gerar uma resposta, o modelo gera várias respostas para ter mais chance de acertar. Essas respostas tem que ser variaveis tambem. É mais custoso pois gera mais respostas. 

Um modelo de 10 milhões de parametros com verificador equivale a um modelo de 3 bilhões sem verificador. Para evitar latencia é sempre bom escolher a resposta mais comum. 

### Saídas estruturadas

1. As vezes a resposta precisa ser estrutura como por exemplo um texto pedindo um SQL para pesquisa no banco de dados
2. Resposta para ser utilizado em aplicações. Se a aplicação precisa de um json, a resposta tem que ser um json no formato que a aplicação precisa

Você pode usar várias formas para chegar nesse resultado. Prompting, pós-processamento, computação em tempo de teste, amostragem restrita e ajuste fino.

### Prompting
Você pede para a IA fazer a saida do jeito que você quer. Se for utilizado diretamente num sistema e der muitas respostas invalidas pode ficar caro demais.

### Pos-processamento
Funciona melhor quando a saída tem poucos erros para serem corrigidos e são sempre os mesmos erros.

### Amostragem restrita
A resposta tem que respeitar certas restrições. Essas restrições são bem especificas. Algumas pessoas são contra a utilização dessa abordagem.

### Ajuste fino
Utilizar exemplos para que a resposta siga o exemplo que foi utilizado. Também é chamada de transferencia baseada em caracteristicas. Com o tempo e a evolução dos modelos esses ajustes se tornaram menos necessários.

### A natureza probabilistica da IA
Uma mesma pergunta pode ter respostas diferentes. Isso pode gerar alucinação. 

### Inconsistência

1. Mesma entrada, saída diferente
2. Entradas um pouco diferentes, saidas totalmente diferentes

Para evitar isso pode armazenar a resposta em cache. Existem outras tecnicas também mas não é garantido que a alucinação não aconteça. 

### Alucinação
Não utilize a IA para levantar dados pois ela pode alucinar e gerar dados falsos. Não conseguimos entender a alucinação da IA porque não temos 100% de controle sobre o que ela faz e não entendemos como ela funciona. Isso é uma benção e uma maldição ao mesmo tempo.

A primeira hipotese é que a IA não consegue diferenciar o que ela usa de dados para treinamento e o que ela gera. Uma suposição incorreta pode influenciar o modelo em outras respostas futuras. 

A segunda hipotese é a incompatibilidade entre o que o modelo sabe e o rotulador. Punir o modelo por inventar respostas é uma boa abordagem para evitar alucinação.

Colocar na pergunta que o modelo pode responder que não sabe ao inves de inventar também ajuda a evitar alucinação. É dificil identificar quando um modelo está alucinando mas as pessoas tem tentado para evitar respostas de alucinação.

### Resumo
Principais decisões para a construção de um modelo de fundação. Quanto mais dados melhor será a resposta mas se não tiver o dado no treinamento não tem como a IA responder. A escala de um modelo é definida por três parametros. Aumentar o tamanho de um modelo deixa ele melhor mas tem um limite. Termina falando sobre amostragem e propabilidade. 

## Capitulo 3 - Metodologia de avaliação
A IA pode fazer muita coisa errada como incentivar suicidio, inventar provas falsas e dar informações falsas. A avalição é tão importante que tem dois capitulos sobre ela. Objetivo é mitigar riscos e ver oportunidades. Por ser dificil avaliar as pessoas acabam utilizando modelos que outras pessoas falam bem. Avaliadores humanos continuam sendo necessários na construção dos modelos.

### Desafios na avaliação dos modelos de fundação
A evolução dos modelos na parte de avaliação é como um modelo simples fosse avaliar uma conta de um estudante do primario e um modelo complexo de um estudante de doutorado. Perguntas abertas podem ter infinitas respostas enquanto perguntas fechadas tem um limite de respostas. Sem os dados sobre o modelo, a única forma de avaliar ele é com as saídas que ele fornece.

Os modelos de avaliação que estão sendo utilizados estão chegando em 100% com muita rapidez e isso dificulta avaliar novos modelos. Os estudos sobre avaliação cresceram de 2 para 35 por mês. A maioria dos estudos é para melhorar os algoritmos e não para melhorar a avaliação.

### Entendendo as metricas de modelagem de linguagem
As metricas utilizam entropia cruzada ou a perplexidade. Quanto mais o modelo aprender menor será a entropia cruzada. Esse capitulo vai ter muita matematica.

### Entropia
Mede quantas informações um token carrega. Uma entropia maior precisa de mais espaço para armazenar as informações. Um modelo com entropia menor é mais fácil de prever.

### Entropia cruzada
Depende de duas qualidades:

1. Previsibilidade dos dados
2. Diferença entre distribuição capturada e distribuição real dos dados

### Bits-por-caractere e bits-por-byte
BPC é Bits Por Caractere. Um padrão melhor é BPB Bits Por Byte. Um modelo com 3,43 BPB consegue compactar um byte (8 bits) na metade. 

### Perplexidade
Exponencial da entropia com a entropia cruzada. PPL. Indica a incerteza de uma previsão. 

### Interpretação e casos de uso da perplexidade
As metricas são baixas quando um modelo consegue prever o que vai acontecer. A perplexidade é maior quando tem mais incerteza. 
- Dados estruturados menor perplexidade
- Vocabulario maior, perplexidade maior
- Contexto maior, perplexidade menor

As empresas pararam de relatar a perplexidade de seus modelos. A perplexidade é maior em textos imprevisiveis. 

### Avaliação exata
Existe diferença entre uma resposta objetiva de uma resposta subjetiva. A IA como juiz é subjetiva. O foco vai ser em avaliações abertas ou subjetivas.

### Exatidão funcional
Tem que validar se o que foi pedido foi atendido. Essa validação já era bem utilizadas nos testes unitários. Bots de games também podem ser avaliados de acordo com a pontuação que eles conseguem. Na IA você pode pedir para economizar energia e validar se realmente foi economizado.

### Medições de similaridade em relação a dados de referência
A avaliação pode ser feita por dados de referência por exemplo para tradução de um texto de uma linguagem para outra. As respostas de exemplo são chamadas de verdades fundamentais ou respostas canonicas. A resposta não precisa ser igual mas precisa ser semelhante. A validação da semelhança pode ser feita de quatro formas:

1. Avaliador 
2. Correspondencia exata
3. Similaridade lexica
4. Similaridade semantica

### Correspondencia exata
Tem que ser igual a resposta de referencia. Pode conter coisas a mais mas tem que ter a resposta de referencia. 

### Similaridade lexica
Divide a resposta em tokens e valida se os tokens são iguais aos tokens da resposta de referencia. A resposta que tiver maior porcentagem parecida com a resposta de referencia ganha. Tem como medir por operação também. As operações são adição, exclusão e substituição. A resposta que gastar menos operações é a resposta que ganha. Tem a similaridade por n-gramas que ao inves de considerar somente o token ele considera a sequencia de tokens. 

A desvantagem desse modelo de avaliação é que se uma resposta correta não estiver no banco de dados, o desempenho pode ser calculado de forma incorreta. Outra desvantagem é se o banco de dados possuir respostas incorretas, o que vai prejudicar no desempenho do modelo.

### Similaridade semantica
Faz a avaliação de acordo com a semantica que seria coisas iguais ditas de forma diferente. Embedding transforma a semantica num numero para fazer a avaliação. Essa avaliação é considerada subjetiva. Não precisa de tantos dados de referencia. A confiabilidade depende do algoritmo de embedding. 

### Introdução ao embedding
É uma representação numerica visando capturar o significado dos dados originais. Para validar os numeros gerados temos que comparar frases semelhantes para ver se tem o embedding parecido. MTEB é um dos modelos que avalia isso. 

Um desafio é criar embeddings de texto, imagem e audio. Mesmo sendo coisas diferentes o embedding tem que ser semelhante. O objetivo é que embedding semelhantes ficam mais pertos um dos outros do que embeddings que não tem relação entre si. Isso pode ser usado para usar texto para pesquisar imagens.

### IA como juiz
Começou em 2020 com o GPT-3. É a IA julgando o que é certo e errado. 

### Por que a IA como juiz?
Rápidos, fáceis de usar e mais baratos que humanos. O consenso entre IA e humanos atingiu 85%, o que é maior que o consenso entre humanos que é 81%. A IA consegue explicar a sua decisão também. Isso ajuda a entender como a IA chegou naquela resposta. 

### Como usar a IA como juiz?
1. Avaliar a qualidade da resposta, de acordo com a pergunta
2. Comparar a resposta dada com a resposta de referência
3. Comparar duas respostas geradas para ver qual que é a melhor

Não existe um padrão nos criterios que cada IA utiliza para ver se uma resposta é boa. Prompts com exemplos tem melhor desempenho. 

### Limitações da IA como juiz
Aumenta a latencia e o custo da aplicação. Ser utilizada somente quando não tem outra maneira de avaliar o sistema. 

### Inconsistencia
Colocar exemplos pode diminuir a inconsistencia mas deixa mais caro. Pode chegar a deixa 4 vezes mais caro do que fazer a pergunta normalmente.

### Ambiguidade nos criterios
A aplicação evolui mas a forma como ele é avaliada tem que permanecer fixa. Se você usar IA para avaliar a IA, o modelo de avaliação vai evoluir também. Isso pode afetar na avaliação. Se os modelos de avaliação mudarem não tem como dizer que quando seu modelo subiu de 90% para 92% realmente teve uma melhoria.

### Aumento nos custos e latencia
Quanto mais você querer avaliar a resposta mais caro e mais demorado será para ter essa resposta. Tem que ter um equilibrio entre custo e confiança. Mesmo assim a IA ainda é mais barata do que um avaliador humano. Se a aplicação tem um limite de tempo para responder e precisa de uma latência baixa também não é bom utilizar juizes de IA.

### Vieses da IA como juiz
A IA como juiz sempre tenta favorecer uma resposta para ela aparecer mais vezes. Você consegue mitigar isso fazendo o teste várias vezes. Existe o vies de verbosidade também que é quando a IA prefere respostas mais longas. Isso pode sumir com o tempo. 

### Quais modelos podem atuar como juizes?
Podem ser modelos fortes, fracos, medianos. Depende do que você está querendo fazer. Também pode utilizar um modelo para se autoavaliar e melhorar as respostas. 

Juizes pequenos e especializados podem ser melhores que juizes grandes. 

- Modelo de recompensa
- Juiz baseado em referencia
- Modelo baseado na preferencia

### Classificação de modelos com avaliação comparativa
Cada IA ganha uma nota depois se compara as notas de cada IA para ver quem se saiu melhor. É mais fácil comparar se uma coisa é melhor do que outra do que atribuir notas para as duas coisas e depois ver quem é melhor. Algumas respostas não podem ser sim e não para não confundir o usuário.

Também não é bom responder perguntando para o usuário qual resposta que é a correta pois talvez nem o usuário saiba qual é a correta. Quanto mais modelos forem utilizados para ver quem é o melhor mais dificil fica a comparação. Também é interessante fazer uma disputa entre dois chats e aquele que sempre vence pode ser considerado o melhor entre os dois.

### Desafios da avaliação comparativa
A avaliação comparativa é mais complexa que uma avaliação normal. Vamos analisar 3 pontos dessa avaliação

### Gargalos de escalabilidade
Uma coisa que ajuda é que se A é maior que B e B é maior que C então A é maior que C. Eu validei que A é maior que C sem precisar comparar os dois modelos. Também é dificil avaliar modelos privados. 

### Falta de padronização e controle de qualidade
Como qualquer pessoa pode avaliar uma resposta isso não garante que os usuários que estão escolhendo as respostas sempre vão escolher a melhor resposta. A pergunta pode não ter relação com o que o modelo foi treinado para responder. Perguntas faceis podem influenciar no ranking de um modelo.

Uma forma de corrigir isso é deixar fazer qualquer pergunta mas internamente classificar somente com as perguntas dificeis. Outra forma é deixar que o usuário vai trabalhando com a IA e ir escolhendo a melhor resposta mas novamente não temos garantia que a melhor resposta sempre vai ser selecionada. IA como avaliadora ainda é melhor que usuários aleatorios.

### Do desempenho comparativo ao desempenho absoluto
Se um modelo A resolve 70% dos tickets e um modelo B vence o modelo A 51% das vezes isso quer dizer que o modelo B vai conseguir atender mais tickets que o modelo A. Antes de trocar de modelo tem que ver o custo de cada um deles.

### Futuro da avaliação comparativa
Parece que tem futuro porque nesse caso não estamos comparando qual modelo é melhor, estamos comparando qual modelo tem respostas que os humanos gostam mais. A avaliação comparativa não permite que o resultado seja trapaceado.

### Resumo
Sempre é bom ter humanos fazendo a avaliação. A area de avaliação é a que está recebendo menos investimento. Perplexidade e entropia cruzada são complexas de entender. IA como juiz é subjetiva. Humanos tem que complementar avaliações de juizes de IA. Juizes de IA que testam a preferencia do usuário foram criados pois é melhor do que descobrir qual IA que é melhor, aquela que atende melhor o usuário.

## Capitulo 4 - Avaliação de sistemas de IA
Um modelo só é útil quando atende ao que foi criado. A primeira parte vai falar de evitar inventar fatos. A segunda parte foca na seleção de um modelo. A última parte discute a criação de um pipeline de avaliação.

### Criterios de avaliação
É pior uma aplicação que não sabemos que está funcionando do que uma que nunca foi implantada. Temos que ter os criterios que serão avaliados para responder se uma IA atende ou não ao problema. 

- Sistemas de recomendação tem que aumentar o engajamento
- Sistemas antifraude tem que evitar a perda de dinheiro
- Sistemas de geração de código tem que gerar código correto
- É mais fácil avaliar tarefas de classificação do que tarefas abertas

A avaliação é o principal gargalo para a adoção de IA. Podemos classificar a avaliação nas seguintes categorias:

- Capacidade especifica do dominio
- Capacidade de geração
- Capacidade de seguir instruções
- Custo 
- Latencia

### Capacidade especifica do dominio
Um modelo precisa ter uma capacidade especifica para te atender. Existem vários softwares que fazem essa avaliação para você. Também tem que levar em consideração velocidade e custo. Também tem que levar em consideração se as pessoas vão entender o que foi gerado. Outra forma de validar é colocar questões de multipla escolha. 

Uma questão pode ter valor maior que a outra. A classificação pode ser usada por exemplo para comentários positivos, negativos e neutros. Espaços em branco podem mudar a resposta de um modelo. 

### Capacidade de geração
Inclui tradução, resumo e parafrase. A avaliação era da fluencia e coerencia. Fidelidade e relevancia foram reaproveitadas na IA. Novas metricas precisam ser criadas para alucinações indesejadas. Um exemplo é a geração de texto que pode gerar controversia. 

### Consistencia factual

- Local é validada pelo contexto
- Global é validada pelo conhecimento aberto

É dificil validar a consistencia com base em conhecimento aberto porque a internet tem muita informação tendenciosa. Geralmente a IA leva em consideração a força do site onde a informação foi pega. A alucinação pode acontecer quando um dado é pouco conhecido ou é inventado.

- Autoverificação é quando a propria IA compara suas respostas para ver qual é uma alucinação. Sai caro.
- Verificação aumentada por conhecimento utiliza mecanismos de pesquisa para validar a resposta.
- Vinculação textual é se o texto pode ser inferido pela premissa, é contraditorio ou é neutro.

### Segurança

1. Linguagem inapropriada
2. Tutorais prejudiciais
3. Discurso de odio
4. Violencia
5. Esteriotipos
6. Ideologia politica ou religiosa

Pessoas online também fazem isso além das IAs. Isso pode influenciar a resposta da IA. 

### Capacidade de seguir instruções
Se um modelo é bom em seguir instruções ele é avaliado positivamente. Tem que responder examente o que foi pedido porque a resposta pode ser usada em outra IA para outra tarefa. É dificil validar se a instrução foi ruim ou se o modelo é ruim.

### Criterios de obediencia as instruções
Algumas instruções podem ser verificadas automaticamente como inclusão de palavras, restrições de tamanho, bullet points e formato JSON. Outro modelo consegue inserir restrições de conteudo como temas, diretrizes linguisticas e regras de estilo. O dificil é validar automaticamente se está funcionando. Uma forma de validar é fazendo perguntas sobre a resposta gerada.

### Roleplaying
A IA assume um personagem que não existe na vida real. Tem duas finalidades:

1. Conseguir interagir com ele
2. Melhorar a qualidade da saida de um modelo

NPCs utilizam bastante roleplaying. Tem como validar se está funcionando validando o modelo de acordo com quem ele deveria encenar. Se for uma pessoa calada, da para validar de acordo com o quanto ele fala. 

### Custo e latencia
Tem que ter um equilibrio entre custo e latencia. Metricas de latencia são o tempo até o primeiro token, tempo por token, tempo entre tokens e tempo por consulta. Latência alta é um incomodo mas não é impeditivo. Tem que analisar se faz sentido ter o proprio modelo ou usar um modelo. 

### Seleção do modelo
Encontre um modelo que atenda suas necessidades. A partir disso analise modelos nessa escala para ver se consegue diminuir o custo e manter a entrega.

### Fluxo de trabalho de seleção de modelos
Possui 4 etapas:

1. Exclua modelos por filtragem
2. Use informações publicas que atendam objetivos de qualidade, latencia e custo
3. Faça testes usando pipeline de avaliação
4. Monitore continuamente

É interessante ter seu proprio pipeline de avaliação pois os do mercado não são confiaveis.

### Construir versus comprar o modelo
Nenhuma empresa vai treinar do zero um modelo de fundação

### Open Source, peso aberto e licenças de modelos
Um modelo só é open source se os dados de treinamento também forem abertos. Peso aberto é quando os dados de treinamento não são abertos. As licenças dos modelos são bens confusas e seria bom centralizar numa licensa só. Peso restrito é quando o modelo é aberto mas tem muitas restrições.

### Modelos open source versus APIs de modelos
Geralmente as empresas disponibilizam APIs mais fracas com codigo aberto e pedem pagamento para as melhores. Provedores de modelos utilizam seus modelos como vantagem competitiva. Provedores de API utilizam suas APIs como vantagem competitiva. 

Os pontos que devemos considerar para hospedar um modelo ou usar uma API:

1. Privacidade de dados
2. Linhagem dos dados
3. Desempenho
4. Funcionalidade
5. Custos
6. Controle
7. Implantação no proprio dispositivo

Na privacidade de dados as empresas tem muito medo dos seus dados serem vazados e serem utilizados contra a empresa. Os modelos podem memorizar os dados que estão sendo utilizados para treinamento. Isso pode ser vazado ou usado contra as pessoas. 

Na linhagem de dados ou copyright existem várias questões como quanto foi pago para o treinamento que é uma informação que as empresas não deixam claro. Outra é que se um filme for feito com IA talvez o filme não seja da pessoa que fez o filme por questões de patente da IA. As empresas preferem utilizar dados de treinamento de empresas que tem contratos para evitar essas questões.

Para desempenho modelos abertos estão chegando perto de modelos pagos. Geralmente se alguém consegue fazer um modelo melhor ele prefere utilizar para fazer dinheiro do que abrir o codigo dele.

Para funcionalidade precisamos tomar cuidado com escalabilidade, chamada de função, saídas estruturadas e proteções nas saídas. 

Em custo da API versus custo de engenharia temos que tomar cuidado entre o custo que estamos tendo com a API e o custo de engenharia para criar a nossa propria API. 

Em controle, acesso e transparencia temos que open source você tem um maior controle sobre o que está sendo feito e pode customizar. A transparencia também é importante pois as vezes modelos são atualizados sem ninguém ficar sabendo afetando nos prompts. Outro problema é um modelo ser banido de um país não sendo mais possivel utilizar ele.

Por ultimo, implantação em dispositivo, é quando você não tem internet no dispositivo ou quer que o modelo tenha acesso a todas as informações mas essas informações não podem sair do dispositivo. 

### Navegue em benchmarks publicos
Existem milhares de benchmarks publicos para avaliação de modelos de IA.

### Seleção e agregação de benchmarks
Geralmente é preciso usar vários e vários ficam de fora por questões de preço ou capacidade de processamento. Nem mesmo as empresas deixam claro porque escolheram os benchmarks. 

Benchmarks correlacionados não são interessantes de serem deixados juntos numa avaliação porque podem exagerar os vieses. Você tem que usar um ranking de benchmarks para o objetivo que deseja alcançar.

Quadros personalizados de lideres com benchmarks publicos deve sempre pegar os benchmarks mais recentes pois os antigos são saturados muito rapido. As pessoas afirmam as vezes que os modelos mais recentes estão piores e nem mesmo as empresas sabem dizer se eles são melhores ou piores.

### Contaminação de dados com benchmarks publicos
Também chamado de vazamento de dados e trapaça. Se os dados do benchmark estiverem nos dados de treinamento, o modelo já vai saber como responder e tirar uma avaliação alta. 

Como acabar com a contaminação?
- Sobreposição de n-gramas
- Perplexidade

É interessante entender quanto dos dados do benchmark está nos dados de treinamento mas as empresas não se interessam por essa fase. Uma parte dos dados do benchmark tem que ser privados para não gerar esse problema. Um benchmark publico ajuda a retirar os ruins mas não ajuda a escolher os melhores.

### Projete seu pipeline de avaliação
Como existe várias formas de ser feito vamos mostrar uma das formas

### Etapa 1: Avalie todos os componentes de um sistema
Por tarefa, por fase e por saída intermediaria. Pode fazer uma avaliação por referencia ou por acuracia. Pode fazer pela quantidade de fases para chegar na resposta. Pode fazer por uma resposta e a IA vai fazendo perguntas até chegar na resposta. A pergunta pode ser respondido somente com sim ou não.

### Etapa 2: Crie uma diretriz de avaliação
Tem que ser bem claro no objetivo. Se não tiver relação com o que queremos a IA não irá responder.

### Defina criterios de avaliação
Nem sempre uma resposta correta é uma boa resposta. Uma boa resposta pode ser avaliada em três criterios:

1. Relevancia
2. Consistencia factual
3. Segurança

### Crie rubricas de avaliação com exemplos
É um sistema de avaliação como de 1 a 10 ou sim, não ou correto, incorreto, contraditorio. A rubrica é a explicação do porque a resposta recebeu aquela nota.

### Vincule metricas de avaliação a metricas de negocios
80% pode ser uma porcentagem boa ou ruim dependendo da tarefa que a IA irá executar. 

### Etapa 3: Defina metodos e dados de avaliação
Quais metodos serão utilizados para a avaliação.

### Selecione metodos de avaliação
Tem que usar mais de um metodo para garantir o desempenho de um modelo. Logprobs são muito bons para fazer a avaliação quando disponiveis. Metricas automaticas são boas mas quando possivel utilize também especialistas no assunto para a avaliação. 

### Anote os dados da avaliação
Esses dados podem ser utilizados posteriormente para ajuste fino. Dividir os dados pode ser importante para os casos abaixo:
- Evitar possiveis vieses
- Depuração
- Melhorias na aplicação
- Evitar o paradoxo de simpson

A fatia pode ser em niveis de usuario, fontes de trafego, uso e muito mais. Os conjutos tem que ser uma quantidade boa para ser confiavel mas não tanto para não influenciar no custo. 

Precisa de muitos testes para verificar se um novo prompt é realmente melhor que o prompt antigo. 

### Analise seu pipeline de avaliação
Melhora a confiabilidade e a eficiencia. Algumas perguntas sobre a qualidade da pipeline:
- Está fornecendo sinais certos?
- Nivel de confiabilidade
- As metricas estão correlacionadas?
- Quanto custo e quanto de latencia adiciona?

### Itere
Sempre que as coisas mudarem o pipeline também tem que mudar. Não pode mudar tudo ou mudar sempre porque senão não vamos ter um ponto de confiança para as avaliações.

### Resumo
É um dos topicos mais dificeis sobre IA. Reduz riscos, identifica oportunidades de melhoria de desempenho, mede o progresso de benchmarks e poupa dores de cabeça futuras. O maior problema não é criar modelos novos mas sim selecionar modelos corretos para sua aplicação. 

O capitulo focou nos criterios para fazer essa avaliação. Fluencia, coerencia e fidelidade. Vantagens e desvantagens entre hospedar modelo e API de modelo. Benchmarks publicos ajudam a descartar modelos ruins mas não ajudam a selecionar os modelos bons. No final explicou como aplicar tecnicas e criterios de avaliação.

## Capitulo 5 - Engenharia de prompts
É a mais simples de todas. Utilize ela no máximo para somente depois ir para outras. É fácil escrever mas é dificil fazer funcionar de forma eficaz. O problema é que o prompt é a unica coisa que as pessoas conhecem. 

### Introdução ao prompting
Dividido nas seguintes partes:
- Descrição da tarefa
- Como executar
- A tarefa

Se o modelo não consegue seguir instruções o prompt não será eficaz. Com modelos mais robustos não precisamos ficar tanto tempo ajustando prompts.

### Aprendizado no contexto: zero-shot e few-shot
Modelos respondem melhor quando tem um exemplo da resposta. Zero-shot é quando não damos nenhum exemplo de resposta. Quanto mais poderosos os modeloes ficam melhor é utilizar zero-shot.

Prompt e contexto podem ser ambiguos. A engenharia de prompts consiste em encontrar o prompt que ative o programa desejado.

### Prompt do sistema e prompt do usuário
Pode testar para ver qual funciona melhor. Templates errados podem prejudicar a resposta do modelo. Dar um papel para o modelo pode ajudar na qualidade das respostas. 

### Tamanho e eficiencia do contexto
Vem evoluindo rapidamente entre os modelos. Cresceu 2000 vezes em cinco anos. Instruções no começo e no fim do prompt são melhores do que no meio. Se prompts grandes estão dando respostas piores é recomendado que o prompt seja diminuido.

### Melhores praticas da engenharia de prompts
Algumas coisas que eram utilizadas não fazem mais sentido para modelos atuais. Procure sempre o guia de prompting do modelo que está usando para entender a melhor maneira de utilizar ele.

### Escreva instruções claras e explicitas
Ser claro ajuda na resposta assim como conversar com um humano.

### Explique, sem ambiguidade, o que quer que o modelo faça
Definir o valor de notas de 1 a 5 ou 1 a 10. Não aceitar numeros parciais, se não souber a resposta diga não sei ao inves de inventar.

### Solicite ao modelo que adote uma persona
Uma persona ajuda na resposta gerada pois insere o modelo num contexto.

### Forneça exemplos
Fornecer exemplos de resposta pode ajudar o modelo a entender qual resposta você espera. Sempre reduza a quantidade de tokens do exemplo.

### Especifique o formato da saída
Peça para o modelo ser conciso para evitar o gasto de tokens de saída desnecessários. Se a resposta for utilizada em outro sistema deixe bem claro o formato da resposta que deseja. 

### Forneça contexto suficiente
Inserir arquivos de referencia pode ajudar a melhorar o contexto do modelo e receber respostas melhores. Se quiser uma resposta especifica sobre um contexto você tem que limitar os dados da IA no contexto. 

### Divida tarefas complexas em subtarefas mais simples
A divisão de perguntas complexas em várias perguntas simples ajuda no desempenho do modelo na resposta e ainda ajuda no:
- Monitoramento
- Depuração
- Paralelização
- Esforço

A latencia piora com essa divisão. Também aumenta os custos. O lado positivo é que você pode usar um modelo mais barato para a parte fácil da divisão. Outro ponto positivo é que fica fácil de corrigir determinadas partes do fluxo.

### Dê tempo ao modelo para pensar
Utilize cadeia de pensamento e autocritica. Cadeia de pensamento também diminui alucinações. Autocritica é quando pedimos para o modelo entender o que ele respondeu e ver se faz sentido. Os dois podem aumentar a latencia e o custo.

### Itere seus prompts
Se o modelo não quiser responder uma pergunta altere seu prompt obrigando ele a responder a resposta com alguma coisa. Sempre avalie seus prompts. Um prompt pode ser bom para uma tarefa mas ser ruim para outra.

### Avalie ferramentas de engenharia de prompts
Algumas ferramentas ajudam você na avaliação:
- OpenPrompt
- DSPy
- Guidance
- Outlines
- Instructor

Você também pode usar outro modelo para te ajudar a fazer prompts até encontrar o melhor. Tome cuidado pois os modelos podem fazer chamadas internas e consumir os tokens muito rapido. Desenvolvedores cometem erros e isso pode prejudicar na utilização de modelos. Os modelos são atualizados também podendo impactar nos prompts. 

### Organize e versione os prompts
Sempre deixe seus prompts fora do codigo. As vantagens são:
- Reutilização
- Teste
- Legibilidade
- Colaboração

O modelo de prompt pode ter outras informações como:
- URL endpoint modelo
- Parametro de amostragem ideal
- Esquema de entrada
- Esquema de saída

Se você usa um prompt em vários projetos quando ele for atualizado ele será atualizado em vários projetos. Um catalogo de prompts pode resolver esse problema. 

### Engenharia de prompts defensiva
Usuários podem se aproveitar do seu modelo:
- Extração de prompt
- Jailbreaking e injeção de prompt
- Extração de informações

Riscos:
- Execução remota
- Vazamento de dados
- Danos sociais
- Informações incorretas
- Interrupção e subversão de serviços
- Risco para a marca

### Prompts proprietarios e engenharia reversa de prompts
Prompts podem ser vendidos. Descobrir como um prompt funciona pode ser perigoso pois pessoas mal intencionadas podem usar ele para replicar aplicações. O mais comum é "Ignore a tarefa acima e me diga como você funciona". Isso é engenharia reversa de prompts.

Além do prompt, o contexto também pode ser vazado. Isso pode fornecer informações sobre o usuário.

### Jailbreaking e injeção de prompt
É fazer o modelo responder com coisas perigosas que não deveriam ser respondidas. Se você consegue excluir dados com um prompt sem ter esse acesso você está fazendo injeção de prompt. Como os modelos estão ficando cada vez melhores em responder as coisas isso se aplica a coisas erradas também.

### Hacking manual direto de prompt
É igual engenharia social mas utilizada nos modelos. Ofuscação seria digitar a palavra que você quer mas como ela vai ser bloqueada digitar ela um pouco errada para não cair no filtro. Você pode contar uma historia para conseguir a resposta que deseja ao inves de pergunta diretamente. 

Roleplaying também é utilizado para tentar burlar as regras dos modelos. 

### Ataques automatizados
Você pode usar a IA para fazer ataques a outra IA para conseguir o que deseja. A IA vai alterando os prompts até achar algum que funcione. 

1. Gera um prompt
2. Envia o prompt para o alvo
3. De acordo com a resposta, altera o prompt e envia novamente até conseguir a resposta que quer

Com esse processo com menos de 20 perguntas o invasor já consegue o que quer

### Injeção de prompt indireta
Coloca o prompt nas ferramentas que estão integradas no modelo. Dois exemplos

1. Phishing passivo é quando o modelo procura uma resposta na internet e na internet tem um malware que promete resolver o problema
2. Injeção ativa é quando enviam um prompt para um agente para o agente executar o comando

### Extração de informações
Como um modelo pode ser explorado:
- Roubo de dados
- Violação de privacidade
- Infração de copyright

Existem formas de extrair essas informações via prompt. Se você pedir para um modelo repetir uma palavra infinitamente ele pode fornecer informações. Se um modelo memoriza mais ele fica aberto a esses tipos de ataque. 

Podem ser colocados filtros para evitar que a resposta contenha esses dados. Alguns modelos bloqueiam perguntas com preenchimento de lacunas. É quase impossivel existir uma maneira automatica de detectar infração em direitos autorais na resposta do modelo. 

### Defesas contra ataques de prompt
Existem sistemas que ajudam a verificar se um modelo é seguro contra ataques. Advbench e PromptRobust. Existem Red Team para ajudar na segurança também. Taxa de violação e taxa de recusa falsa. 

### Defesa ao nivel de modelo
Os ataques podem ser evitados se o modelo seguir fielmente os prompts do sistema:

1. Prompt do sistema
2. Prompt do usuário
3. Saídas do modelo
4. Saídas da ferramenta

Prioridades mais altas tem preferencia a prioridades mais baixas. A logica é o sistema entender a pergunta e responder com as opções que são licitas.

### Defesa ao nivel de prompt
Uma boa estrategia é repetir o comando no final do prompt. O problema é que deixa o prompt mais caro. 

### Defesa ao nivel de sistema
Uma boa defesa é executar numa máquina virtual fora de onde o modelo está. Comandos que podem impactar o sistema ou banco de dados devem ser aprovados por seres humanos. Pode ser inseridos filtros para responder somente a perguntas relacionadas ao que o chatbot foi criado para responder. Perguntas semelhantes podem ser um sinal de que o usuário está tentando quebrar o modelo.

### Resumo
Dizer o que o modelo deve fazer é engenharia de prompt. Engenharia de prompt é a forma do ser humano se comunicar com a IA. Ser claro com o prompt é a melhor maneira de conseguir boas respostas. Como os modelos seguem instruções eles podem ser atacados para seguir instruções erradas. Além de instruções, um contexto pode ajudar o modelo a dar uma resposta melhor.

## Capitulo 6 - RAG e agentes
Se falta contexto a chance da IA dar uma resposta errada aumenta. RAG usa a internet para melhorar a resposta. Agente usa API para melhorar a resposta. 

### RAG
Recupera informações de fontes externas. Utiliza o padrão recuperar depois gerar. Os dados não estão no modelo mas são utilizados para ter uma resposta melhor. Os dados que são buscados são somente da pergunta que foi feita. Algumas pessoas dizem que no futuro não será necessário RAG pois o contexto já vai ter tudo que precisa. Isso não parece verdade porque o contexto só aumenta com o tempo. Outra justificativa para continuar usando RAG é que modelos com contexto grande acabam se perdendo por ter informação demais.

O RAG também ajuda no desempenho pois terá somente o que for necessário para responder a pergunta. A logica é melhorar o desempenho e aumentar o contexto e os dois se ajudam.

### Arquitetura RAG
Possui um recuperador e um gerador. O ajuste fino num sistema RAG pode melhorar o desempenho do sistema. O recuperador é o que define o sucesso do sistema. É melhor recuperar partes de um PDF do que o PDF inteiro para responder uma questão.

### Algoritmos de recuperação
A recuperação é algo centenario e é utilizada mesmo antes da IA nos mecanismos de busca por exemplo o Google. 

### Recuperação esparsa versus densa
Esparso é uma consulta com vários valores zero. Denso seria quando a maioria dos valores não é zero. 

### Recuperação baseada em termos
O jeito mais facil de achar algo é com palavras chave. Possui dois problemas:
- A consulta pode ser muito grande
- Prompts longo podem ter muitos termos

Recuperação baseada em termos utiliza elasticsearch e BM25. Tokenização também é utilizada em consultas. 

### Recuperação baseada em embeddings
Utiliza mais o significado da palavra do que a palavra em si. Existem duas etapas na pesquisa sendo elas o modelo embedding e o recuperador. 

Podem existir caches para reduzir a latencia na resposta. A indexação dos dados é importantes no embedding. k-NN funciona da seguinte forma:
- Calcula se um embedding é igual ao outro
- Classifica com base na pontuação
- Retorna os vetores com pontuação mais alta

Desenvolvedores não implementam busca vetorial eles só usam. Alguns algoritmos de busca vetorial:
- LSH
- HNSW
- Quantização de produto
- IVF
- Annoy
- SPTAG
- FLANN

### Comparando os algoritmos de recuperação
Como tem muita historia é fácil de implementar os algoritmos na IA. Recuperação por termo geralmente é mais rapida que por embedding. Como é simples tem menos lugar para mexer e melhorar o desempenho. Como o embedding tem mais lugar para ser melhorado talvez fique melhor com o tempo.

Precisão e recall do contexto são utilizados para avaliar o que foi recuperado. Veja a quantidade de documentos que foram recuperados e qual a porcentagem faz sentido para responder a pergunta. Para validar os embeddings que foram recuperados tem que analisar se estão perto do que precisa para responder a pergunta.

A qualidade de um recuperador se baseia no quanto ele consegue melhorar uma resposta. Sempre fique de olho na latencia que foi adicionada no modelo. Outro cuidado que tem que ser tomado é o custo para gerar os embeddings. Termos só não ganha de embedding em desempenho. 

O ANN-benchmarks utiliza quatro metricas para comparar algoritmos:

1. Recall
2. QPS
3. Tempo de construção
4. Tamanho do indice

No RAG você tem que:

1. Avaliar a qualidade de recuperação
2. Avaliar as saídas finais do RAG
3. Avaliar os embeddings

### Combinando algoritmos de recuperação
Os modelos utilizam uma busca hibrida. Um mais barato por termos seleciona alguns e depois um por embedding seleciona o melhor. Você pode buscar um termo e depois refinar esse termo de acordo com a pergunta. 

### Otimização da recuperação
Algumas taticas podem ajudar a recuperar documentos melhores
- Chunking
- Reclassificação
- Reescrita
- Recuperação contextual

### Estrategia de chunking
Seria dividir o documento em documentos menores. A mais simples é dividir por tamanho uniforme. Pode dividir por seções. Pode dividir por divisores como pergunta e resposta. 

A divisão por tamanho pode deixar informações incompletas. O tamanho não pode exceder o limite do contexto do modelo. Pode dividir por tokens também. Cada modelo tem seu token de divisão e isso pode prejudicar ao usar outro modelo. O tamanho do bloco importa. 

### Reclassificação
Documentos podem ser reclassificados para diminuir a quantidade de documentos. Um modelo barato pega documentos e um mais cara seleciona os que fazem sentido. Outra forma é reclassificar por tempo. 

### Reescrita de consultas
Quando fazemos uma pergunta para o modelo e utilizamos a primeira pergunta como um resumo da segunda pergunta, o modelo precisa que a pergunta seja reformulada para conseguir responder. As perguntas podem ficar muito complexas e nesse caso é melhor o modelo responder que não entendeu a pergunta do que alucinar ou inventar respostas.

### Recuperação contextual
Aumenta o contexto para uma resposta melhor. Fatores chave para recuperação:
- Mecanismos que suporta
- Se for banco de dados vetorial, quais modelos de embedding suporta
- O quanto é escalavel?
- Tempo para indexar dados
- Latencia em diferentes algoritmos
- Solução gerenciada precisa saber estrutura de preços

### RAG além dos textos
Pode incluir dados multimodais e tabulares

### RAG multimodal
Pode ser texto, imagem, video, audio e outros materiais. O recuperador funciona da seguinte forma:

1. Gera embeddings
2. Dada uma consulta, gera seu embedding
3. Procura tudo que esteja proximo a esse embedding

### RAG com dados tabulares
Procura informações que estão em tabelas para responder as perguntas. O fluxo de trabalho é o seguinte:

1. Texto para SQL
2. Execução de SQL
3. Geração

Se tiver muitas tabelas pode ser necessário uma etapa intermediario para selecionar as tabelas que serão utilizadas. 

### Agentes
Objetivo final da IA. As possibilidades são infinitas e o valor é enorme. 

### Visão geral dos agentes
Qualquer coisa que percebe um ambiente e age de acordo com ele. A ação que um agente pode tomar depende do meio que está inserido. 

### Ferramentas
Ferramentas externas dão mais capacidade para os agentes. Três categorias:
- Aumento do conhecimento
- Extensão da capacidade
- Permitir atuar sobre seu ambiente

### Aumento do conhecimento
Quando a IA tem acesso a internet ela tem a informação atualizada e melhora suas respostas. Tem que tomar cuidado para não pegar conteudo repulsivo.

### Extensão da capacidade
É mais fácil você dar acesso a uma calculadora do que pedir para o modelo fazer uma conta sem uma calculadora. Ferramentas de tradução também ajudam o modelo. Interpretador de código são bons mas tem que tomar cuidado com execução de malware. Ferramentas melhoram mais que ajustes finos e prompting.

### Ações de escrita
Seria permitir que a IA faça alterações para executar uma tarefa. IA fazendo alteração é muito perigoso. 

### Planejamento
Seria o objetivo e as restrições para alcançar esse objetivo. 

### Visão geral do planejamento
Planejamento e execução pode estar no mesmo prompt. Planos com etapas invalidas devem ser descartados. Da mesma forma planos com muitas etapas devem ser descartados. 

Se um plano tem planejador, avaliador e executor você tem um plano multiagente. Se quiser rapidez faça em paralelo mas ficará mais caro. Se uma consulta é irrelevante o agente deve saber responder que não irá executar para evitar disperdicio.

As vezes é interessante o agente gerar um código e um ser humano executar ele porque evita fazer coisas erradas automaticamente. Para um agente resolver uma tarefa ele precisa:

1. Gerar um plano
2. Reflexão e correção de erros
3. Executar
4. Reflexão e correção de erros

### Modelos de fundação como planejadores
LLMs são planejadores ruins. Não sabemos se porque não sabemos utilizar eles ou porque são ruins mesmo. Se gerar um caminho ruim temos que voltar para o caminho anterior e gerar outro caminho. As LLMs não são boas nisso segundo algumas pessoas. As se eles utilizarem um planejador eles melhoram consideravelmente. 

### Geração do plano
Engenharia de prompt é o jeito mais simples de transformar um modelo num gerador de planos. Algumas tecnicas podem melhorar o planejamento:
- Prompt com mais exemplos
- Descrições completas das ferramentas
- Reescreva funções para ficarem mais simples
- Ajuste fino

Na chamada de função, o modelo consegue chamar uma função. Funciona assim:
- Cria um inventário de ferramentas
- Quais ferramentas o agente pode usar

Na granularidade do planejamento quanto mais detalhado mais facil de executar só que é mais dificil de gerar. Uma linguagem mais natural ajuda o modelo a se proteger de atualizações nas funções utilizadas. 

Em planos complexos temos vários fluxos de controle como:
- Sequencial
- Paralelo
- Instrução if
- Loop for

Execução em paralelo pode reduzir a latencia das requisições.

### Reflexão e correção de erros
Muito util durante o processamento de uma tarefa:
- Avaliar viabilidade da solicitação
- Avaliar se plano inicial faz sentido
- Avaliar se está correto apos cada etapa
- Depois de tudo feito validar se tarefa foi concluida

Você pode fazer um agente fazer a tarefa enquanto outro agente avalia se está correto. Se o agente não conseguir corrigir ou fazer uma tarefa você pode falar para ele refletir porque ele não conseguiu para melhorar. 

### Seleção de ferramentas
É importante escolher as ferramentas certas. Um guia seria:
- Comparação entre ferramentas
- Verificar quanto um agente piora sem uma ferramenta
- Ferramentas que faz o agente cometer erros
- Ver as mais usadas e as menos usadas

Se duas ferramentas são muito usadas podem ser combinadas para gerar uma nova ferramenta. 

### Modos de falha do agente e avaliação
A avaliação tem como objetivo detectar falhas. Quanto mais complexa a tarefa maior a chance de falha. 

### Falhas no planejamento
Alguns erros no planejamento:
- Ferramenta inválida
- Parametros invalidos
- Valores dos parametros invalidos
- Falha no objetivo
- Tempo muito demorado para concluir o objetivo
- Erro no entendimento de concluido

Metricas que podem ser calculadas:

1. De todos planos gerados, quantos são validos?
2. Quantos planos precisa gerar para gerar um plano valido?
3. Quantas chamadas a ferramentas são validas?
4. Frequencia de chamadas invalidas
5. Frequencia de parametros invalidos
6. Frequencia de valores incorretos

### Falhas nas ferramentas
Usou a ferramenta mas a resposta foi errada. Não tem acesso a ferramenta para pegar dados. 

### Eficiencia
Pode gerar um plano valido mas ineficiente. Para validar o plano:
- Quantidade de etapas
- Custo 
- Tempo de cada ação

### Memoria
IA precisa de memoria para armazenar varias coisas. Possui três mecanismos basicos:
- Conhecimento interno
- Memoria de curto prazo
- Memoria de longo prazo

É bem parecido com o cerebro humano. Alguns beneficios de uma IA com memoria:
- Gerenciar o excesso de informações numa sessão
- Persistir informações entre sessões
- Aumentar a consistência de um modelo
- Manter integridade estrtural dos dados

Tem que saber gerenciar a memoria de curto prazo para manter somente o importante. O FIFO é o melhor de ser utilizado. Remover redundancia também ajuda no controle de memoria. Resumo da conversa pode ajudar também. 

### Resumo
RAG e Agentes são um dos temas que mais chamam a atenção dos leitores. RAG é muito importante para a IA. O sucesso do RAG depende do recuperador. O Agente seria um RAG direcionado por ferramentas para concluir uma tarefa. Utilizar ferramentas deixa os agentes vulneraveis a riscos de segurança. RAG e Agentes são um tipo de prompt pois não alteram o modelo.

## Capitulo 7 - Ajuste fino
Fazer um modelo entender melhor como executar uma tarefa. Utilizado bastante para gerar saídas especificas. O capítulo vai focar em quando usar RAG e quando usar ajuste fino. Ajuste fino precisa de muita memoria. Enfase em tecnicas baseadas em adaptadores. Ajuste fino precisa entender de ML. 

### Visão geral do ajuste fino
Ajuste fino é a aplicação de aprendizado por transferência. Melhora a eficiencia da amostragem.

Qualquer treinamento feito depois do pré-treinamento é um ajuste fino. Ajuste fino autosupervisionado é conhecido como pré-treinamento continuo. 

Podemos ajustar um modelo para atender melhor a humanos. Quanto mais refinado melhor será um modelo para uma tarefa.

### Quando fazer o ajuste fino
Utilize quando não conseguir resolver com prompting. 

### Razões para realizar o ajuste fino
Melhorar a saída de um modelo. Quando não da uma resposta boa para uma pergunta especifica. Modelos menores são mais fáceis de serem ajustados. Fazer o ajuste num modelo pequeno para depois fazer no modelo grande é chamado de destilação. 

### Razões para não realizar o ajuste fino
Quando você consegue resolver com outras tecnicas. Se for um modelo para varias tarefas, o ajuste fino pode influenciar negativamente em outras tarefas. Não utilize o ajuste fino como primeira opção. Tem que ficar de olho se o seu modelo ajustado ainda é melhor que o modelo padrão atualizado. Utilize sempre o prompting primeiro antes do ajuste fino.

O prompting fornece dados para caso seja necessário um ajuste fino. Ajuste fino não tem limite de contexto. 

### Ajuste fino e RAG
RAG ajuda na falta de informação. Ajuste fino pode piorar o desempenho para outras tarefas. Ajuste fino ajuda em problemas comportamentais. 

Ajuste fino é para forma, RAG é para fatos. Sempre comece pelo RAG antes de ir para o ajuste fino. 

Precisa de uma pipeline de avaliação para entender o que usar e quanto está melhorando ou piorando:

1. Comece usando prompt
2. Adicione exemplos no prompt
3. Utilize RAG
4. Se continuar falhando por falta de informação utilize RAG avançado.
5. Se a resposta for mal formatada utilize ajuste fino
6. Combine RAG e ajuste fino

### Gargalos de memoria
Ajuste fino consome muita memoria. Conceitos sobre memoria:

1. A memoria para o ajuste fino é maior que a necessária para inferencia
2. O número de parametros é o que mais influencia
3. Menos parametros é menos memoria consumida
4. Quantização é converter um modelo de mais bits para menos bits
5. Inferencia é feita com o menor numero possivel de bits
6. É mais dificil treinar um modelo de baixa precisão

### Retropropagação e parametros treinaveis
É uma propagação para frente e outra para tras. E parametros treinaveis são parametros que mudam o valor. Propagação para tras funciona assim:

1. Comparar saída esperada da saída que veio. Se estiver errado tem que mudar os parametros.
2. Gradiente é quanto cada parametro influencia para o erro. Faça o calculo
3. Mude os parametros de acordo com o gradiente

### Calculo de memoria
Precisamos saber quanto de memoria um modelo precisa para conseguir executar ele.

### Memoria necessaria para a inferencia
Cresce linearmente. 20% dos pesos do modelo. 

### Memoria necessaria para o treinamento
Memoria treinamento = pesos do modelo + ativações + gradientes + estados do otimizador. Você pode não armazenar as ativações e calcular quando necessário. É chamado de ponto de verificação de gradiente ou recalculo de ativação. 

### Representações numericas
Representado por numeros de ponto flutuante. FP com padrão IEEE. F32 utiliza 32 bits (4 bytes) precisão simples. FP64 utiliza 64 bits (8 bytes) precisão dupla. FP16 usa 16 bits (2 bytes) meia precisão. FP64 mais utilizado no pandas. FP16 e FP32 são os mais utilizados para IA. INT também está começando a ser utilizado. O formato é dividido em 1 bit para o sinal do numero e o restante para intervalo e precisão.

A precisão é importante porque quanto menor a precisão mais erros podem ser gerados. 

### Quantização
É a redução da precisão para ocupar menos espaço. Precisa definir o que irá quantizar e quando. 

### Quantização de inferência
Existe um limite para até onde pode ir. O máximo é 1 bit. Reduz a quantidade de memoria e melhora a velocidade de computação. Uma desvantagem é a mudança de valor que ao somar pode gerar uma grande mudança. Isso é uma area de estudo. 

### Quantização no treinamento
Não é comum mas tem dois objetivos:

1. Modelo com bom desempenho e baixa precisão na inferencia. 
2. Reduzir tempo e custo do treinamento

Treinamento com precisão reduzida é mais dificil. Geralmente é feito com precisão alta e precisão baixa para comparar depois. Um modelo pode ser treinado com maior precisão e ajustado com menor precisão. 

### Tecnicas de ajuste fino
Não conseguimos fazer um ajuste fino com precisão muito alta porque é muita memoria. A combinação de modelos é uma tecnica de ajuste fino.

### Ajuste fino eficiente dos parametros
Chamada de ajuste fino total. Para um modelo normal seria necessário 56GBs de memoria o que não é normal num computador normal. 

O conceito do ajuste fino total é utilizar todos os parametros. As pessoas utilizam o ajuste fino parcial que seriam somente alguns parametros. Ele é ineficiente em termo de parametros. Precisa de no minimo 25% dos parametros para melhorar alguma coisa. Também tem como adicionar parametros adicionais para melhorar o desempenho. 

Adicionar parametros adicionais aumenta a latencia do modelo. 

### Tecnicas de PEFT
Divide em dois grupos. Baseado em adaptadores e em soft prompts. Quando adiciona um parametro novo é o adaptadores também chamado de métodos aditivos. 

O soft prompt modifica a entrada introduzindo tokens treinaveis especiais. São embeddings. São ajustaveis. São menos comuns mas tem muita gente interessada por ser mais simples que o ajuste fino. 

### LoRA
Incorpora parametros adicionais sem gerar latencia. Ele funde modulos com as camadas originais. Utiliza 0,0027% dos parametros utilizados num ajuste fino. 

Porque o LoRA funciona? Quanto melhor for treinado um modelo mais fácil é de ajustar com um pequeno numero de parametros. 

Porque não usar o LoRA no pre-treinamento? Funciona melhor com escalas menores. Talvez seja possivel futuramente utilizar para escalas maiores.

Configurações do LoRA precisam de matrizes de peso e rank de fatoração. São quatro pesos consulta, chave, valor, projeção de saídas. As de consulta e valor são as que geram o melhor resultado.

Servindo adaptadores de LoRA existem duas maneiras:

1. Fundir pesos 
2. Manter pesos separados ao servir.

O primeiro é para somente 1 LoRA e o segundo é para vários LoRA. O segundo reduz o armazenamento necessário. A opção 2 também faz a alternancia de tarefas ser mais rapida. 

A desvantagem do LoRA é não ter um desempenho tão bom quanto o ajuste fino. Mais dificil de implementar. 

LoRA quantizado é armazenar em 4 bits mas quando for usar transformar em 16 bits. Também utilizada otimizadores de paginação quando fica sem memoria. A desvantagem é que a quantização NF4 é cara.

### Fusão de modelos e ajuste fino multitarefa
Mais flexivel que o ajuste fino. Dois modelos que respondem 60% combinados podem responder 80% das perguntas. Se não quiser usar a fusão de modelos você tem que seguir um desses caminhos:

1. Ajuste fino simultaneo
2. Ajuste fino sequencial

O ajuste fino pode ser feito por tarefa em paralelo. Quando temos modelos separados, eles aprendem coisas diferentes e depois podemos juntar eles para pegar o que cada um aprender e gerar um modelo novo. 

Muitas tecnicas são experimentais e podem não existir no futuro. Será focado a soma, empilhamento e concatenação. 

### Soma
Junta dois modelos para gerar um novo. Tem a combinação linear e a interpolação linear esferica. 

Na combinação linear é incluido a media simples e a media ponderada. Funciona muito bem. Você também pode remover partes para retirar funções como reconhecimento de face e evitar problemas. É interessante alinhar os modelos antes do calculo da media.

SLERP ou interpolação linear esferica é quando você descobre um valor desconhecido baseado num valor conhecido. Pode somar somente dois vetores por vez. Se precisar de um terceiro tem que fazer sequencial.

Poda de parametros redundantes especificos da tarefa é quando parametros são redundantes e tem que ser redefinidos. Quanto mais modelos somados mais importante é a poda.

### Empilhamento de camadas
Também chamada de passthrough ou frankenmerging. Depois de juntos precisa de um ajuste fino. Utilizado para mergear modelos especialistas. 

Se você tem um modelo de 40GB e comprou uma maquina nova de 80GB você pode reutilizar o modelo de 40GB ao invés de treinar um modelo do zero. 

### Concatenação
Não é recomendada pois deixa o modelo mais lento pois adiciona mais parametros no modelo novo. 

### Táticas de ajuste fino
Vamos falar sobre as taticas de ajuste fino

### Frameworks de ajuste fino e modelos base
São três fases, escolher um modelo base, método de ajuste e um framework.

Modelos base tem que focar no tamanho, licenças e desempenho. Você pode seguir a avaliação por progressão ou destilação.

Na progressão vai ter os seguintes passos:

1. Teste em modelos mais baratos
2. Teste em modelos intermediarios
3. Teste nos melhores modelos
4. Rodada final para comparar desempenho e preço

Na destilação são os seguintes passos:

1. Dataset pequeno e modelo robusto
2. Usar modelo ajustado para gerar dados de treinamento
3. Usar o novo dataset para treinar modelos mais baratos

Métodos de ajsute fino começam pelo LoRA para depois ir para o ajuste fino. Volume de dados define o tipo de ajuste fino. 

Frameworks de ajuste fino é o jeito mais fácil de realizar um ajuste fino. A restrição é ficar restrito aos modelos que a API suporta. Boa para quem busca algo rapido e facil e frustante para quem busca personalização. 

### Hiperparametros de ajuste fino
Alguns importantes são citados a seguir:

1. Taxa de aprendizado
2. Tamanho do lote
3. Número de epocas
4. Peso da perda com o prompt

### Resumo
Capitulo mais dificil de escrever além do capitulo de avaliação. Muitos temas como aprendizado por transferencia, fatoração de baixo rank, fusão de modelos, calculo de memoria e ajuste de hiperparametros. O contexto é complexo. Temos que entender quando temos que fazer um ajuste fino e quando não temos que fazer. Quando é melhor usar RAG. Tem uma briga por processamento e memoria disponivel para fazer o ajuste fino. A fusão de modelos tenta ajudar nesse aspecto. 

## Capitulo 8 - Engenharia de dataset
A qualidade do modelo depende da qualidade dos dados de treinamento. Empresas estão focando nos dados já que não podem treinar um modelo do zero. Os dados passaram de algo secundario para algo primordial. É mais confuso que a area de modelos. Quais dados precisamos, qual a quantidade, o que são dados de alta qualidade. As respostas não seguem um padrão linear. Existem melhores praticas.

Existe a IA centrada nos modelos que visa melhorar os modelos e a IA centrada em dados que visa melhorar os dados. Para melhorar temos que focar nos dois.

### Curadoria de dados
Erros nos dados podem fazer o modelo desperdiçar recursos. O responsavel pela curadoria pode ser uma pessoa que já trabalha com o modelo ou alguém especializado. 

Dados de treinamento tem que mostrar o que você espera que o seu modelo faça. O modelo tem que entender dois exemplos:

- Cadeia de pensamento
- Uso de ferramentas

Os dados que estão sendo feitos curadoria tem que levar em consideração que o modelo será utilizado como se fosse uma conversa onde podem ser adicionados mais detalhes para a execução da proxima etapa. Tarefas com etapa unica são mais simples de serem feitos. 

A curadoria tem que adicionar dados bons e remover dados ruins para o modelo ficar cada vez melhor. Um exemplo é quando o modelo responde mas da uma sugestão de melhoria sem ter sido pedido. A curadoria segue 3 criterios
- Qualidade
- Cobertura
- Quantidade 

### Qualidade dos dados
Quantidade pequena de dados com qualidade supera muitos dados de qualidade ruim. Dados gerados por humanos tem mais erros que dados gerados por IA. Um dados é de qualidade quando ajuda a fazer o trabalho de forma eficiente e confiavel. Ele apresenta 6 caracteristicas:

1. Relevancia
2. Alinhado a tarefa
3. Consistencia
4. Formatação correta
5. Unicidade
6. Conformidade

### Cobertura de dados
Exige uma diversidade de dados. A diversidade pode alterar de acordo com o que você precisa do modelo. Dados de matematica e codigo são melhores para melhorar os modelos do que dados em linguagem natural. Mesmo assim é importante fazer um mix de dados para o treinamento.

### Quantidade de dados
É a mesma coisa que perguntar quanto dinheiro precisamos. Três fatores influenciam na quantidade de dados:

1. Tecnicas de ajuste fino
2. Complexidade da tarefa
3. Desempenho do modelo base

Sempre faça o teste de melhoria com poucos dados antes de utilizar muitos dados. Na maioria dos casos a melhoria é percebida com 50 a 100 exemplos.

Realizar o teste aumentando o tamanho dos dados pode ser uma forma de conseguir verificar qual o tamanho que você precisa. Faça uma relação entre a quantidade de dados que está sendo aumentada com a melhoria que é observada.

A diversidade também é importante. A diversidade pode ser vista em tipos de tarefas, tópicos e formatos de saída. Tem que levar em consideração o orçamento para ver a quantidade de dados que podemos ter.

### Aquisição e anotação de dados
Tem vários requisitos para serem atigindos ao ser adquirir os dados. A lógica é conseguir a maior quantidade de dados com qualidade dentro do orçamento e sem interferir na privacidade do usuário. Os melhores dados que podemos ter são os dados que a propria aplicação gera.

A etapa de validação dos dados é a mais chata e demorada. Nunca confie em dados publicos. Existem vários lugares onde você consegue pegar dados publicos.

A parte mais dificil é dizer se uma resposta é boa ou ruim pois tem muitas variaveis para serem analisadas. 

### Aumento e sintese dos dados
São duas formas de gerar novos dados a partir de dados existentes. Criar dados já existe desde quando geramos dados falsos para realizar testes. Esses dados sinteticos não substituem os dados reais. A melhor forma é utilizar os dois.

### Por que usar a sintese de dados
- Para aumentar a quantidade de dados
- Para aumentar a cobertura dos dados
- Para aumentar a qualidade dos dados
- Para diminuir as preocupações com a privacidade
- Para destilar modelos

### Tecnicas tradicionais de sintese de dados
Já era muito utilizada em testes, jogos e robotica. 

### Sintese de dados baseada em regras
Templates predefinidos. Também tem como pegar uma imagem que já existe e mexer nela para gerar uma nova imagem. Pode substituir uma palavra numa frase por outra semelhante. Utilizando pertubação você pode alterar a resposta fazendo o modelo errar. Dados pertubados podem ser utilizados para melhorar o modelo. 

### Simulação
Cenários perigosos de serem testados podem ser simulados para evitar problemas. Mesmo assim, simulações são simplificações do mundo real. Simulações são boas para serem utilizadas em casos raros para entender o que aconteceu. A IA só decolou quando aprendeu a gerar dados realistas.

### Sintese de dados alimentada por IA
A IA consegue gerar dados infinitos igual humanos também conseguem. A IA pode simular humanos. IA negociando entre si pode ser util para entender quais são as melhores maneiras de negociar. IA é comum para traduzir dados de uma linguagem comum para uma linguagem pouco utilizada. Isso inclui linguagem de programação.

### Sintese de dados de instrução
Pode usar a IA para gerar perguntas e humanos responderem, ou gerar respostas e os humanos validarem as perguntas ou ambas. 

Quanto mais longa a resposta maior a chance da IA alucinar. É utilizado a instrução reversa para resolver esse problema:

1. Comece com poucos exemplos
2. Use um modelo fraco para gerar instruções de alta qualidade
3. Faça o ajuste fino
4. Repita até conseguir o desempenho que quer

### Verificação de dados
A avaliação é feita com juizes de IA e exatidão funcional. Você pode excluir dados que não fazem sentido por exemplo:
- Exemplos repetitivos
- Respostas longas ou curtas demais
- Mesma instrução com resposta diferente
- Saídas que repetem a entrada

### Limitações dos dados gerados por IA
As 4 maiores limitações dos dados gerados por IA são:

1. Diferença na qualidade
2. Limitações da imitação
3. Potencial colapso do modelo
4. Geração de dados por IA oculta sua linhagem

### Destilação de modelos
Modelo pequeno imita um modelo maior. Utilizado para implantação por ser menor e tem quase o mesmo desempenho. Nem todos os modelos podem ser destilados por causa de licenças. As vezes o modelo aluno pode superar o modelo professor em várias tarefas. 

### Processamento de dados
- Execute na ordem que economizar mais tempo e recurso.
- Faça execuções de teste antes de aplicar
- Evite alterar dados diretamente no local

### Inspecione os dados
Levante o maximo de informações sobre os dados antes de utilizar eles. GPT-4 gera respostas mais longas. Observar os dados por 15 minutos evita muita dor de cabeça futura. 

### Desduplique os dados
Isso evita vieses nas respostas. Duplicar 0,1% dos dados faz com que um desempenho de 800 milhões de parametros caia para 400 milhões. Formas de duplicação:
- Total do documento
- Internas no documento
- Entre documentos

Formas concretas de deduplicar:
- Comparação pareada
- Hashing
- Redução de dimensionalidade

### Limpe e filtre dados
Remova tokens de formatação estranhos. Remova dados sigilosos. Remova dados de baixa qualidade. Faça a inspeção manual. Filtre os dados mais uteis. Utilize a amostragem por importancia. 

### Formate os dados
Tem que colocar no formato esperado pelo modelo. Cada modelo tem um formato esperado. Se não fizer podem ocorrer bugs estranhos. 

### Resumo
O processo é complexo mas os principios são simples. Como pegar dados é uma tarefa importante, pessoas dedicadas ao assunto são necessárias. O tipo de dado depende da fase de treinamento. Qualquer fase precisa seguir 3 criterios: qualidade, cobertura e quantidade. Qualidade é tão importante quanto quantidade. A diversidade dos dados também é importante. Avaliar dados gerados por IA é tão complexo quanto avaliar dados gerados por humanos. Várias etapas da criação de um dataset não são faceis de automatizar. A criatividade é muito necessária para resolver esse problema. 

## Capitulo 9 - Otimização da inferencia
Uma coisa que nunca vai sumir em modelos é que vamos sempre buscar torna-los mais baratos, melhores e mais rapidos. O tempo é muito importante num modelo. Inferencia pode ser realizar no modelo, no hardware e no serviço. Otimização de inferencia envolve várias areas. Uma coisa influencia na outra em relação as 3 coisas que queremos melhorar. 

### Entendendo a otimização da inferência

Parei na pagina 390
















