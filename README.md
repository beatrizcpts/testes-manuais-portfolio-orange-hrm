#  Projeto de Testes Manuais (QA) — OrangeHRM

Este repositório reúne a documentação de Quality Assurance (QA) Manual desenvolvida para o sistema de gestão de recursos humanos **OrangeHRM (OS 5.9)**. O objetivo deste projeto é validar fluxos essenciais de autenticação e gestão de colaboradores (CRUD), garantindo a qualidade funcional, a integridade dos dados e a segurança da sessão.

##  Sobre o Projeto
* **Aplicação Testada:** [OrangeHRM Demo](https://orangehrmlive.com)
* **Analista de QA:** Beatriz Pontes
* **Data de Execução:** 02/11/2026
* **Ambiente de Testes:** Windows 11 Home 26H2 | Google Chrome v156.0.8078.48 (64 bits)
* **Abordagem:** Testes funcionais de caixa-preta baseados em critérios de aceitação (formato *Given / When / Then*).

---

##  Resumo da Execução

| Módulo / Funcionalidade | Casos Executados | ✅ Passou (OK) | ❌ Falhou (NOK) | Relatório (Word) |
| :--- | :---: | :---: | :---: | :--- |
| **Login** | 10 | 9 | 1 | [RE Login GestP.docx](./relatorios-evidencias/RE%20Login%20GestP.docx) |
| **Logout** | 2 | 1 | 1 | [RE_Logout_Beatriz.docx](./relatorios-evidencias/RE_Logout_Beatriz.docx) |
| **Recuperação de Palavra-Passe** | 4 | 3 | 1 | [RE_Recuperacao_Palavra_Passe_Beatriz GestP.docx](./relatorios-evidencias/RE_Recuperacao_Palavra_Passe_Beatriz%20GestP.docx) |
| **Lista de Funcionários (RF-04)** | 7 | 7 | 0 | [RE_Lista_Funcionarios_Beatriz.docx](./relatorios-evidencias/RE_Lista_Funcionarios_Beatriz.docx) |
| **Editar Dados de Funcionário (RF-06)** | 5 | 5 | 0 | [Relatorio_de_Evidencias_Editar_Dados_Funcionario.docx](./relatorios-evidencias/Relatorio_de_Evidencias_Editar_Dados_Funcionario.docx) |
| **Eliminar Funcionário (RF-07)** | 5 | 5 | 0 | [Relatorio_de_Evidencias_Eliminar_Funcionario.docx](./relatorios-evidencias/Relatorio_de_Evidencias_Eliminar_Funcionario.docx) |
| **TOTAL** | **33** | **30** | **3** | — |

---

## 🐞 Bug Reports Identificados

Durante os testes, foram identificadas e documentadas **3 falhas funcionais** (com passos para reprodução, evidências visuais, análise de impacto e recomendações técnicas de correção):

| ID | Título | Gravidade | Prioridade | Relatório (Word) |
| :--- | :--- | :---: | :---: | :--- |
| **BUG-001** | Tentar voltar à página interna através do botão de recuar do browser | Alta | Média | [Bug Report Logout.docx](./bug-reports/Bug%20Report%20Logout.docx) |
| **BUG-002** | Erro 504 Gateway Time-out ao submeter pedido de recuperação de password | Média | Média | [Bug Report PP.docx](./bug-reports/Bug%20Report%20PP.docx) |
| **BUG-003** | Login permite acesso com utilizador sem respeitar *case-sensitive* | Média | Média | [Bug Report Login.docx](./bug-reports/Bug%20Report%20Login.docx) |

---

## 📂 Estrutura do Repositório
* 📁 **`relatorios-evidencias/`** — Relatórios completos de execução de casos de teste com capturas de ecrã.
* 📁 **`bug-reports/`** — Documentação detalhada dos defeitos encontrados durante os testes.
