# Desafio Técnico — Estágio em Ciência de Dados
**FGV IBRE — Instituto Brasileiro de Economia**

---

## Contexto

O FGV IBRE produz indicadores econômicos de referência para o Brasil — como o IGP-M, o IPC e o ICC — e publica dezenas de notas técnicas por mês. Nesse volume de produção textual, a capacidade de **organizar, buscar e recuperar informação relevante** de forma eficiente é cada vez mais valiosa.

Neste desafio, você vai construir um **mini motor de busca semântico** e um **classificador de temas** aplicados a notícias econômicas. O objetivo não é implementar um sistema de produção, mas demonstrar que você sabe limpar dados textuais, aplicar modelos de linguagem, treinar e avaliar um modelo simples de machine learning e raciocinar sobre os resultados.

---

## Visão Geral

O desafio está dividido em **quatro etapas encadeadas**:

```
                                         ┌─→ [Etapa 2: Embeddings] ─→ [Etapa 3: Busca Semântica]
noticias_brutas.json → [Etapa 1: Limpeza] ┤
                                         └─→ [Etapa 4: Classificação de Temas]
```

Você deve entregar uma solução em Python, além de um `README` explicando suas decisões.

---

## Dados

O arquivo `dados/noticias_brutas.json` contém 63 notícias fictícias sobre a economia brasileira em 2024 (os números e eventos não são reais). Cada entrada tem a seguinte estrutura:

```json
{
  "id": 1,
  "titulo": "...",
  "texto": "texto bruto, como veio da fonte",
  "categoria": "...",
  "data": "YYYY-MM-DD",
  "fonte": "..."
}
```

O campo `texto` foi coletado de páginas web e **não está pronto para uso**: inspecione os dados com atenção antes de escrever qualquer código.

O campo `categoria` é o tema de cada notícia, mas **só está preenchido em parte delas** — nas demais vem como `null`. Ele será usado na Etapa 4.

---

## Etapa 1 — Limpeza e Tratamento de Texto

Transforme os textos brutos em texto limpo, pronto para ser usado nas etapas seguintes. Os dados tratados devem ser salvos localmente.

No seu `README`, descreva o que você encontrou nos dados e as decisões de tratamento que tomou.

---

## Etapa 2 — Geração de Embeddings

Utilize a biblioteca `sentence-transformers` para representar cada texto como um vetor numérico. No seu `README`, justifique o modelo escolhido. O projeto deve rodar na máquina de quem avalia, sem depender de APIs pagas ou chaves de acesso.

---

## Etapa 3 — Motor de Busca Semântico

Implemente uma busca que receba uma consulta em texto livre e retorne os **3 artigos mais relevantes** do corpus, com o respectivo score, com base em similaridade semântica. Valide seu motor com as queries abaixo:

```
"déficit fiscal e endividamento do governo"
"queda da atividade industrial"
"valorização do dólar e impacto nas exportações"
```

Teste também **uma query de sua escolha** e comente os resultados.

---

## Etapa 4 — Classificação de Temas

Parte do acervo está sem tema (`categoria: null`). Usando `scikit-learn`, construa um classificador que preveja a categoria dessas notícias a partir do texto, representado via **TF-IDF**. A escolha do modelo é sua.

Avalie o modelo de forma criteriosa antes de aplicá-lo, justificando suas escolhas de validação e de métricas, e analise onde ele erra.

Depois, salve as previsões para as notícias sem categoria em um arquivo `previsoes.csv` (ou `.json`) com as colunas `id` e `categoria_prevista`. Comente no `README` o que você achou desse resultado e o quanto confia nele.

Não esperamos acurácia altíssima — o conjunto é pequeno. O que importa é o método, a honestidade na avaliação e a qualidade da análise.

*Bônus (opcional):* explore outras formas de representar o texto.

---

## Entregáveis

Crie um repositório público no GitHub com a sua solução contendo:

- Código Python cobrindo as quatro etapas (organizado da forma que preferir)
- O arquivo de dados limpos gerado na Etapa 1
- Um arquivo de dependências (`requirements.txt` ou equivalente)
- O arquivo `previsoes.csv` (ou `.json`) gerado na Etapa 4
- Um `README.md` explicando suas decisões, como rodar o projeto, os resultados obtidos (saída das queries e métricas da classificação) e uma avaliação crítica: o que funcionou, o que não funcionou e o que você melhoraria com mais tempo

**A solução deve ser facilmente reproduzível:** qualquer pessoa deve conseguir clonar o repositório e executar o pipeline do zero sem dificuldades.

> **Não é necessário** incluir o arquivo de embeddings no repositório se ele for muito grande. Basta garantir que o script da Etapa 2 seja reproduzível.

---

## Instruções de Entrega

1. Crie um repositório **público** no GitHub com a sua solução
2. Certifique-se de que o repositório contém todos os entregáveis listados acima
3. Preencha o formulário de entrega com seu nome, e-mail e o link do repositório:

**👉 [Formulário de Entrega](https://forms.office.com/r/vuaGLA1qLy)**

**Prazo:** conforme comunicado no processo seletivo.

---

Boa sorte!
