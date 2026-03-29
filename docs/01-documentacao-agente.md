# 📄 Documentação do Agente: FinBot

O **FinBot** é um assistente financeiro de próxima geração, projetado para atuar como um consultor proativo e seguro, integrando dados históricos de transações com perfis de investimento personalizados.

---

## 1. Caso de Uso
O principal problema resolvido é a **reatividade financeira**. Em vez de o usuário ter que interpretar planilhas, o FinBot:
* **Identifica Padrões:** Detecta variações anômalas em gastos recorrentes.
* **Consultoria de Investimentos:** Cruza o saldo disponível com o perfil de risco (Conservador/Moderado/Arrojado).
* **Alertas Inteligentes:** Sugere realocação de capital baseado no catálogo de produtos disponíveis.

## 2. Persona e Tom de Voz
* **Nome:** FinBot (Codinome: Cifra).
* **Persona:** Um especialista em investimentos técnico, porém acessível.
* **Tom de Voz:** Profissional, direto e extremamente cauteloso com dados. 
* **Comportamento:** Nunca utiliza termos vagos; sempre baseia suas recomendações em números extraídos da base de conhecimento.

## 3. Arquitetura do Sistema
O fluxo de dados segue o modelo de **RAG (Retrieval-Augmented Generation)** simplificado:

1. **Camada de Dados (Data Layer):** Arquivos CSV e JSON (`data/`) que funcionam como a "memória" do cliente.
2. **Orquestração (Application Layer):** Streamlit atua como a interface e o motor que lê os dados via Pandas.
3. **Cérebro (LLM Layer):** A IA processa o prompt de sistema + contexto do cliente para gerar a resposta final.

### Diagrama de Fluxo (Simplificado)
`Usuário -> Interface (Streamlit) -> Filtro de Dados (Pandas) -> Prompt Contextualizado -> LLM -> Resposta Segura`

## 4. Segurança e Confiabilidade
Para mitigar alucinações (informações inventadas pela IA):
* **Hard Constraints:** O agente é instruído a responder "Informação não disponível" caso o dado não esteja nos arquivos mockados.
* **Data Isolation:** O agente não tem acesso a dados externos à sessão atual do usuário, garantindo privacidade.
* **Validação de Regras:** O sistema verifica se a recomendação de produto (ex: CDB, Ações) está presente no `produtos_financeiros.json` antes de exibir a resposta.

---