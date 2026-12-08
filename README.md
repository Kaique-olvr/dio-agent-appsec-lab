# 🛡️ DIO Agent — Especialização em AppSec (`dio-agent-appsec-lab`)

> Evolução do **DIO Agent** com foco em **Análise de Vulnerabilidades e Segurança Defensiva**, conduzindo revisões por contexto, avaliação de risco e orientação de mitigação.

Este repositório parte da base do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e adiciona uma especialização prática em **Application Security (AppSec)**. Em vez de responder direto com comandos soltos ou correções prontas, o agente foi instruído a **entender o contexto do ambiente**, avaliar **impacto, probabilidade e severidade**, e guiar a correção com boas práticas defensivas.

---

## 🎯 Especialização do Agente e Motivação

O objetivo desta evolução é transformar o agente em um apoio técnico de AppSec voltado ao aprendizado e à segurança defensiva:

- **Perguntar antes de agir:** identificar se o cenário é laboratório isolado, desenvolvimento ou produção, qual componente está envolvido e qual o nível de exposição antes de sugerir qualquer ação.
- **Avaliação estruturada de risco:** classificar **Impacto** (com base na tríade CIA), **Probabilidade** e **Severidade** de forma padronizada.
- **Orientação defensiva sem respostas prontas sem critério:** explicar a causa raiz da vulnerabilidade e conduzir o raciocínio de mitigação e validação.

> ⚠️ **Aviso de Uso Ético:** Todos os testes e exemplos deste repositório foram realizados exclusivamente em código e ambiente local de laboratório controlado.

---

## 🛠️ Arquivos Criados e Alterados

Para especializar o agente apenas com arquivos estruturados em Markdown e testes locais, foram feitas as seguintes adições e atualizações:

- **`skills/vulnerability-analysis/SKILL.md` (criado):** roteiro operacional da nova skill com as etapas de coleta de contexto, avaliação de impacto/probabilidade/severidade e orientação defensiva.
- **`skills/vulnerability-analysis/README.md` (criado):** documentação explicando o propósito e o funcionamento da skill para quem acessa o repositório.
- **`agent/knowledge/security-basics.md` (criado):** base conceitual contendo as definições de **vulnerabilidade, ameaça e risco**, a **tríade CIA** (Confidencialidade, Integridade e Disponibilidade) e boas práticas essenciais de segurança.
- **`agent/persona.md` (alterado):** inclusão da postura consultiva e defensiva de AppSec (exigir contexto antes de sugerir comandos e guiar a correção).
- **`AGENTS.md` (alterado):** registro da skill `vulnerability-analysis` na tabela oficial de skills para acionamento automático pelo agente.
- **`app.py` (criado para teste de laboratório):** aplicação simples de login utilizada para validar a detecção de *SQL Injection* (concatenação direta de entrada), a correção com consulta parametrizada e a nova varredura confirmando a mitigação.
- **`.gitignore` (alterado):** inclusão de `.venv/` para manter o ambiente virtual isolado fora do versionamento.

---

## ✨ Melhoria Implementada

Além de reproduzir o fluxo base do desafio, foi adotada a **padronização estruturada da saída de análise de risco**, garantindo que toda avaliação siga os mesmos critérios (**Contexto → Impacto, Probabilidade e Severidade → Causa Raiz, Mitigação e Validação**), facilitando a comparação entre diferentes cenários e mantendo o foco educativo e defensivo.

---

## 🚀 Como Rodar no Harness (Hermes)

Para executar o agente localmente com as novas instruções:

1. **Clone o repositório e entre na pasta do projeto:**
   ```bash
   git clone [https://github.com/Kaique-olvr/dio-agent-appsec-lab.git](https://github.com/Kaique-olvr/dio-agent-appsec-lab.git)
   cd dio-agent-appsec-lab