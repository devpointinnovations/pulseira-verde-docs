# Homologação do backend v1.0.0-rc.21

> **Data:** 02/12/2026 · **Ambiente:** homologação (`master` do `pulseira-verde-backend`, Cloud Run `saude-monitor-backend-hom`, banco `saude_monitor_hom`)
> **Rc anterior do backend:** [`backend-v1.0.0-rc.20`](./backend-v1.0.0-rc.20.md) (25/11/2026) · **Origem:** `develop` do `pulseira-verde-backend` em `2381548` (merge do PR #30), com CI e CD de dev verdes
> **Responsável pela validação:** Gabriel Vogado (PO)

Esta rc leva ao backend de homologação as migrações versionadas de índices (ARQ-07, M-095,
pulseira-verde-backend #30) e um comentário no CD que serviu para validar a pré-release `dev`
(#29). Não muda nenhum contrato da API: o app da rc.22 segue compatível e não ganha rc nova.

**Primeira subida da homologação sem o auto-index.** O perfil `hom` passa a ter
`spring.data.mongodb.auto-index-creation=false`, e os índices vêm da migração
`V001IndicesIniciais`. No banco de dev, que já tinha os índices das anotações, o deploy de
02/12/2026 subiu sem conflito (smoke test do filtro por raio com 209 estabelecimentos). O banco de
homologação nunca foi medido: se tiver algum índice antigo no mesmo campo com outro nome ou outra
opção, a v1 falha e a nova revisão não sobe.

---

## 1. Como esta rc é gerada

1. **Só o backend.** PR `develop` → `master` no `pulseira-verde-backend`. No merge, o
   `cd-homologacao.yml` calcula a versão pelo `version` do `build.gradle` (`1.0.0`) e pela última
   tag do backend (`rc.20`): **`v1.0.0-rc.21`**. Publica o Cloud Run `saude-monitor-backend-hom`,
   roda os smoke tests, confere a URL fixa e cria a tag e a pré-release, sem anexo.
2. **App** sem rc nova: o APK de teste continua o da rc.22 ([`v1.0.0-rc.22.md`](./v1.0.0-rc.22.md)).
3. **Painel admin** não tem homologação e fica fora desta rc.

**Par usado no teste:** APK `rc.22` + backend `rc.21`.

**Se o pipeline falhar:** nenhuma tag é criada, e o `alarme-cd.yml` abre a issue "CD vermelho"
para a `master` do backend. Se a nova revisão não subir por causa da migração, o Cloud Run segue
servindo a revisão da rc.20 (revisão que não fica pronta não recebe tráfego). Ler o log da revisão
nova, procurando `[Migracoes]` e o erro do MongoDB (`IndexOptionsConflict` ou
`IndexKeySpecsConflict`), corrigir na `develop` com uma migração nova e promover de novo; o número
`rc.21` é reaproveitado.

**Rollback:** republicar a revisão anterior do Cloud Run `saude-monitor-backend-hom` (a da rc.20).
A rc.20 sobe com o auto-index ligado e convive com os mesmos índices; a coleção
`migracoes_aplicadas` fica no banco sem ser lida.

---

## 2. O que entrou desde a rc.20

### Backend (`pulseira-verde-backend`)

| Assunto | PR | Melhoria |
|---|---|---|
| Migrações versionadas de índices: `Migracao`, `ExecutorMigracoes` (antes da porta abrir e dos seeds, sob a `TravaDistribuida`, registro em `migracoes_aplicadas`, falha derruba a subida) e `V001IndicesIniciais` com os 27 índices das anotações; `auto-index-creation=false` nos perfis `hom` e `prod` | #30 | M-095 |
| Comentário no fim do `cd-backend-google.yml` para validar a pré-release `dev` (sem mudança de comportamento) | #29 | M-094 |

### App, Painel Admin e documentação

- App: sem rc nova; o APK de teste é o da rc.22.
- Painel sem homologação.
- Documentação: ARQ-07 no De-Para e M-095 (pulseira-verde-docs #29) e este registro.

---

## 3. Roteiro de homologação

### 3.1 Migrações versionadas (#30, novo nesta rc)

- [ ] O CD de homologação fica verde, com os três smoke tests (aplicação e banco, acesso ao
      MongoDB, filtro por raio).
- [ ] No log da revisão nova do Cloud Run aparece `[Migracoes] Aplicando v1` e
      `[Migracoes] v1 aplicada`.
- [ ] No banco `saude_monitor_hom`, `db.migracoes_aplicadas.find()` traz um documento com
      `_id: 1`.
- [ ] `db.hospitais.getIndexes()` mostra `geofence_2dsphere`, `localizacao_2dsphere`,
      `idx_ativo_tipo`, `cnpj`, `codigoCnes`, `importKey` e `regiaoAdministrativa`, sem índice
      duplicado no mesmo campo.
- [ ] Uma nova subida (republicar a mesma revisão ou um novo deploy) registra no log que o banco
      está em dia, sem aplicar a v1 de novo.

### 3.2 Regressão rápida no app (APK rc.22)

- [ ] Mapa com o filtro por raio, detalhe de hospital, login e check-in funcionam como na rc.20
      (são os caminhos que dependem de índice: 2dsphere, `email` único, visita).

### 3.3 Roteiros anteriores

- [ ] [Roteiro do backend rc.20](./backend-v1.0.0-rc.20.md#3-roteiro-de-homologação), ainda não
      preenchido, e dentro dele os das rcs anteriores.

---

## 4. Resultado

| Item | Situação | Observação |
|---|---|---|
| Pipeline do backend (`pulseira-verde-backend`) | _a preencher_ | |
| Roteiro 3.1 (migrações versionadas) | _a preencher_ | |
| Roteiro 3.2 (regressão no app) | _a preencher_ | |
| Roteiro 3.3 (rc.20 do backend) | _a preencher_ | |
| Decisão | _a preencher_ | Aprovada vira `release/1.0.0` (MANUAL §3.4) |
