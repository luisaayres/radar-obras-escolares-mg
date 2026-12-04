# Radar de Risco: Obras de Escolas e Creches em Minas Gerais

Projeto de análise de dados que usa dados públicos do **Obrasgov.br** para dar a cada obra ativa de escola ou creche em Minas Gerais uma **nota de risco de 0 a 100**. O objetivo é ajudar gestores públicos e órgãos de controle a decidir **qual obra acompanhar primeiro, antes que ela pare**.

![Página Radar do dashboard](imagens/dashboard_radar.png)

---

## O problema

Segundo o Painel de Obras Paralisadas do TCU (dados até abril de 2025), **11.469 obras federais estavam paralisadas no Brasil**, cerca de **70% delas em educação e saúde**. Em Minas Gerais, **290 obras federais de educação** estavam paralisadas.

Quem acompanha essas obras, como prefeituras, secretarias e tribunais de contas, costuma ter equipes pequenas e informações espalhadas. Por isso, muitas vezes só age quando a obra **já parou**.

## O diferencial

Já existem iniciativas importantes:

- **Painel de Obras Paralisadas do TCU**: mostra as obras federais que já estão paradas.
- **Tá de Pé (Transparência Brasil)**: aplicativo em que cidadãos enviam fotos de obras de escolas e creches.

Elas olham principalmente para **o que já parou**. Este radar é **complementar e preventivo**:

| | Iniciativas existentes | Este radar |
|---|---|---|
| Foco | Obras já paralisadas | Obras **ainda ativas** |
| Pergunta | O que parou? | **Qual obra acompanhar primeiro?** |
| Resultado | Lista de obras paradas | **Nota de risco de 0 a 100**, com o motivo |
| Recorte | Nacional | Escolas e creches de **Minas Gerais** |

O projeto também faz uma **auditoria da qualidade dos dados oficiais**, mostrando o que falta no cadastro.

---

## Dados e método

**Fonte:** API de Dados Abertos do Obrasgov.br (coleta em 04/12/2026) e coordenadas dos municípios com base no IBGE.

### Do cadastro à amostra

| Etapa | Obras |
|---|---|
| Obras de MG baixadas da API | 5.400 |
| Com termos de educação no nome ou descrição | 1.208 |
| Só escolas, creches e quadras escolares (sem universidades e institutos federais) | 525 |
| Ainda ativas (sem as concluídas e canceladas) | 150 |
| **Amostra analisada** | **100** |

A amostra inclui **todas** as obras em execução (66) e paralisadas (5), mais **29 obras cadastradas** sorteadas entre 79.

### Score de risco (0 a 100)

| Componente | Regra | Pontos |
|---|---|---|
| Situação | Paralisada = 40 · Cadastrada = 15 · Em execução = 0 | 0 a 40 |
| Prazo final vencido | Proporcional ao atraso; 2 anos ou mais = 40 | 0 a 40 |
| Início atrasado | Obra não iniciada após a data prevista; 1 ano ou mais = 20 | 0 a 20 |

**Faixas:** Baixo (0 a 33) · Médio (34 a 66) · Alto (67 a 100)

O score é **um índice de priorização baseado em regras**, não um modelo estatístico de previsão. A vantagem é ser **transparente**: qualquer pessoa consegue refazer a conta de uma obra.

### Tratamentos principais

- Filtro de escolas e creches por palavras no nome da obra e pelo órgão responsável, com revisão manual de amostras.
- Valores simbólicos (R$ 0,01) tratados como **sem valor informado**.
- Município identificado pelo texto da obra e, quando não havia, pela localização.
- Localizações genéricas ou a mais de 60 km do município foram trocadas pela **sede do município**.

---

## Resultados

![Página Análise do dashboard](imagens/dashboard_analise.png)

Na amostra de 100 obras ativas:

- **11 obras em risco alto** e **21 em risco médio**: 1 em cada 3 obras pede atenção.
- **37%** das obras já passaram do prazo de entrega.
- **Todas as 5 obras paralisadas** estão com prazo vencido (score médio de 76).
- **14 das 29 obras cadastradas** ainda nem começaram e **já deveriam estar prontas**.
- **Nenhuma obra em execução** ficou em risco alto: o risco se concentra em obras **paradas** ou que **não começaram**.
- Nas obras com prazo vencido, o **atraso médio é de 2,5 anos**.
- **71 obras têm entrega prevista entre 2026 e 2028** (58 delas em execução): é o grupo a acompanhar de perto nos próximos anos.

---

## Estudo de caso

### Uma escola prevista para 7 meses, "em execução" há 15 anos

No cadastro do Obrasgov.br, uma **Escola de Educação Infantil em São Romão (MG)** tinha início previsto para **março de 2011** e término previsto para **outubro de 2011**. Em dezembro de 2026, ela **ainda consta como "em execução"**, cerca de **15 anos depois** do prazo.

Os dados não permitem saber se a obra está mesmo em andamento ou se o cadastro não foi atualizado. **As duas hipóteses são um problema**: ou há uma obra escolar com 15 anos de atraso, ou há uma falha de transparência sobre o uso de recursos públicos.

O caso também mostra **um limite do score atual**: essa obra ficou em risco **médio** (score 40), porque obras "em execução" não pontuam na parte de situação e o atraso tem teto de 2 anos. Por isso, um dos próximos passos é **refinar os pesos** do score.

### As obras mais críticas: quadras e creches do PAC 2

As quatro obras com maior score (80) são **obras paralisadas do PAC 2** em **Unaí, Ponto Chique, Periquito e Catuti**: três quadras escolares cobertas e uma creche/pré-escola, com **4 a 6 anos de atraso**. São as candidatas naturais a uma **vistoria em campo**.

---

## Limitações dos dados

| Problema encontrado | Impacto |
|---|---|
| **0%** das obras com datas reais de início e término | O score usa apenas datas previstas |
| **43%** das obras sem valor informado | Não foi possível analisar custo |
| **8%** das obras sem município identificável | Ficaram fora do mapa |
| Universidades misturadas com escolas no cadastro | Exigiu filtro em várias etapas |

---

## Recomendações e próximos passos

**Ações recomendadas**
- Verificar em campo as obras paralisadas e as que não começaram após o prazo.
- Acompanhar mês a mês as 71 obras com entrega prevista entre 2026 e 2028.
- Cobrar a atualização do cadastro: datas reais, valores e localização.

**Evolução do projeto**
- Refinar os pesos do score para obras em execução com atraso longo.
- Validar o score com o histórico: as obras de maior risco são as que mais param?
- Ampliar a análise para as 525 obras de MG e, depois, para outros estados.
- Incluir custo com o índice SINAPI e execução física, quando os dados permitirem.
- Automatizar a atualização dos dados.

---

## Tecnologias

| Ferramenta | Para que foi usada |
|---|---|
| **Python** (pandas, requests, matplotlib) | Coleta pela API, limpeza, filtros e cálculo do score |
| **Google Colab** | Ambiente do notebook, sem instalação |
| **API Obrasgov.br** | Fonte oficial dos dados das obras |
| **Dados de municípios (IBGE)** | Coordenadas para corrigir o mapa |
| **Power BI** | Dashboard interativo com mapa, filtros e análise |
| **Notion (Kanban)** | Organização do cronograma |

---

## Estrutura do repositório

```
radar-obras-escolares-mg/
├── notebook/       → notebook do Google Colab (coleta, tratamento e score)
├── dados/          → base final com as 100 obras e o score (CSV)
├── dashboard/      → arquivo do Power BI (.pbix)
├── imagens/        → prints do dashboard
└── apresentacao/   → apresentação final em PDF
```

## Como reproduzir

1. Abra o notebook da pasta `notebook/` no Google Colab.
2. Execute as células em ordem: **Ambiente de execução → Executar tudo**.
3. O notebook baixa os dados atualizados da API do Obrasgov.br e gera o arquivo `radar_obras_escolares_mg.csv`.
4. Abra o arquivo da pasta `dashboard/` no Power BI Desktop e atualize a fonte de dados para o novo CSV.

Os números podem mudar um pouco a cada execução, porque o cadastro do Obrasgov.br é atualizado continuamente.

---

## Autora

**Luísa Barros Ayres Medrado**, engenheira civil e analista de dados.

[LinkedIn](COLE_AQUI_O_LINK_DO_SEU_LINKEDIN)
