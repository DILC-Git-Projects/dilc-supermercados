# 📌 Comparativo de Preços de Supermercados

> **Organização:** DILC-Git-Projects  
> **Frente de Atuação:** dilc-supermercados  
> **Status:** 🟡 Em Desenvolvimento <!-- Opções: 🟢 Ativo / 🟡 Em Desenvolvimento / 🔴 Pausado / ✅ Concluído -->

---

## Gemini API-KEY
curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-flash-latest:generateContent" \
  -H 'Content-Type: application/json' \
  -H 'X-goog-api-key: AQ.Ab8RN6KnVb0oWzVeiYllXIj-HcKHYhiVg8R9kCjlvt4u-p-Cog' \
  -X POST \
  -d '{
    "contents": [
      {
        "parts": [
          {
            "text": "Explain how AI works in a few words"
          }
        ]
      }
    ]
  }'

----
Chave de API: AQ.Ab8RN6KnVb0oWzVeiYllXIj-HcKHYhiVg8R9kCjlvt4u-p-Cog



## 🎯 Visão Geral e Objetivos

Descreva sucintamente o objetivo desta frente. Qual problema ela resolve, para quem se destina e qual a entrega final esperada.

- **Objetivo Principal:** [Descreva o objetivo principal]
- **Principais Entregáveis:**
  - [ ] Entregável 1 (ex: Pipeline de Power Query / Skill Lovable)
  - [ ] Entregável 2 (ex: Dashboard de Indicadores / Modelo de Dados)
  - [ ] Entregável 3 (ex: Documentação do Prompt Base)

---

## 🤖 Histórico de Contexto & Chats de IA (LLMs)

Esta seção registra todos os chats e sessões de Inteligência Artificial que alimentaram a especificação, codificação ou metodologia desta frente.

| Data | Ferramenta | Tópico / Escopo do Chat | Link do Chat / Registro |
| :--- | :--- | :--- | :--- |
| DD/MM/AAAA | **Claude 3.5 Sonnet** | Definição da Arquitetura e Prompt Base | [Acessar Chat](https://link-do-chat-aqui) |
| DD/MM/AAAA | **ChatGPT (GPT-4o)** | Resolução de bugs e M-code do Power Query | [Acessar Chat](https://link-do-chat-aqui) |
| DD/MM/AAAA | **Gemini Advanced** | Análise de concorrência e modelo de dados | [Acessar Chat](https://link-do-chat-aqui) |
| DD/MM/AAAA | **Lovable / Cursor** | Prototipagem de UI e lógica do app | [Acessar Chat](https://link-do-chat-aqui) |

---

## 📁 Estrutura do Repositório

Descreva brevemente a organização de pastas e arquivos presentes neste repositório:

```text
├── docs/               # Documentações técnicas e especificações
├── src/                # Código-fonte ou scripts (Power Query, Python, React, etc.)
├── prompts/            # Prompts do sistema e instruções de IA
├── templates/          # Arquivos de modelo (.xlsx, .pbix, .json)
└── README.md           # Este arquivo de documentação
