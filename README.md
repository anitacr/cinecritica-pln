# CineCrítica

**Qual filme combina com o que você quer assistir hoje?**

O CineCrítica é um projeto de Processamento de Linguagem Natural desenvolvido em Python, no Google Colab. A proposta é investigar como opiniões escritas podem apoiar uma recomendação de filmes que considere as preferências do usuário, além da nota geral da plataforma.

O projeto utiliza dados e reviews obtidos exclusivamente pela API do TMDB, análise de sentimentos com Gemini, recuperação de informação com RAG e um agente LangChain com memória de conversa. Os resultados também são apresentados em fichas visuais produzidas com Pillow.

[Abrir o notebook no Google Colab](https://colab.research.google.com/github/anitacr/cinecritica-pln/blob/main/CineCritica.ipynb)

## O que o projeto faz

- Consulta ficha técnica, sinopse, nota, capa e disponibilidade em streaming por país.
- Coleta reviews de usuários, remove textos vazios e duplicados e preserva autoria e links.
- Classifica sentimentos como positivos, negativos, neutros ou mistos.
- Identifica opiniões sobre atuação, roteiro, ritmo, fotografia, trilha sonora, atmosfera e direção.
- Produz uma síntese das opiniões com referências às reviews de origem.
- Recupera trechos relevantes para fundamentar comparações e respostas.
- Recomenda filmes conforme as preferências expressas na conversa e permite revisar a escolha quando elas mudam.
- Gera pôsteres nos temas claro e escuro e exporta os resultados em JSON.

## Técnicas aplicadas

| Técnica | Aplicação |
|---|---|
| Análise de sentimentos | Classificação geral e por aspecto, com evidências literais do texto original. |
| Sumarização | Síntese dos elogios e críticas presentes nas análises válidas. |
| RAG | Divisão das reviews em trechos, geração de embeddings e recuperação por similaridade semântica, com filtro por filme. |
| Agente com ferramentas | Consulta de metadados, recuperação de reviews, comparação dos filmes e registro da recomendação. |
| Memória de conversa | Registro das preferências e do filme escolhido para perguntas de continuidade e mudanças de contexto. |

As respostas estruturadas são validadas com Pydantic. Na análise de sentimentos, as citações precisam existir literalmente no texto original. As notas individuais dos autores não são utilizadas como entrada para essa classificação.

O RAG preserva o vínculo dos trechos com o filme, a review, o autor e a URL. Essas referências permitem conferir se as evidências recuperadas sustentam as respostas do agente.

## Estudo de caso

A comparação utiliza **The Dark Knight (2008)** e **The Batman (2022)**. As obras compartilham o personagem e elementos de crime e investigação, mas permitem explorar preferências distintas de ritmo, atmosfera e ação.

O experimento começa com uma preferência por investigação paciente, atmosfera noir e fotografia sombria. Depois, questiona o peso da nota geral, verifica a continuidade da conversa e altera a preferência para ação mais dinâmica e tensão constante.

A recomendação não tem vencedor predefinido. Um filme com nota menor pode ser mais compatível com o pedido, desde que as reviews recuperadas sustentem essa conclusão. O agente também pode reconhecer que as evidências são insuficientes para escolher.

## Tecnologias

| Recurso | Função |
|---|---|
| Python e Google Colab | Implementação e execução do notebook. |
| TMDB API | Fonte dos dados cinematográficos e das reviews de usuários. |
| Google Gemini | Análise de sentimentos, síntese e geração das respostas. |
| LangChain | Integração com o modelo, ferramentas do agente e recuperação semântica. |
| LangGraph | Estado e memória da conversa. |
| Google Generative AI Embeddings | Representação vetorial dos trechos das reviews. |
| Pydantic | Validação das saídas estruturadas. |
| pandas | Organização e inspeção dos resultados. |
| Pillow | Composição das fichas visuais a partir do design de referência. |

## Como executar

1. Abra o notebook do repositório no [Google Colab](https://colab.research.google.com/).
2. No painel **Segredos**, cadastre as credenciais abaixo e habilite o acesso do notebook.
3. Execute as células em ordem, começando pela instalação das dependências e configuração.
4. Consulte a cobertura de reviews dos filmes antes de iniciar a análise.
5. Execute as pesquisas, confira as análises e crie o assistente com os resultados atuais.
6. Execute as perguntas de comparação e continuidade na mesma conversa.

| Segredo | Conteúdo |
|---|---|
| `TMDB_TOKEN` | Token de leitura da API do TMDB. |
| `GOOGLE_API_KEY` | Chave da API do Gemini, utilizada também para os embeddings. |

As credenciais são lidas pelos segredos do Colab ou por variáveis de ambiente; não devem ser incluídas no código ou nos arquivos publicados. As chamadas dependem da disponibilidade e dos limites das APIs utilizadas.

## Pesquisar outro filme

Depois de executar as células de definição, a pesquisa pode ser feita em uma linha:

```python
resultado = pesquisar_filme("The Batman", ano=2022)
```

Por padrão:

- `idiomas=("pt-BR", "en-US")` reúne as consultas em português e inglês.
- `limite=None` percorre todas as páginas disponíveis nesses idiomas.
- `pais="BR"` define o país utilizado na consulta de streaming.

O título é obrigatório. O ano auxilia a identificação, e o ID do TMDB pode ser informado em casos ambíguos.

Para uma execução menor:

```python
resultado = pesquisar_filme("The Batman", ano=2022, limite=20)
```

O limite corresponde ao **total de reviews únicas por filme**, somando os idiomas, com prioridade para português. A API pode disponibilizar menos textos que o limite solicitado.
Para comparar dois resultados:

## Comparar dois filmes

```python
filme_1 = pesquisar_filme("The Dark Knight", ano=2008)
filme_2 = pesquisar_filme("The Batman", ano=2022)

assistente = criar_assistente(filme_1, filme_2)

resposta = assistente.perguntar(
    "Prefiro investigação paciente e atmosfera sombria. "
    "Qual dos dois combina mais comigo? Cite evidências das reviews.",
    conversa="comparacao",
)
```

As perguntas seguintes devem utilizar a mesma instância do assistente e o mesmo identificador de conversa. Recriar o assistente ou reiniciar o ambiente elimina a memória mantida em execução.

## Resultados e avaliação

Cada pesquisa retorna os metadados, as reviews coletadas, as análises válidas, a distribuição dos sentimentos, os aspectos identificados, a síntese, as citações e as falhas registradas. Os pôsteres e o JSON são salvos na pasta `cinecritica_dados`. O cache reaproveita análises válidas compatíveis com as mesmas entradas e configurações.

A avaliação de sentimentos permite comparar as previsões com um gabarito humano. Para o RAG e o agente, a inspeção considera a pertinência dos trechos, a correspondência das fontes com o filme correto, a sustentação da recomendação e a continuidade das preferências na conversa.

## Limitações

- A quantidade de votos de um filme não corresponde à quantidade de reviews escritas disponíveis na API.
- Os textos constituem uma amostra de conveniência, limitada ao idioma consultado, à ordem da API e ao limite solicitado.
- A distribuição dos sentimentos considera apenas as análises válidas e não representa toda a audiência.
- A recuperação semântica pode retornar trechos pouco relevantes, e o modelo pode interpretar incorretamente as evidências. As citações devem ser conferidas.
- A disponibilidade de streaming varia por país e ao longo do tempo. As reviews podem conter spoilers.

## Fontes e atribuição

- [TMDB — documentação da API](https://developer.themoviedb.org/docs)
- [TMDB — endpoint de reviews](https://developer.themoviedb.org/reference/movie-reviews)
- [Google Gemini API](https://ai.google.dev/gemini-api/docs)
- [LangChain](https://docs.langchain.com/oss/python/langchain/overview)
- [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview)
