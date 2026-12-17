#  Projeto de Testes Manuais (QA) — OrangeHRM

Este repositório reúne a documentação de Quality Assurance (QA) Manual desenvolvida para o sistema de gestão de recursos humanos **OrangeHRM (OS 5.9)** [0.1.1, 0.1.2, 0.1.3, 0.1.4, 0.1.5, 0.1.6, 0.1.7, 0.1.8, 0.1.9]. O objetivo deste projeto é validar fluxos essenciais de autenticação e gestão de colaboradores (CRUD), garantindo a qualidade funcional, a integridade dos dados e a segurança da sessão [0.1.1, 0.1.2, 0.1.3, 0.1.4, 0.1.5, 0.1.6, 0.1.7, 0.1.8, 0.1.9].

##  Sobre o Projeto
* **Aplicação Testada:** [OrangeHRM Demo](https://orangehrmlive.com) [0.1.1, 0.1.2, 0.1.3, 0.1.9]
* **Analista de QA:** Beatriz Pontes [0.1.1, 0.1.2, 0.1.3, 0.1.4, 0.1.5, 0.1.6, 0.1.7, 0.1.8, 0.1.9]
* **Data de Execução:** 02/11/2026 [0.1.4, 0.1.5, 0.1.6, 0.1.7, 0.1.8, 0.1.9]
* **Ambiente de Testes:** Windows 11 Home 26H2 | Google Chrome v156.0.8078.48 (64 bits) [0.1.4, 0.1.5, 0.1.6, 0.1.7, 0.1.8, 0.1.9]
* **Abordagem:** Testes funcionais de caixa-preta baseados em critérios de aceitação (formato *Given / When / Then*) [0.1.1, 0.1.2, 0.1.3, 0.1.4, 0.1.5, 0.1.6, 0.1.7, 0.1.8, 0.1.9].

##  Escopo Testado
Foram planeados e executados **33 casos de teste** divididos em 6 módulos principais [0.1.4, 0.1.5, 0.1.6, 0.1.7, 0.1.8, 0.1.9]:
1. **Login (10 CTs):** Validação de credenciais, campos obrigatórios, segurança da máscara de palavra-passe, bloqueio de acesso direto por URL e sensibilidade a maiúsculas/minúsculas (*case-sensitive*) [0.1.9].
2. **Logout (2 CTs):** Encerramento de sessão pelo menu do utilizador e comportamento do cache ao utilizar o botão "Voltar" do navegador [0.1.7].
3. **Recuperação de Palavra-Passe (4 CTs):** Fluxo de redefinição de senha, validação de campo obrigatório, cancelamento e submissão de pedido [0.1.5].
4. **Lista de Funcionários — RF-04 (7 CTs):** Carregamento de registos, pesquisa por nome e ID, filtros combinados, limpeza de pesquisa e paginação [0.1.8].
5. **Editar Dados de Funcionário — RF-06 (5 CTs):** Alteração de nome/apelido, validação de campos obrigatórios, preenchimento de dados pessoais, validação de datas inválidas e atualização na listagem [0.1.6].
6. **Eliminar Funcionário — RF-07 (5 CTs):** Eliminação individual e em lote, cancelamento na janela de confirmação e validação da remoção na pesquisa [0.1.4].

##  Resultados Obtidos
* **Total de Testes Executados:** 33 [0.1.4, 0.1.5, 0.1.6, 0.1.7, 0.1.8, 0.1.9]
* **Aprovados (OK):** 30 (90,9%) [0.1.4, 0.1.5, 0.1.6, 0.1.7, 0.1.8, 0.1.9]
* **Reprovados (NOK):** 3 (9,1%) [0.1.5, 0.1.7, 0.1.9]

###  Defeitos Reportados (*Bug Reports*)
Durante os testes, foram identificadas e documentadas **3 falhas funcionais** (com passos para reprodução, evidências visuais, análise de impacto e recomendações técnicas de correção) [0.1.1, 0.1.2, 0.1.3]:
* **BUG-001 (Gravidade Alta):** Acesso indevido a páginas internas em cache através do botão "Voltar" do browser após o logout [0.1.1].
* **BUG-002 (Gravidade Média):** Erro `504 Gateway Time-out` ao submeter o pedido de recuperação de palavra-passe com utilizador válido [0.1.2].
* **BUG-003 (Gravidade Média):** Autenticação bem-sucedida ao inserir o nome de utilizador sem respeitar *case-sensitive* (`AdmiN`) [0.1.3].

##  Como Explorar este Repositório
Todos os relatórios detalhados (incluindo capturas de ecrã de cada passo executado) estão disponíveis em formato Word (`.docx`) nas pastas acima:
* 📁 **`evidencias-testes/`** — Relatórios de execução divididos por funcionalidade.
* 📁 **`bug-reports/`** — Relatórios detalhados de cada defeito encontrado.
