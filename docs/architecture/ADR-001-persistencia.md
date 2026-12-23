# ADR-001 — Persistência local e remota do Hub Acadêmico

- Status: decisão provisória para desenvolvimento; produção depende da prova de compatibilidade.
- Data: 2026-12-23
- Issue: #13
- Escopo: Node-RED e persistência; nenhuma alteração no banco remoto ou em dados existentes.

## Contexto

O backend atual usa Node-RED, node-red-contrib-cloudantplus e o banco IBM Cloudant hub-academico-10. O app conversa somente com a API HTTP do Node-RED.

Modelo documentado:
- publicacao: _id, _rev (gerenciado pelo banco), tipo, título, descrição, autores, ano, área, subárea, disciplina, curso, instituição, links, usuarioId e criadoEm.
- avaliacao: _id determinístico no formato avaliacao:<publicacao>:<usuario>, publicacaoId, usuarioId e nota.
- usuario: _id, nome, curso e criadoEm.

O fluxo usa CRUD, consultas Mango, filtros e revisão para concorrência. A documentação atual informa ordenação no Node-RED, sem sort Mango, e limite de consulta de até 5.000 documentos. Bookmark/paginação ainda precisa ser validado.

## Decisão

1. Preservar IBM Cloudant Lite como banco remoto de referência e integração atual. Não apagar, substituir, migrar ou modificar dados reais.
2. Executar ambiente local em Docker Compose, com Node-RED e Apache CouchDB local. Isso oferece persistência local/offline para desenvolvimento; Cloudant Lite permanece remoto e não roda dentro do Docker.
3. Não presumir compatibilidade do nó CloudantPlus com CouchDB. Testar primeiro a API HTTP/Mango; se CloudantPlus falhar, usar REST nativo no Node-RED.
4. Manter o contrato HTTP do iOS independente do provedor. O app nunca acessa o banco diretamente.
5. Não migrar documentos até concluir compatibilidade, backup/restauração e rollback.

## Ambientes

- Local: iPhone/cliente → Node-RED no Docker → CouchDB no Docker, persistido em volume.
- Remoto: iPhone/cliente → Node-RED remoto → IBM Cloudant Lite via CloudantPlus/API.
- Para o iPhone acessar o ambiente local, ambos devem estar na mesma Wi-Fi e o app deve usar o IP LAN do notebook, não localhost.
- Cloudant Lite requer internet e é serviço gerenciado IBM Cloud.

## Alternativas

| Opção | Vantagens | Limitações | Decisão |
|---|---|---|---|
| IBM Cloudant Lite | Preserva integração atual; API compatível com CouchDB | Remoto, internet, quotas e dependência IBM | Manter como referência |
| Apache CouchDB em Docker | Local/offline, volume persistente, HTTP e Mango | Administração local; diferenças e CloudantPlus precisam de teste | Prova local |
| PostgreSQL | Relacional, transações e SQL | Remodelar documentos, consultas e migração | Não adotar agora |
| Supabase | PostgreSQL gerenciado, Auth e RLS | Provedor externo, quotas e adaptação da API | Não adotar agora |
| Híbrido Cloudant + CouchDB | Mesmo contrato API em dev local e remoto | Requer testes de portabilidade e dois alvos operacionais | Alvo provisório |

## Matriz de compatibilidade — testes pendentes

| Operação | Cloudant atual | CouchDB local | Evidência exigida |
|---|---|---|---|
| Criar documento com _id | Usada | PUT /{db}/{id} | Publicação, usuário e avaliação |
| Ler por _id | Usada | GET /{db}/{id} | Existente e inexistente |
| Atualizar com _rev | Usada | Revisão obrigatória | Concorrência e conflito 409 |
| Excluir com _rev | Usada | Revisão obrigatória | Exclusão e conflito |
| Mango _find | Usada | API Mango | Filtros por colecao, tipo, área, ano e usuário |
| Índices Mango | Sem sort documentado | Índices locais | Consulta com/sem índice |
| Limite e bookmark | Limite até 5.000; bookmark não validado | Validar comportamento | Paginação sem perda/duplicação |
| Autenticação | API key no CloudantPlus | Usuário/senha CouchDB | Segredos apenas no servidor |
| CloudantPlus | Integração atual | Não presumir compatibilidade | Teste real; REST nativo como fallback |
| Backup/restauração | A validar | A validar | Restaurar banco descartável |

Nenhum teste de interoperabilidade está marcado como aprovado nesta ADR.

## Custo e operação

- Cloudant Lite: sem custo dentro dos limites vigentes do plano; sujeito a quotas e política IBM.
- CouchDB local: sem cobrança por requisição; custo de hardware, armazenamento, energia, backup e manutenção.
- PostgreSQL: software livre, mas exige remodelagem e operação.
- Supabase: plano gratuito sujeito a limites e política comercial; não atende operação offline integral.

Confirmar limites e preços vigentes antes de qualquer decisão de produção.

## Segurança, backup e rollback

- App conversa somente com Node-RED; nenhuma credencial do banco entra no iOS.
- Credenciais CouchDB ficam em .env local, fora do Git. Usar senha forte e não expor 5984 à internet.
- Docker Compose publica portas em 127.0.0.1 por padrão. Para teste físico na LAN, alterar o bind conscientemente e restringir o firewall à rede privada.
- Criar backup lógico antes de qualquer migração; restaurar primeiro em banco descartável e comparar contagens e amostras por colecao.
- Rollback: apontar Node-RED para o Cloudant Lite já existente. Não escrever no Cloudant durante testes locais.
- Usar fixtures sintéticas; não copiar dados reais de usuários.

## Plano incremental da prova de conceito

1. Subir Node-RED e CouchDB por Docker Compose com volumes persistentes.
2. Criar banco descartável e credenciais locais.
3. Reproduzir fixtures sintéticas dos três tipos de documento.
4. Executar CRUD, _rev, Mango, filtros, índices, limite e paginação.
5. Exercitar operações pelos nós Node-RED: CloudantPlus e, se necessário, REST nativo.
6. Executar backend/node-red/testes/testar-fluxo.js e acrescentar testes de integração contra CouchDB real.
7. Validar API pelo iPhone na mesma Wi-Fi, sem alterar a base remota.
8. Registrar diferenças, backup/restauração e decisão final.

## Consequências

Desenvolvimento local pode operar sem internet após baixar imagens Docker. Cloudant Lite permanece disponível para integração remota. Compatibilidade do fluxo atual não está comprovada até execução dos testes. Decisão final de produção e migração exigem aprovação explícita.

## Critérios para encerrar Issue #13

- [ ] Confirmar campos reais e consultas do fluxo.
- [ ] Executar e registrar matriz de compatibilidade CouchDB.
- [ ] Confirmar CloudantPlus ou validar REST nativo.
- [ ] Validar backup/restauração em banco descartável.
- [ ] Comparar limites e custos atuais das opções.
- [ ] Aprovar arquitetura final antes de migração.
