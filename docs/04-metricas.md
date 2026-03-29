# 📊 Avaliação e Métricas de Qualidade

Para garantir a confiabilidade do **FinBot** no setor financeiro, utilizamos os seguintes indicadores:

## 1. Precisão de Recomendação (Assertividade)
* **O que mede:** Se o produto recomendado pela IA condiz com o `perfil_investidor.json`.
* **Meta:** 100% de aderência (IA nunca sugere Renda Variável para perfil Conservador).

## 2. Taxa de Alucinação (Groundedness)
* **O que mede:** Frequência com que a IA cita dados (taxas, nomes de bancos) que não estão no `produtos_financeiros.json`.
* **Meta:** 0%. O agente deve admitir ignorância se a informação não estiver na base.

## 3. Coerência do Histórico
* **O que mede:** A capacidade de somar corretamente os valores do `transacoes.csv` e refletir o saldo real.
* **Validação:** Testes unitários comparando a resposta da IA com a soma via Pandas.

## 4. Latência de Resposta
* **O que mede:** Tempo entre a pergunta do usuário e a resposta final no Streamlit.
* **Meta:** < 3 segundos para manter a fluidez da experiência.