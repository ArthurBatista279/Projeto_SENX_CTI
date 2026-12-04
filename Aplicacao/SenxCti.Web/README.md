# SENX Web · 2.0.0.0

Fonte única: `wwwroot`. A API .NET serve estes arquivos na mesma origem (`http://localhost:5080`) e a sessão usa cookie `HttpOnly` + proteção `CSRF`.

Execute `npm start` na raiz do repositório, em `Aplicacao` ou em `Aplicacao/SenxCti.Web` e abra `http://localhost:5080`. O comando inicia a API SENX que serve esta interface; o `TranscribeTest` é um projeto separado na porta `5081`. Os dados e alterações vêm do PostgreSQL. Sem backend ou banco disponível, a interface apresenta o erro e permite tentar novamente.

## Principais fluxos da interface (2.0.0.0)

- **Ligações (`#ligacoes`):** Consulta de chamadas com KPI de **Ligações Críticas**, destaque lateral de revisão pendente sobrepondo prioridades até validação, reprodução de áudio protegida, exportação CSV (restrita a `Administrador`) e modal **Enviar gravação** (`upload.js`) com trava de atendente para `Colaborador`.
- **Clientes (`#clientes`):** Cadastro, edição e busca de clientes (`DadosCliente`) com múltiplos atendentes, indicadores de consentimento ativo, total de ligações vinculadas e filtro direto para visualizar as chamadas de um cliente.
- **Resumos, Relatórios e Rankings:** Tela de **Resumos** com checklist de compromissos editáveis na revisão humana e bloco acionável de **Auditoria de Atendimento**; **Relatórios** com alertas de criticidade, prioridades no recorte e **exportação visual em PDF (A4)** compatível com CSP (restrita a `Administrador`); **Rankings** por equipe/período com exportação CSV restrita a `Administrador`.
- **Administração e Configurações:** Gestão de colaboradores/acessos, departamentos/equipes (com atribuição de **liderança responsável** restrita a usuários `Administrador`), catálogo de critérios de análise e perfil/senha do usuário conectado.

Testes unitários e de fluxo de interface: `npm test` (`tests/app.test.mjs`). Testes de navegador com Playwright (`tests/delivery.browser.cjs` e `tests/roles.browser.cjs`) são opcionais e executados pela suíte de integração. O [README da raiz](../../README.md) descreve configuração e limites.

## Gestão e ranking

Colaboradores têm ações distintas Editar e Ativar/Desativar, com filtro de status. Clientes podem ter múltiplos atendentes. Ranking mostra qualidade validada, duração média e contagens, com busca, paginação e CSV. Relatórios têm filtro de status, paginação e exclusão administrativa. Critérios são globais, com salvamento por edição; não há configuração por departamento.

Validação adicional com API simulada: `node Aplicacao/SenxCti.Web/tests/fluxos.browser.cjs` e `node Aplicacao/SenxCti.Web/tests/gestao.browser.cjs`, na raiz, exigem Playwright e navegador compatível. Não são testes do Neon real.

## Prioridades e permissões na v2.0.0.0

A versão `2.0.0.0` exibe `v2.0.0.0` na interface e consolida `priority` (`0` normal, `1` média, `2` alta) e `priorityReason` independentes da nota, ordenando por prioridade antes da data. Ações de revisão humana, banner de pendências e exportações (CSV/PDF) são exclusivas do perfil `Administrador`. Bancos antigos anteriores à prioridade precisam de `Banco_De_Dados/migrations/1.5.1-prioridade-analise.sql`.
