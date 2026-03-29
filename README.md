FinBot - Assistente Financeiro Inteligente com IA Generativa

O **FinBot** é um agente financeiro proativo desenvolvido para transformar a gestão de finanças pessoais. Diferente de chatbots tradicionais, o FinBot utiliza IA Generativa para analisar o contexto histórico e o perfil do cliente, oferecendo consultoria personalizada, antecipando necessidades e garantindo a segurança das informações através de técnicas de redução de alucinação.

---

Caso de Uso
O agente resolve o problema da falta de proatividade no setor bancário. Ele atua como um **consultor financeiro 24/7** que:
* Analisa o histórico de transações (`transacoes.csv`).
* Respeita o perfil de risco do usuário (`perfil_investidor.json`).
* Recomenda produtos reais disponíveis no catálogo (`produtos_financeiros.json`).

 Tecnologias Utilizadas
* **Linguagem:** Python 3.x
* **Interface:** [Streamlit](https://streamlit.io/)
* **Processamento de Dados:** Pandas
* **IA:** LLM integrada via API (GPT/Gemini/Ollama)
* **Ambiente:** Lab desenvolvido em ambiente VS Code e Windows

---

## 📁 Estrutura do Repositório
```text
📁 lab-agente-financeiro/
│
├── 📄 README.md                 <-- Você está aqui
│
├── 📁 data/                     # Base de conhecimento (Mock)
│   ├── historico_atendimento.csv
│   ├── perfil_investidor.json
│   └── transacoes.csv
│
├── 📁 docs/                     # Documentação detalhada
│   ├── 01-documentacao-agente.md
│   ├── 02-base-conhecimento.md
│   ├── 03-prompts.md
│   ├── 04-metricas.md
│   └── 05-pitch.md              # Roteiro da apresentação
│
├── 📁 src/                      # Código fonte
│   └── app.py                   # Aplicação Streamlit
```

---

Como Executar
1. **Clone o repositório:**
   ```bash
   git clone https://github.com/seu-usuario/lab-agente-financeiro.git
   ```
2. **Instale as dependências:**
   ```bash
   pip install streamlit pandas
   ```
3. **Inicie o FinBot:**
   ```bash
   py -m streamlit run src/app.py
   ```

---

Segurança e Anti-Alucinação
Para garantir a confiabilidade no setor financeiro, o FinBot utiliza:
* **Grounding:** Respostas estritamente baseadas nos dados fornecidos nos arquivos JSON e CSV.
* **System Prompt Rigoroso:** Instruções que impedem a invenção de taxas ou produtos não listados na base de conhecimento.
* **Validação de Contexto:** Cruzamento entre o perfil de investidor e o risco do produto recomendado.

Métricas de Avaliação
* **Assertividade:** O agente recomenda apenas produtos condizentes com o perfil do cliente.
* **Segurança:** Taxa zero de recomendação de produtos inexistentes no catálogo.
* **Proatividade:** Capacidade de identificar gastos excessivos sem intervenção do usuário.

---
**Desenvolvido por Fernando Andrade durante o desafio de IA Generativa.**

---

