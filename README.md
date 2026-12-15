# Quem financia o Tesouro? Perfil, detentores e determinantes da DPMFi brasileira.

**Tema:** finanças públicas e mercado de renda fixa. O projeto usa dados abertos do Tesouro Nacional, do Banco Central e da ANBIMA para descrever e modelar a estrutura da dívida em títulos do governo federal.

---

## Integrantes do Grupo

| Alexandre Thomé de Souza Castro | [@usuario1](https://github.com/usuario1) |
| Victor Domingues Silva | @victordsss(https://github.com/victordsss) |
| [Nome do Integrante 3] | [@usuario3](https://github.com/usuario3) |

---

## Problema / Pergunta de Pesquisa

A base do projeto é caracterizar os títulos e seus detentores. Propomos organizá-lo em três blocos, do descritivo ao inferencial:

Bloco A - Caracterização
A1) Como a DPMFi se distribui por forma de remuneração: prefixados (LTN, NTN-F), pós-fixados à Selic (LFT), indexados à inflação (NTN-B, NTN-B Principal) e câmbio?
A2) Qual o perfil de prazo: prazo médio, perfil de vencimentos, percentual que vence em 12 meses e duration por tipo de título?
A3) Como essas composições evoluíram ao longo do tempo?

Bloco B - Detentores (descritivo e estrutural)
B1) Quem detém a dívida — instituições financeiras, fundos de investimento, previdência, não-residentes, governo, seguradoras, outros — e como essas participações mudaram?
B2) A base de detentores ficou mais ou menos concentrada (índice de Herfindahl-Hirschman)?
B3) Cada grupo tem preferência por algum indexador ou prazo? (se os dados permitirem o cruzamento)

Bloco C -  Determinantes (núcleo analítico)
Pergunta central: em que medida a Selic, a inflação e suas expectativas, o câmbio e o risco-país explicam as mudanças (i) na composição da dívida por indexador e (ii) na participação dos diferentes detentores — em especial dos não-residentes?

---

## Motivação

Compreender o perfil da dívida pública e sua relevância macro-fiscal, uma vez que sua estrutura determina o quanto o custo do Tesouro Nacional reage a choques econômicos. Uma dívida muito atrelada à Selic transmite rapidamente a política monetária para as contas públicas, enquanto uma dívida mais curta aumenta o risco de refinanciamento. Além disso, como o Tesouro define metas de composição e prazo no Plano Anual de Financiamento (PAF), analisar esses dados permite comparar o que foi planejado com o que de fato ocorreu na gestão da dívida.
O tema também desperta interesse direto de investidores e reguladores, já que a participação de estrangeiros e de fundos sinaliza confiança e liquidez no mercado de renda fixa brasileiro, tornando relevante entender seus determinantes.

---

## Dados

As bases de dados previstas para o projeto são:

| Base de Dados | Conteúdo | Fonte e acesso |
| Estoque da Dívida Pública Federal | Estoque por título, indexador e vencimento | Tesouro Transparente (portal CKAN de dados abertos): download de CSV/XLSX ou via API |
| Relatório Mensal da Dívida (RMD) — anexos | Detentores da DPMFi, composição por indexador, prazo médio, % vincendo em 12 meses, custo médio | Tesouro Nacional: planilhas anexas ao RMD; leitura com pandas |
| Séries do Banco Central (SGS) | Selic, IPCA, câmbio, dívida mobiliária por indexador, prazo médio das emissões | API do SGS; biblioteca python-bcb |
| Expectativas de mercado (Focus) | Expectativas de IPCA e Selic | API de Expectativas do BCB; python-bcb |
| Taxas de títulos públicos | Taxas indicativas e curva de juros (ETTJ) | ANBIMA (download no site) e preços e taxas históricos do Tesouro Direto (Tesouro Transparente) |
| Leilões do Tesouro (extensão) | Volumes ofertados e aceitos, taxas | Tesouro Transparente (confirmar formato e cobertura) |
| Risco-país (controle) | EMBI ou CDS de 5 anos | Ipeadata ou outra fonte pública; verificar disponibilidade e continuidade da série |

**Frequência e janela:**
Mensal, de meados dos anos 2000 até 2026 (aprox. 200–240 observações), a confirmar conforme a cobertura de cada série. Limitação importante: o Tesouro divulga detentores apenas por grupo (bancos, fundos, previdência etc.), não por investidor individual; o projeto trabalha nesse nível de agregação.

---

## Abordagem

| Etapa | Análises previstas | Técnicas e ferramentas |
| **1. Coleta e tratamento** | Scripts para baixar, limpar e unir as bases em uma tabela mensal única, com checagem de consistência em relação aos totais oficiais do RMD. | `pandas`, `requests` e testes de consistência. |
| **2. Caracterização (Bloco A)** | Análise da composição por indexador, perfil de vencimentos, prazo médio e *duration* por tipo de título (calculada a partir dos fluxos e das taxas de mercado). | Visualizações (gráficos de áreas empilhadas e escadas de vencimento) e cálculo de *duration* de Macaulay e modificada. |
| **3. Detentores (Bloco B)** | Evolução das participações por perfil de investidor, análise de concentração e cruzamento detentor × indexador (quando disponível). | Índice HHI e análise de composição (dados que somam 100%). |
| **4. Determinantes (Bloco C)** | Relação entre as participações dos detentores e variáveis macroeconômicas (Selic, IPCA, expectativas, câmbio e risco-país). | Testes de raiz unitária, regressões em primeiras diferenças, modelos VAR, funções de impulso-resposta e transformação log-razão para as participações. |
| **5. Regimes** | Identificação de períodos com perfis de dívida semelhantes. | Testes de quebra estrutural (Bai-Perron), *k-means* ou modelos de Markov ocultos (HMM). |
| **6. Extensão opcional** | Investigação da curva de juros e da demanda nos leilões. | PCA da curva (nível, inclinação e curvatura) como variável explicativa da demanda e da composição das emissões. |

---

## Resultados Esperados e Critérios de Avaliação

### Produtos
- Base mensal consolidada e documentada, gerada por código reprodutível;
- Notebooks com a caracterização dos títulos e dos detentores;
- Estimativas dos determinantes, com interpretação econômica;
- Painel interativo e apresentação final.

### Como vamos avaliar se deu certo
- **AQualidade dos dados:** Totais e participações reproduzem os números oficiais do RMD (diferença desprezível em datas de controle)
- **Reprodutibilidade:** Qualquer pessoa clona o repositório, roda o pipeline e obtém as mesmas tabelas e figuras
- **Validade econométrica:** Séries tratadas para estacionariedade; resíduos sem autocorrelação relevante; resultados robustos a janelas e especificações alternativas
- **Poder explicativo:** Comparação fora da amostra com um modelo ingênuo (passeio aleatório) para as participações dos detentores
