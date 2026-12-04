# Homologação do backend v1.0.0-rc.22

> **Data:** 04/12/2026 · **Ambiente:** homologação (`master` do `pulseira-verde-backend`, Cloud Run `saude-monitor-backend-hom`, banco `saude_monitor_hom`)
> **Rc anterior do backend:** [`backend-v1.0.0-rc.21`](./backend-v1.0.0-rc.21.md) (02/12/2026) · **Origem:** `develop` do `pulseira-verde-backend` em `3b6afcc` (merge do PR #32)
> **Responsável pela validação:** Gabriel Vogado (PO)

Esta rc leva ao backend de homologação a contagem de feedbacks dos últimos 90 dias para o painel
administrativo (F-11, M-096, pulseira-verde-backend #32). É um endpoint novo, só ADMIN; nenhum
contrato existente muda, então o app segue compatível e não ganha rc nova.

---

## 1. Como esta rc é gerada

1. **Só o backend.** PR `develop` → `master` no `pulseira-verde-backend`. No merge, o
   `cd-homologacao.yml` calcula a versão pelo `version` do `build.gradle` (`1.0.0`) e pela última
   tag do backend (`rc.21`): **`v1.0.0-rc.22`**. Publica o Cloud Run `saude-monitor-backend-hom`,
   roda os smoke tests, confere a URL fixa e cria a tag e a pré-release, sem anexo.
2. **App** sem rc nova: o APK de teste continua o da rc.22 ([`v1.0.0-rc.22.md`](./v1.0.0-rc.22.md)).
3. **Painel admin** não tem homologação e fica fora desta rc. O card "Feedbacks (90 dias)"
   (pulseira-verde-admin #5) é o consumidor do endpoint novo.

**Par usado no teste:** APK `rc.22` + backend `rc.22`.

**Se o pipeline falhar:** nenhuma tag é criada, e o `alarme-cd.yml` abre a issue "CD vermelho"
para a `master` do backend. O Cloud Run segue servindo a revisão da rc.21; corrigir na `develop` e
promover de novo, reaproveitando o número `rc.22`.

**Rollback:** republicar a revisão anterior do Cloud Run `saude-monitor-backend-hom` (a da rc.21).
Nenhuma migração ou índice novo entra nesta rc.

---

## 2. O que entrou desde a rc.21

### Backend (`pulseira-verde-backend`)

| Assunto | PR | Melhoria |
|---|---|---|
| `GET /api/v1/admin/feedbacks/contagem` (ADMIN): total de feedbacks criados nos últimos 90 dias, sem feedback individual (RN-19), contado pelo índice de `criadoEm` | #32 | M-096 |

### App, Painel Admin e documentação

- App: sem rc nova; o APK de teste é o da rc.22.
- Painel sem homologação; cards da visão geral no pulseira-verde-admin #5.
- Documentação: De-Para, Especificação da API §3.4 e M-096 (pulseira-verde-docs #32) e este registro.

---

## 3. Roteiro de homologação

### 3.1 Contagem de feedbacks (#32, novo nesta rc)

- [ ] O CD de homologação fica verde, com os três smoke tests.
- [ ] `GET /api/v1/admin/feedbacks/contagem` sem token responde **401**.
- [ ] Com token de uma conta USER responde **403**.
- [ ] Com token ADMIN responde **200** com `total`, `dias: 90`, `desde` e `ate`, e nenhum campo de
      feedback individual. O `total` bate com
      `db.feedbacks.countDocuments({ criadoEm: { $gte: <desde> } })` no `saude_monitor_hom`.

### 3.2 Regressão rápida no app (APK rc.22)

- [ ] Envio e edição de avaliação, mapa e detalhe de hospital funcionam como na rc.21.

### 3.3 Roteiros anteriores

- [ ] [Roteiro do backend rc.21](./backend-v1.0.0-rc.21.md#3-roteiro-de-homologação), ainda não
      preenchido, e dentro dele os das rcs anteriores.

---

## 4. Resultado

| Item | Situação | Observação |
|---|---|---|
| Pipeline do backend (`pulseira-verde-backend`) | _a preencher_ | |
| Roteiro 3.1 (contagem de feedbacks) | _a preencher_ | |
| Roteiro 3.2 (regressão no app) | _a preencher_ | |
| Roteiro 3.3 (rc.21 do backend) | _a preencher_ | |
| Decisão | _a preencher_ | Aprovada vira `release/1.0.0` (MANUAL §3.4) |
