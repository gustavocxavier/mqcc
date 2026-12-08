# 📊 Métodos Quantitativos em Ciências Contábeis

*gustavocxavier.github.io/mqcc*

> Com foco no pensamento analítico e na interpretação de dados reais, a disciplina desenvolve o raciocínio lógico-numérico para subsidiar o processo decisório em situações do mundo real, bem como, instrumentalizar a análise de problemas de pesquisa no campo das Ciências Contábeis.

## 🎯 Objetivo da disciplina

Ao longo da disciplina, vamos aprender a:

- organizar e explorar dados;
- interpretar resultados estatísticos;
- analisar relações entre variáveis;
- entender o uso de *modelos de regressão* para responder problemas de pesquisa;
- comunicar conclusões com clareza e cuidado.

---

## 🧭 Conteúdo da disciplina

### 1️⃣ Unidade I — Análise de Regressão Simples

_Fundamentos, dados e regressão simples_

- Tipos de dados e variáveis, tabelas, gráficos e medidas de posição e dispersão.
- Associação entre variáveis, covariância e correlação.
- Regressão linear simples: mínimos quadrados, reta ajustada, coeficientes, valores previstos, erros e resíduos.
- Qualidade do ajuste, R², inferência estatística essencial e leitura dos resultados gerados em Python.
- Diferença entre associação e causalidade e comunicação responsável dos resultados.

**Materiais da Unidade I:** [Slides](material/slides_u1_v4.pdf) · [Material didático](material/material-didatico_u1.pdf)

### 2️⃣ Unidade II — Análise de Regressão Múltipla

_Regressão múltipla, formas funcionais e especificação_

- Regressão múltipla e interpretação dos coeficientes mantendo as demais variáveis constantes.
- Inferência, qualidade do ajuste e R² ajustado.
- Logaritmos, polinômios, variáveis *dummy* e interações.
- Comparação de modelos, viés por omissão, parcimônia e seleção de variáveis.
- Interpretação crítica de resultados e aplicações com dados.

**Materiais da Unidade II:** [Slide e Textos no Google Drive](https://drive.google.com/drive/folders/1KcYOGQMnQYSbrCMhdd22VB8ttjkHoX1_?usp=sharing)

### 3️⃣ Unidade III — Diagnóstico de modelos e séries temporais

- Análise de resíduos e diagnóstico da qualidade do modelo.
- Heterocedasticidade, autocorrelação e multicolinearidade.
- Tendência, sazonalidade, ruído, defasagens e estacionariedade introdutória.
- Previsão básica, erro de previsão e limites de uso.
- Projeto aplicado: pergunta, dados, método, análise, documentação e apresentação dos resultados.

---

## 👨‍🏫💻 Como serão as aulas

As aulas combinam:

- explicações dialogadas;
- exercícios e leitura de gráficos;
- interpretação de saídas estatísticas;
- discussão de casos contábeis e financeiros;
- atividades no Moodle.

O Python 🐍 será usado para ajudar a entender e aplicar os métodos. Serão disponibilizados exemplos, notebooks parcialmente prontos e resultados para interpretação.

> **Não é preciso dominar programação para acompanhar a disciplina.** Quando necessário, haverá alternativas que não dependem de laboratório.

---

## 📝 Avaliação

A disciplina tem três notas, uma para cada unidade:

| Unidade | Composição da nota |
|:-------:|:------------------:|
| I | **N1 = P1 + A1** |
| II | **N2 = P2 + A2** |
| III | **N3 = P3 + A3** |

Em cada unidade:

| Componente | Descrição | Valor |
|:----------:|-----------|:-----:|
| **P** | Prova escrita | **8,0 pontos** |
| **A** | Atividade avaliativa contínua | **2,0 pontos** |

Outras atividades formativas podem ser usadas para praticar e acompanhar a aprendizagem.

> **Reposição:** cada estudante pode fazer uma reposição de prova por semestre, substituindo uma das provas programadas, conforme a Resolução CONSEPE nº 29/2020. As datas e orientações específicas de cada turma serão divulgadas nos canais oficiais da disciplina.

---

## 💻 Códigos e notebooks em Python 🐍

1. [Introdução aos dados](https://github.com/gustavocxavier/mqcc/blob/main/codigos/unidade1-topico1-1-dados.ipynb)
2. [Distribuição normal](https://github.com/gustavocxavier/mqcc/blob/main/codigos/unidade1-topico1-3-graficos-normal.ipynb)
3. [Intervalos de confiança](https://github.com/gustavocxavier/mqcc/blob/main/codigos/unidade1-topico2-2-intervalo.ipynb)
4. [Inferência para dados categóricos](https://github.com/gustavocxavier/mqcc/blob/main/codigos/unidade1-topico2-3-inferencia-categoricos.ipynb)
5. [Inferência para dados numéricos](https://github.com/gustavocxavier/mqcc/blob/main/codigos/unidade1-topico2-3-inferencia-numericos.ipynb)
6. [Regressão linear simples](https://github.com/gustavocxavier/mqcc/blob/main/codigos/unidade1-topico3-1-regressao-simples.ipynb)
7. [Regressão Linear Multipla](https://colab.research.google.com/drive/1u8z9o2wJ2U5pwsxNu1qE2ayfck59w6KP?usp=sharing)
8. [Diagnóstico do Modelo](https://github.com/gustavocxavier/mqcc/blob/main/codigos/unidade2_regressao_linear_graficos_diagnostico.ipynb)

### Trabalho Aplicado da Unidade III (Google Colab)

Escolha **uma** das quatro bases abaixo, clique em **Abrir no Colab** e salve uma cópia no seu Google Drive (**Arquivo → Salvar uma cópia no Drive**) antes de editar:

| Base | Tema | Notebook guiado | Dados (CSV) |
| --- | --- | --- | --- |
| Base 1 | Endividamento Empresarial | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gustavocxavier/mqcc/blob/main/codigos/unidade3/MQCC_U3_Base1_Endividamento_Aluno.ipynb) · [GitHub](https://github.com/gustavocxavier/mqcc/blob/main/codigos/unidade3/MQCC_U3_Base1_Endividamento_Aluno.ipynb) | [`base1_endividamento.csv`](dados_u3/base1_endividamento.csv) |
| Base 2 | Política de Dividendos | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gustavocxavier/mqcc/blob/main/codigos/unidade3/MQCC_U3_Base2_Dividendos_Aluno.ipynb) · [GitHub](https://github.com/gustavocxavier/mqcc/blob/main/codigos/unidade3/MQCC_U3_Base2_Dividendos_Aluno.ipynb) | [`base2_dividendos.csv`](dados_u3/base2_dividendos.csv) |
| Base 3 | Valor de Mercado (Market-to-Book) | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gustavocxavier/mqcc/blob/main/codigos/unidade3/MQCC_U3_Base3_Valor_de_Mercado_Aluno.ipynb) · [GitHub](https://github.com/gustavocxavier/mqcc/blob/main/codigos/unidade3/MQCC_U3_Base3_Valor_de_Mercado_Aluno.ipynb) | [`base3_valor_de_mercado.csv`](dados_u3/base3_valor_de_mercado.csv) |
| Base 4 | Mercado de Capitais e CAPM | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gustavocxavier/mqcc/blob/main/codigos/unidade3/MQCC_U3_Base4_CAPM_Aluno.ipynb) · [GitHub](https://github.com/gustavocxavier/mqcc/blob/main/codigos/unidade3/MQCC_U3_Base4_CAPM_Aluno.ipynb) | [`base4_mercado_macro.csv`](dados_u3/base4_mercado_macro.csv) |

> Os notebooks das Unidades I e II estão em português brasileiro e preservam o link para a versão original; os notebooks da Unidade III foram preparados especificamente para as bases didáticas da pasta [`dados_u3`](https://github.com/gustavocxavier/mqcc/tree/main/dados_u3).

---

## 🗂️ Conjuntos de dados

- [Explorar a coleção de datasets OpenIntro](https://github.com/akmand/datasets/tree/main/openintro)
- [`brfss_2000.csv` — usado no notebook de introdução aos dados](https://raw.githubusercontent.com/akmand/datasets/main/openintro/brfss_2000.csv)
- [`mlb11.csv` — usado no notebook de regressão simples](https://raw.githubusercontent.com/akmand/datasets/main/openintro/mlb11.csv)
- [`evals.csv` — usado no notebook de regressão múltipla](https://raw.githubusercontent.com/akmand/datasets/main/openintro/evals.csv)

---

## 🔗 Links úteis

### Ambiente acadêmico

- [SIGAA/UFPB](https://sigaa.ufpb.br/sigaa/)
- [Moodle](https://classes.sead.ufpb.br/course/view.php?id=1856)
- Pasta do [Google Drive](https://drive.google.com/drive/folders/1KcYOGQMnQYSbrCMhdd22VB8ttjkHoX1_?usp=sharing)

### Para estudar

- [Uma explicação visual sobre rejeição da hipótese nula, por @economaticonerd](https://www.instagram.com/p/Da6dmyNgJTc/)
- [Entendendo valores-p por meio de simulações interativas](https://rpsychologist.com/pvalue/)

### Para descontrair 😄

- [Quando os alunos perguntam sobre as notas](https://www.instagram.com/p/DbRg34dOPOR/)
- [O aluno não quer fazer a lista só pq a lista não existe 🤓](https://www.instagram.com/reels/DYk8GnWOJMI/)

---

## 📚 Sobre este material

Parte dos materiais didáticos da disciplina é adaptada de [*Introduction to Modern Statistics*](https://openintrostat.github.io/ims/), da OpenIntro. O material derivado é disponibilizado sob a licença [Creative Commons BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
