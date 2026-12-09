# 🔁 Histórico de Melhorias Aplicadas

> **Como funciona:** o Product Owner observa um comportamento a corrigir → a
> observação é registrada em [`skill-observations/`](../../skill-observations/) →
> a proposta de alteração vai para [`skill-updates/`](../../skill-updates/) → o PO
> decide → **o que efetivamente entrou é registrado aqui, com o PR**.
>
> Padrão adotado: *One Skill to Rule Them All*
> (https://github.com/rebelytics/one-skill-to-rule-them-all, CC BY 4.0).
>
> **Regra permanente:** toda alteração futura de processo ou de comportamento do
> agente ganha uma linha nesta tabela, com data, origem, PR e o efeito esperado.
> Sem a linha, a melhoria não está entregue.

---

## Índice de melhorias

| # | Data | Origem | O que mudou | PR | Estado |
|---|---|---|---|---|---|
| **M-001** | 02/09/2026 | [OBS-001](../../skill-observations/OBS-001-skill-pela-linguagem-do-arquivo.md) | Skill escolhida pela linguagem do arquivo, não pela proximidade da instalação: correção de backend chama `java`, não `expo-skills` | — (aplicada via #63) | ✅ Aplicada — registro reconstituído em 03/09/2026 |
| **M-002** | 03/09/2026 | [OBS-002](../../skill-observations/OBS-002-ativacao-de-skills-por-dominio.md) → [UPD-002](../../skill-updates/UPD-002-matriz-de-roteamento-de-skills.md) | Matriz de roteamento de skills por área + hook `SessionStart` que a injeta em toda sessão | #63 | ✅ Aplicada |
| **M-003** | 03/09/2026 | [OBS-003](../../skill-observations/OBS-003-skill-anunciada-nao-e-skill-ativada.md) → [UPD-003](../../skill-updates/UPD-003-portao-verificavel-e-escopo-de-skills.md) | Anunciar ≠ ativar; portão de `code-review` pulado em 3 PRs; `lobehub-react` sai da matriz de `frontend/` | #68 | 🟡 Parcial — item 1 aplicado, 2 e 3 dependem do PO |
| **M-004** | 04/09/2026 | Observação direta do PO (§ M-004) | Régua de 90% para **todo** o frontend + validação por mutação como parte de escrever teste + piso do `coverageThreshold` sobe a cada onda (70/58/65/70 → 78/66/76/79 → 79/67/77/80 → 90) | (Onda 1) | ✅ Aplicada |
| **M-005** | 06/09/2026 | BUG-07, relatado pelo PO em uso real | Smoke test de deploy que exercita a rota geoespacial: o portão antigo batia num `find()` sem índice e aprovou um deploy com a F-07 devolvendo HTTP 500 | (este PR) | ✅ Aplicada |
| **M-006** | 06/09/2026 | BUG-08, relatado pelo PO em uso real | Validação de servidor alimentada por dado do próprio cliente não valida nada + configuração que não migra o dado já gravado não corrige nada | (este PR) | ✅ Aplicada |
| **M-007** | 06/09/2026 | `code-review` sobre o PR #85 (achados suplementares) | Migração/reconciliador que faz *read-modify-write* do documento inteiro perde edição administrativa concorrente; corrigido para update parcial atômico tocando só os campos da migração | #85 | ✅ Aplicada |
| **M-008** | 08/09/2026 | Auditoria de código morto/lógica ambígua/erros silenciosos (pedido direto do PO) | 4 erros silenciosos críticos de auth/LGPD corrigidos: cadastro duplicado "com sucesso" (201), logout que mascarava falha real de revogação, seed de admin com senha vazia sem aviso, exclusão de conta afirmando remover uma coleção nunca escrita | #98 | ✅ Aplicada |
| **M-009** | 08/09/2026 | Auditoria de código morto/lógica ambígua/erros silenciosos (pedido direto do PO), mesmo pedido do M-008 | 5 bugs de comportamento do frontend corrigidos: geofencing nativo não parava no logout/exclusão de conta; botão "Sair" do Perfil nunca revogava o refresh token no servidor; notificação de feedback abria o formulário mesmo vencido (RN-09) — e, achado do `code-review` deste mesmo PR, também abria com dados da visita errada quando a pendência já tinha sido substituída; link "Esqueci minha senha" e botão "Voltar" do cadastro sem `onPress`; telas de moderação de sugestões inacessíveis removidas | #100 | ✅ Aplicada |
| **M-010** | 08–09/09/2026 | Pedido direto do PO: verificar se a base cobre "todos os hospitais existentes" | 1 hospital público ausente da rede SES-DF adicionado (Instituto de Cardiologia e Transplantes do DF; 340 → 341). O PR #103 fechado sem merge ao interpretar o pedido de forma ampla (importar 58 privados) — escopo só rede pública; normalização compartilhada extraída do pipeline | #104 | ✅ Aplicada |
| **M-011** | 09/09/2026 | Bug relatado pelo PO em uso real (UBS 05 do Recanto das Emas ausente no mapa com "Todos") | Listagem sem filtro geoespacial (mapa "Todos" e aba Hospitais) truncava em 100/20 hospitais por chamada, sem `Sort` estável — de 340 hospitais ativos, até 240 nunca apareciam no mapa e 320 nunca na lista sem busca por nome. Corrigido: `Sort` estável (nome + id) no backend, paginação completa no mapa e scroll infinito com guard de geração/reentrância na aba Hospitais **e** no Ranking (mesma falha pré-existente, achado do `code-review` deste PR) | #105 | ✅ Aplicada |
| **M-012** | 10/09/2026 | Pedido direto do PO: "Esqueci minha senha" — o link existia sem `onPress` e foi removido em 08/09 até virar estória própria | Recuperação de senha por código de 6 dígitos (OTP): `esqueci-senha`/`redefinir-senha` sob o rate limit de `/api/v1/auth/**` já existente, token hasheado (BCrypt) com TTL 15 min, reset invalida refresh tokens anteriores, tela `EsqueciSenhaScreen`; infraestrutura de e-mail criada do zero (Resend, `@Async`). 4 achados reais do `code-review` aplicados: corrida no upsert, canal lateral de tempo, corrida no contador, precisão do `iat` | #110 | ✅ Aplicada |
| **M-013** | 10/09/2026 | Lacuna identificada pelo PO na feature de recuperação de senha (#110) | Confirmação obrigatória de e-mail no cadastro: sem verificar, um endereço com erro de digitação ou inexistente nunca recebe o código de "esqueci minha senha" e a conta fica sem recuperação. `POST /auth/registro` passa a enviar código de 6 dígitos (reaproveitando a infra de OTP generalizada), `login` recusa (403 `EMAIL_NAO_CONFIRMADO`) até a confirmação, backfill migra contas antigas para `emailVerificado=true`, tela `ConfirmarEmailScreen` guia o usuário | (este PR) | ✅ Aplicada |
| **M-014** | 16/09/2026 | Descoberto ao testar os fluxos ao vivo no Expo Web para uma tarefa de documentação (não relatado antes) | Mapa (`GeoLocalizacaoScreen`) e Detalhe do Hospital quebravam com tela preta na Web desde a migração Mapbox: `@rnmapbox/maps` é nativo, sem build Web, e os componentes chegavam `undefined`. Módulo `utils/mapkit` reexporta o SDK nativo no mobile e, via `index.web.js`, implementa o mesmo subconjunto de API com `mapbox-gl` (já dependência não usada) na Web — geofences, marcadores e o seletor de sobreposição (BUG-11) voltam a funcionar no navegador | #117 | ✅ Aplicada |
| **M-015** | 20/09/2026 | — | Mapa: card do hospital ao tocar no marcador (padrão "Decolar") | #123 | ✅ Aplicada |
| **M-016** | 22/09/2026 | — | Bottom Tabs atrás da barra de navegação do sistema (Android) | #125 | ✅ Aplicada |
| **M-017** | 22/09/2026 | — | Ambiente de homologação e APK que atualiza sem desinstalar | #126 (APK) | ✅ Aplicada |
| **M-018** | 23/09/2026 | — | Rate limit contornável por X-Forwarded-For forjado; limites por ambiente | #131 | ✅ Aplicada |
| **M-019** | 23/09/2026 | — | Testes de desempenho da homologação: métricas ao vivo, relatório e limites | #133 | ✅ Aplicada |
| **M-020** | 23/09/2026 | Pentest | `raioKm` negativo derrubava a listagem com HTTP 500 | #136 | ✅ Aplicada |
| **M-021** | 23/09/2026 | Pentest | F-02/F-03: 401 vs 403 e HSTS ausente | #138 | ✅ Aplicada |
| **M-022** | 24/09/2026 | — | Re-medição do Épico 8 (E8-01, E8-02, E8-08) | #141 | ✅ Aplicada |
| **M-023** | 24–25/09/2026 | F-11 / Épico 7 | Painel Administrativo Web: fundação e primeiras estórias | #143, #144, #145, #147, #148, #150, #151 | ✅ Aplicada |
| **M-024** | 28/09/2026 | — | Feedback pós-saída: piso de 2 min, pedido em 1 min e deep-link da notificação | #163 | ✅ Aplicada |
| **M-025** | 28/09/2026 | E7-06 | Edição de geofence no painel e o reconciliador que a desfazia | #166 | ✅ Aplicada |
| **M-026** | 28/09/2026 | — | Mapa do painel vazio após 15 min e divisões pouco legíveis | #169 | ✅ Aplicada |
| **M-027** | 29/09/2026 | — | Massa de dados de avaliações para o ambiente de desenvolvimento | #171 e #172 | ✅ Aplicada |
| **M-028** | 04/10/2026 | — | Check-in e check-out automáticos com o app fechado | #173 | ✅ Aplicada |
| **M-029** | 04/10/2026 | — | Avaliação da visita pendente até 24h (sem depender da notificação) | #175 | ✅ Aplicada |
| **M-030** | 04/10/2026 | — | Trava de contagem de testes e SonarQube Cloud na esteira | #176 | ✅ Aplicada |
| **M-031** | 04/10/2026 | — | Cobertura mínima de 90% no código novo; cobertura total que não cai | #182 | ✅ Aplicada |
| **M-032** | 05/10/2026 | SDD TanStack Query | Cliente HTTP único no app (Fase 0) | #183 | ✅ Aplicada |
| **M-033** | 05/10/2026 | SDD TanStack Query | Sessão global e cache de queries no app (Fase 1) | #184 | ✅ Aplicada |
| **M-034** | 05/10/2026 | SDD TanStack Query | Heartbeat e geofencing seguem a visita ativa em qualquer tela (Fase 2) | #185 | ✅ Aplicada |
| **M-035** | 05/10/2026 | SDD TanStack Query | Leituras de hospitais com TanStack Query (Fase 3) | #186 (via #191) | ✅ Aplicada |
| **M-036** | 05/10/2026 | SDD TanStack Query | Check-in, checkout e feedback com mutações (Fase 4) | #187 (via #191) | ✅ Aplicada |
| **M-037** | 05/10/2026 | — | Visitas longas deixam de cair como GPS_INTERROMPIDO | #188 | ✅ Aplicada |
| **M-038** | 05/10/2026 | — | Sinal da visita com o app fechado | #189 | ✅ Aplicada |
| **M-039** | 05/10/2026 | — | CI e Sonar também em PR empilhado | #190 | ✅ Aplicada |
| **M-040** | 08/10/2026 | — | Pacote `agregado` do backend passa a se chamar `indicador` | #194 | ✅ Aplicada |
| **M-041** | 14/10/2026 | — | Exclusão de conta passa a apagar aparelho, GPS e comentário | #196 | ✅ Aplicada |
| **M-042** | 14/10/2026 | — | Site público com política de privacidade, termos e exclusão de conta | #195 | ✅ Aplicada |
| **M-043** | 14/10/2026 | — | Textos legais do app alinhados à política publicada | #197 | ✅ Aplicada |
| **M-044** | 14/10/2026 | — | Aviso de localização em segundo plano no formato da Play Store | #198 | ✅ Aplicada |
| **M-045** | 14/10/2026 | — | Manifesto de release sem sobreposição de tela e sem HTTP aberto | #199 | ✅ Aplicada |
| **M-046** | 14/10/2026 | — | AAB de produção para a Play Store | #200 | ✅ Aplicada |
| **M-047** | 18/10/2026 | SEG-02 | Visita e feedback anônimos só para o aparelho dono | #206 | ✅ Aplicada |
| **M-048** | 18/10/2026 | DAD-01, ARQ-04 | Pontos de GPS apagados ao encerrar a visita; vínculo pessoal só por 90 dias | #207 | ✅ Aplicada |
| **M-049** | 18/10/2026 | SEG-01 | Só avaliação com prova de presença conta no indicador público | #208 | ✅ Aplicada |
| **M-050** | 18/10/2026 | SOL-02 | Seed e tarefas de inicialização com trava distribuída | #209 | ✅ Aplicada |
| **M-051** | 18/10/2026 | ARQ-02 | Rate limit por identidade e renovação de sessão fora do limite por IP | #210 | ✅ Aplicada |
| **M-052** | 18/10/2026 | ARQ-01, ARQ-03 | Catálogo público com cache HTTP e cache curto no filtro JWT | #211 | ✅ Aplicada |
| **M-053** | 18/10/2026 | SOL-05, ARQ-08 | Jobs periódicos disparáveis pelo Cloud Scheduler, com trava e log | #212 | ✅ Aplicada |
| **M-054** | 18/10/2026 | SOL-09, SEG-03 | E-mail de código dentro da requisição, piso de tempo e limite por destino | #213 | ✅ Aplicada |
| **M-055** | 18/10/2026 | ARQ-05, SOL-07, ARQ-09 | Contenção de falhas, pool do banco e configuração remota | #214 | ✅ Aplicada |
| **M-056** | 18/10/2026 | SEG-07, SEG-06 | Swagger fora de produção, admin sem senha padrão e contêiner sem root | #215 | ✅ Aplicada |
| **M-057** | 18/10/2026 | APP-01, APP-03 | Catálogo local no geofencing e versão mínima do app | #216 | ✅ Aplicada |
| **M-058** | 19/10/2026 | — | Nomes de métodos do Épico 9 no padrão do Java | #206 a #216 | ✅ Aplicada |
| **M-059** | 21/10/2026 | Teste de campo rc.6 | Lista sem esperar o servidor, temporizador da visita automática e checkout | #220 | ✅ Aplicada |
| **M-060** | 22/10/2026 | — | Render aposentado: sem rollback para o Render e sem keep-alive | #223 | ✅ Aplicada |
| **M-061** | 22/10/2026 | — | Lista de hospitais só baixa o catálogo quando ele muda | #224 | ✅ Aplicada |
| **M-062** | 22/10/2026 | — | Mapa lê a cópia do catálogo no aparelho | #225 | ✅ Aplicada |
| **M-063** | 22/10/2026 | — | Editar a avaliação em até 15 dias e ver o hospital no Histórico | #228 | ✅ Aplicada |
| **M-064** | 22/10/2026 | — | Mapa com um hospital só não vai ao zoom máximo | #229 | ✅ Aplicada |
| **M-065** | 23/10/2026 | — | README que apresenta o produto, com o guia técnico em Documentos/ | #232 | ✅ Aplicada |
| **M-066** | 23/10/2026 | — | Deploy do backend espera o readiness de verdade | #234 | ✅ Aplicada |
| **M-067** | 23/10/2026 | — | Alarme de CD vermelho e conferência do CD após o merge | #235 | ✅ Aplicada |
| **M-068** | 23/10/2026 | — | Checkout que chega atrasado corrige a visita encerrada sem sinal | #237 | ✅ Aplicada |
| **M-069** | 28/10/2026 | — | Crash reporting no app: erros passam a chegar ao Sentry | #240 | ✅ Aplicada |
| **M-070** | 04/11/2026 | — | Sinal e saída da visita com sessão vencida; entrada sem internet ganha saída | #243 | ✅ Aplicada |
| **M-071** | 09/11/2026 | — | Mapa volta para MapLibre, sem cobrança por usuário ativo | #244 | ✅ Aplicada |
| **M-072** | 09/11/2026 | — | Teste do teto por IP deixa de falhar na virada do minuto | #247 | ✅ Aplicada |
| **M-073** | 05/11/2026 | SEG-05, ADR-013 | Painel admin sem token no `sessionStorage`: refresh em cookie `HttpOnly` | #250 | ✅ Aplicada |
| **M-074** | 11/11/2026 | — | Projeto passa a se chamar Pulseira Verde | #253 | ✅ Aplicada |
| **M-075** | 11/11/2026 | — | Fila offline enviada com o app fechado, a cada ~15 min | #255 | ✅ Aplicada |
| **M-076** | 11/11/2026 | SEG-04 | Chave do JWT com rotação por `kid` | #256 | ✅ Aplicada |
| **M-077** | 29/10 e 16/11/2026 | — | Um repositório por área na conta devpointinnovations | backend #1, mobile #1, admin #1, docs #1 | ✅ Aplicada |
| **M-078** | 16–22/11/2026 | — | Nomes Pulseira Verde, recorte do Sonar e Sentry fora do APK | backend #4 e #5, mobile #4 e #5, admin #3 e #4, docs #3 | ✅ Aplicada |
| **M-079** | 21–23/11/2026 | — | Layout novo do app e funcionamento offline total | mobile #6 a #12, docs #6 | ✅ Aplicada |
| **M-080** | 23/11/2026 | — | Início, ícone e fonte alinhados ao design aprovado | mobile #14 e #15, docs #8 | ✅ Aplicada |
| **M-081** | 23/11/2026 | — | Uma só visita ativa por pessoa, garantida pelo banco | backend #6, docs #12 | ✅ Aplicada |
| **M-082** | 23/11/2026 | — | Teste de arquitetura impede novos ciclos e acessos diretos entre módulos | backend #7, docs #14 | ✅ Aplicada |
| **M-083** | 23/11/2026 | — | Fachadas de consulta no lugar de repository de outro módulo | backend #8, docs #14 | ✅ Aplicada |
| **M-084** | 23/11/2026 | E8-06 (parte 2) | Regras de alerta e painel de latência por rota, portáteis | backend #9 | ✅ Aplicada |
| **M-085** | 23–24/11/2026 | — | `document` de outro módulo: de 221 usos para zero | backend #10, #13, #15 a #17; docs #16 | ✅ Aplicada |
| **M-086** | 24/11/2026 | Padrão do PO | Sem tipo aninhado e `@Builder` nos records | backend #14 | ✅ Aplicada |
| **M-087** | 24/11/2026 | — | Ciclos entre módulos do backend: de 28 arestas para zero | backend #18 a #22; docs #16 | ✅ Aplicada |
| **M-088** | 24/11/2026 | — | Records de resposta com `@Builder`, em todos os módulos do backend | backend #23; docs #17 | ✅ Aplicada |
| **M-089** | 24/11/2026 | — | Controlador dos dados passa a ser a Dev Point Innovations LTDA | mobile #17; docs #18 | ✅ Aplicada |
| **M-090** | 24/11/2026 | E4-06 | Tendência simples da nota no detalhe do hospital | backend #24, mobile #19, docs #21 | ✅ Aplicada |
| **M-091** | 24/11/2026 | — | Início: busca e seleção de hospital no mapa, com folha de 3 alturas | mobile #18; docs #23 | ✅ Aplicada |
| **M-092** | 24/11/2026 | — | Início: folha limitada a 60% da tela e botão de localizar | mobile #21; docs #24 | ✅ Aplicada |
| **M-093** | 25/11/2026 | — | Check-in automático com unidades sobrepostas: avisar e escolher | backend #26; mobile #25; docs #26 | ✅ Aplicada |
| **M-094** | 25/11/2026 | — | Pré-release `dev` na aba Releases (app e backend) | mobile #27, backend #27 | ✅ Aplicada |
| **M-095** | 02/12/2026 | ARQ-07 | Migrações versionadas de índices | backend #30; docs #29 | ✅ Aplicada |
| **M-096** | 04/12/2026 | F-11 | Visão geral do painel: cards de sugestões e feedbacks com dado real | backend #32, admin #5, docs #32 | ✅ Aplicada |
| **M-097** | 08/12/2026 | — | Check-in automático com o app fechado conta a partir da entrada; Sentry no backend | mobile #31, backend #34 | ✅ Aplicada |
| **M-098** | 08/12/2026 | SEG-07 | Swagger e contrato OpenAPI só no perfil dev | backend #35 | ✅ Aplicada |
| **M-099** | 23/11/2026 | — | Plano de liberação dos mapas por região, estado, município e área | docs #5 | ✅ Mergeado |
| **M-100** | 23/11/2026 | — | Plano de migração para TypeScript e proposta de Design System do app | docs #10 | ✅ Mergeado |
| **M-101** | 23/11/2026 | — | Auditoria de arquitetura e padrões (base da R2 e da R3) | docs #11 | ✅ Mergeado |
| **M-102** | 25/11/2026 | — | README do app e GIFs do tutorial no layout atual; ícone do topo trocado | mobile #23, #24 e #26 | ✅ Mergeado |
| **M-103** | 03/12/2026 | — | Layout de auth e onboarding modernizado, navegação extraída, padronização de DX e GitFlow | mobile #30 e docs #31 | ✅ Mergeado |
| **M-104** | 09/12/2026 | — | Check obrigatório "Registro no Historico": PR de código para a develop só passa com o registro no índice | backend #36 | 🟡 Parcial — check ativo nos PRs; ruleset obrigatório pendente do PO |
| **M-105** | 09/12/2026 | — | Check obrigatório "Registro no Historico" no app | mobile #32 | 🟡 Parcial — check ativo nos PRs; ruleset obrigatório pendente do PO |
| **M-106** | 09/12/2026 | — | Check obrigatório "Registro no Historico" no painel admin | admin #6 | 🟡 Parcial — check ativo nos PRs; ruleset obrigatório pendente do PO |
| **M-107** | 09/12/2026 | — | Ajuste do check Registro no Historico: GET explicito na API e leitura do indice mergeado na develop | backend #37 | 🟡 Parcial — aguarda merge do PR de codigo e ruleset do PO |
| **M-108** | 09/12/2026 | — | Ajuste do check Registro no Historico no app | mobile #33 | 🟡 Parcial — aguarda merge do PR de codigo e ruleset do PO |
| **M-109** | 09/12/2026 | — | Ajuste do check Registro no Historico no painel admin | admin #7 | 🟡 Parcial — aguarda merge do PR de codigo e ruleset do PO |
| **M-110** | 09/12/2026 | — | Contexto do erro (etapa, status, código, idade) e 100 migalhas no crash reporting do geofencing | mobile #34 | 🟡 Em revisão — aguarda merge do PR de código e do PO |

---

## M-001 — Skill pela linguagem do arquivo (item 1 do Observer)

**Data do fato:** 02/09/2026 · **PR:** nenhum — ver "Por que não houve PR" abaixo ·
**Registro reconstituído em:** 03/09/2026

### Observação do PO

> "para as correções de back end não seria melhor chamar a skill de java ao invés
> da skill de expo?"

### Diagnóstico

O agente aplicava `expo-skills` também sobre correções de **backend** — Gradle +
Spring Boot 4.0.4 sobre Java 25. A skill `java` existia e era adequada, mas estava no
diretório **global**, enquanto `expo-skills` era a única instalada no diretório **do
projeto**. Proximidade venceu adequação. O `CLAUDE.md` da época pedia "o skill mais
adequado" sem dizer qual serve para qual parte do sistema.

### O que entrou

Nada de imediato — e é justamente esse o problema que o item 2 corrigiu. A regra só
virou artefato quando a matriz do [UPD-002](../../skill-updates/UPD-002-matriz-de-roteamento-de-skills.md)
foi criada, um dia depois:

| Onde a regra do item 1 vive hoje | O quê |
|---|---|
| `.claude/skills-roteamento.md`, linha `backend/` | `java` como skill obrigatória da área |
| `.claude/skills-roteamento.md`, seção "skills que NÃO se aplicam" | Bloqueia a variante do mesmo erro: ativar `quarkus` por semelhança de "backend Java" |

### Por que não houve PR

O item 1 aconteceu em 02/09; `skill-observations/`, `skill-updates/` e este histórico
nasceram em 03/09, no commit `3d2b9e6`. Verificado:
`git log --all -- CLAUDE.md .claude/` devolve **apenas os dois commits de 03/09**. O
item 1 não gerou PR nem commit — o `CLAUDE.md` da época era arquivo não versionado na
máquina do PO e foi sobrescrito pela reescrita do item 2.

### Proveniência

Reconstituído do banco local do claude-mem (`~/.claude-mem/claude-mem.db`):
`user_prompts#63` (a citação literal, 2026-09-02T23:25:33Z) e `observations#712-714`
(a decisão registrada e o inventário de skills que a fundamentou). Os 75 prompts do
histórico foram filtrados por `skill`, `CLAUDE.md` e `agente`: entre o início do
projeto e o item 2, o prompt #63 é a **única** correção do PO ao comportamento do
agente.

---

## M-002 — Roteamento de skills por área de atuação

**Data:** 03/09/2026 · **PR:** #63 · **Branch:** `feature/observer-roteamento-de-skills`

### Observação do PO

> "as skills não estão sendo ativadas conforme necessidade e área de atuação por
> demanda, ative mais de uma skill se necessário"

### Diagnóstico

O `CLAUDE.md` mandava delegar para "o agente/skill **mais adequado**" — no
singular — e não dizia qual skill serve para qual parte do sistema. Em um
repositório onde a tarefa típica cruza `backend/` e `frontend/` (o OPS-05 mexeu em
22 arquivos dos dois lados), isso produzia ativação única ou nenhuma. Pior: a
regra vivia só em documento, sem nenhum ponto do fluxo em que fosse cobrada.

### O que entrou

| Arquivo | Mudança |
|---|---|
| `.claude/skills-roteamento.md` | **Novo.** Matriz área → skills, os dois portões (`code-review` antes de todo PR; `security-review` em auth/dados pessoais) e a lista de skills que **não** se aplicam ao repositório |
| `.claude/hooks/roteamento-skills.js` | **Novo.** Lê a matriz e a injeta como `additionalContext` no `SessionStart` |
| `.claude/settings.json` | **Novo.** Declara o hook |
| `CLAUDE.md` | §2 e §3 reescritos: uma skill **por área tocada**, com anúncio antes da primeira edição. Ganhou as seções "Entrega" e "Melhoria contínua" |
| `.claude/CLAUDE.md` | Era cópia literal do `CLAUDE.md` da raiz e chegava **duplicado** ao contexto de toda sessão; reduzido a um ponteiro |
| `skill-observations/`, `skill-updates/` | **Novas.** Estrutura do ciclo de melhoria, com README e índice em cada uma |

> ### ⚠️ Atualização de 03/09/2026 — o que **não** foi versionado
>
> **Decisão do PO:** *"o que não for relevante para o desenvolvimento do sistema não
> deve ser mergeado, não deve subir para repositório remoto — skills, pasta `.claude`
> e etc."* Os arquivos `CLAUDE.md`, `.claude/CLAUDE.md`, `.claude/settings.json`,
> `.claude/hooks/roteamento-skills.js`, `.claude/skills-roteamento.md` e
> `.claude/skills/expo-skills/SKILL.md` são **configuração do agente**, não do
> sistema: não entram em build, imagem Docker ou bundle do Expo. Saíram do PR #63 e
> passaram para o `.gitignore`; vivem apenas na máquina do PO.
>
> A **documentação do processo** — este histórico, `skill-observations/` e
> `skill-updates/` — foi mantida por decisão expressa do PO.
>
> Para que a regra não dependa de uma máquina só (foi exatamente assim que o item 1
> se perdeu), a matriz está transcrita no **Anexo A**, no fim deste documento.

### Decisões de implementação

- **Node em vez de `jq`** no hook — `jq` não está no `PATH` das máquinas do
  projeto (verificado); `node` está, porque o frontend depende dele.
- **Falha em silêncio** se a matriz sumir: quebrar o início da sessão seria pior
  do que não injetar o contexto.
- **Fonte única** — a matriz mora em um arquivo só; `CLAUDE.md` aponta para ela em
  vez de repetir o conteúdo, para não recriar a duplicação que acabou de ser removida.

### Verificação

- *Pipe-test* do hook (`echo '{}' | node ...`): JSON válido, exit 0.
- `settings.json`: comando alcançável em `hooks.SessionStart[].hooks[].command`.
- `code-review` (severidade média) rodado sobre o próprio diff deste PR — o portão
  que a melhoria institui, aplicado a ela mesma. **1 achado no escopo**, corrigido no
  commit seguinte: o `$schema` do `settings.json` apontava para o *meta-schema* do
  JSON Schema (`json-schema.org/draft/2020-12/schema`) em vez do schema do Claude
  Code (`json.schemastore.org/claude-code-settings.json`) — o editor validaria o
  arquivo como se fosse um documento de schema, e erros de digitação em
  `hooks`/`SessionStart` (justamente o que o arquivo existe para declarar) passariam
  sem validação.
- O mesmo `code-review` levantou **3 achados fora do escopo deste PR**, no portão de
  cobertura que já entrou por #60 (`jest.setup-after-env.js`, `jest.config.js`,
  `PerfilScreen.test.js`). Não foram corrigidos aqui para não misturar tarefas —
  ver a seção **Pendências abertas** no fim deste documento.

### Pendência que depende do PO

O watcher de configuração só observa diretórios que já tinham arquivo de settings
no início da sessão. Como `.claude/settings.json` nasceu agora, **o hook passa a
valer a partir da próxima sessão** (ou após abrir `/hooks` uma vez). Nesta sessão a
regra foi seguida manualmente.

---

## M-003 — Anunciar não é ativar, e portão não rodado é portão inexistente

**Data:** 03/09/2026 · **PR:** #68

### Observação do PO

> "ative as skills necessarias para a conclusão das melhorias. Ate agora não vi
> nenhuma de java sendo ativada quando há modificação no backend. Esta seguindo o
> plano obrigatorio de CLAUDE.md?"

### Diagnóstico

Três respostas, e uma delas absolve o agente:

1. **A `java` não ter sido ativada estava correto.** Nenhum dos 9 commits da sessão
   tocou `backend/` — verificado um a um. A matriz define a área pelos arquivos do
   diff, e não houve `.java`.
2. **As skills foram anunciadas, não ativadas.** O agente escreveu "Ativando
   `expo-skills`" e "Ativando `software-architect`" sem invocar nenhuma.
3. **O portão de `code-review` foi pulado** nos PRs #64, #65 e #66.

### O padrão que apareceu quatro vezes no mesmo dia

| # | Onde | O sinal | A realidade |
|---|---|---|---|
| 1 | `keep-alive-backend.yml` | Documentado como mitigação ativa do E8-01 | Nunca executou — o `schedule` só roda a partir da branch padrão, e a API devolvia 404 |
| 2 | `De-Para` | E8-01 marcado 🟡 mitigado | A mitigação não existia |
| 3 | `cd-frontend.yml` | 36 execuções verdes | Nenhuma publicou: os segredos nunca existiram e a action encerra com código 0 |
| 4 | Transcript do agente | "Ativando `expo-skills`" | Zero invocações |

**Em todos, o sinal verde foi confundido com o resultado.** É o mesmo defeito de
raciocínio, em quatro superfícies diferentes.

### O custo, medido

O portão rodado retroativamente sobre #65 e #66 devolveu **8 achados, 2 de
severidade alta**, em código já mergeado — inclusive a constatação de que o PR que
existia para corrigir um falso-verde **não o corrigiu**: apenas escreveu um aviso ao
lado dele.

Na rodada seguinte, com o portão rodado **antes** do PR (#67), ele pegou um defeito
de correção que teria sido mergeado: o closure congelado da recursão do check-in
furava o guard de "visita ativa" e permitia abrir uma segunda visita com uma já
aberta.

### O que entrou

| Item | Estado |
|---|---|
| `lobehub-react` sai da coluna de `frontend/` e vai para "skills que NÃO se aplicam" — verificado que `@lobehub/ui`, antd, `antd-style`, Next.js e `react-router-dom` não existem no `package.json` | ✅ Aplicado **nos dois lugares**: na matriz viva `.claude/skills-roteamento.md` (local, não versionada) e no Anexo A versionado. Ver a ressalva no [UPD-003](../../skill-updates/UPD-003-portao-verificavel-e-escopo-de-skills.md) sobre o custo de a regra viver em dois arquivos |
| Trocar "anunciar" por "invocar" na redação da matriz | 🟡 Proposto |
| Hook `PreToolUse` que bloqueia `gh pr create` sem `code-review` na sessão | 🟡 Proposto — esbarra na decisão de não versionar `.claude/`; ver UPD-003 |

---

## Entregas de código desta sessão (03/09/2026)

Aplicação da regra "um PR por tarefa concluída". Dois commits estavam prontos na
branch local, sem PR e sem nunca terem sido enviados ao `origin`.

| PR | Estória | Escopo | Verificação local |
|---|---|---|---|
| [#61](https://github.com/GabrielVogado/saude-monitor/pull/61) | **E8-13** | ESLint 9 no frontend + correção de 2 defeitos de produção que ele achou (BUG-01 `SugestoesPendentesScreen`, BUG-02 `concluirFeedback`) | `npm run lint` → 0 erros, 18 avisos (no piso); `npm test` → 30 suítes, 245 testes |
| [#62](https://github.com/GabrielVogado/saude-monitor/pull/62) | **OPS-05** | Retry com backoff exponencial com jitter + fila offline para eventos de visita; campo `ocorridoEm` no contrato de check-in/checkout | Frontend idem #61; backend `VisitaServiceImplTest` → `BUILD SUCCESSFUL` |
| [#63](https://github.com/GabrielVogado/saude-monitor/pull/63) | **M-002** | Esta melhoria de processo | *Pipe-test* do hook + validação do `settings.json` |

> **#62 é empilhado sobre #61.** Os dois commits viviam na mesma branch local;
> foram separados para respeitar "um PR por tarefa". Após o merge de #61 o GitHub
> reaponta #62 para `develop` automaticamente.

---

### Correção da esteira do #61 (03/09/2026)

O job **Frontend (Expo Web)** do PR #61 falhava no `npm ci`, antes de chegar ao lint
ou aos testes: `Missing: @emnapi/core@1.11.3 from lock file`.

**Causa:** divergência de versão do npm entre a máquina de desenvolvimento e a
esteira — local `npm 11.6.1`, esteira `npm 10.8.2` (o `setup-node@v4` do workflow usa
`node-version: '20'`, que hoje entrega node 20.20.2 + npm 10.8.2). O
`eslint-config-expo`, que entrou nesse mesmo PR, arrasta
`unrs-resolver → @napi-rs/wasm-runtime@1.2.3`, um pacote *optional* que declara
`@emnapi/core` e `@emnapi/runtime` como **peerDependencies**. O npm 11 resolve esses
peers sem gravá-los no topo do lock; o npm 10.8.2 os exige lá. O lock gerado pelo npm
11 é válido para o npm 11 e inválido para o npm 10 — e a esteira roda o npm 10.

**Correção:** lock regerado com o próprio npm da esteira
(`npx npm@10.8.2 install --package-lock-only`). O diff é só metadado — entram as duas
entradas `@emnapi/*` que faltavam e ajustam-se flags `"peer"` — sem mudança de versão
ou de *integrity* de nenhum pacote já existente. Commit `007eea5`.

**Verificação** (a falha foi reproduzida localmente antes da correção):

| Comando | Antes | Depois |
|---|---|---|
| `npx npm@10.8.2 ci --dry-run` | `EUSAGE` — Missing @emnapi/core, @emnapi/runtime | `added 35 packages` |
| `npm ci --dry-run` (npm 11.6.1) | `added 33 packages` | `added 35 packages` |
| `npm run lint` | — | 0 erros, 18 avisos (no teto de `--max-warnings 18`) |
| `npm test` | — | 27 suítes, 207 testes, verdes |

O lock passou a servir **as duas versões de npm**, então não foi preciso mexer no
workflow. Fica registrada a armadilha: um `npm install` rodado com npm 11 volta a
remover essas entradas e quebra o `npm ci` de novo. Enquanto o workflow usar
`node-version: '20'`, regerar o lock com `npm@10.8.2`.

O mesmo lock foi levado para a branch do **#62** (merge `11224b7`), que é empilhado
sobre o #61 e quebraria do mesmo jeito assim que a esteira rodasse nele.

> **Nota de rastreabilidade (regra D-03):** este registro vive no PR #63, e não no
> #61, porque o próprio arquivo `Historico-Melhorias.md` nasce no #63 — ele ainda não
> existe no `develop`, então o #61 não teria onde escrever.

---

## Pendências abertas

| # | O que | Origem | Estado |
|---|---|---|---|
| **P-001** | ~~Reconstituir o **item 1** do Observer~~ — reconstituído em 03/09/2026 a partir do banco do claude-mem, com citação literal do PO. Ver [OBS-001](../../skill-observations/OBS-001-skill-pela-linguagem-do-arquivo.md) e M-001 acima. | PO | ✅ Fechada |
| **P-002** | ~~O hook `SessionStart` só passa a valer a partir da próxima sessão~~ — **confirmado funcionando em 03/09/2026**. A "próxima sessão" foi a desta data: a matriz de roteamento chegou injetada no contexto do agente e foi a base de todas as decisões de skill do dia. O watcher passou a observar o diretório depois que o `.claude/settings.json` existiu no início de uma sessão, exatamente como previsto. | UPD-002 | ✅ Fechada |
| **P-003** | ~~3 achados do `code-review` no portão de cobertura entregue por #60~~ — **fechados em 03/09/2026**. (a) `asyncUtilTimeout` de 5 s era igual ao `testTimeout` padrão do Jest, então a folga do `findBy*` nunca era usada e a falha vinha como `Exceeded timeout` opaco; `testTimeout` subiu para 15 s e a mensagem passou a ser a do testing-library, que diz qual elemento faltou. (b) `collectCoverageFrom` omitia o `App.js` — 191 linhas com a árvore de navegação e os listeners de notificação. **Não é ponto de entrada: é código de produção**, e essa é a razão de a exclusão estar errada. Medido: 46,87% de statements e **0% de branches**. ⚠️ **Correção de uma afirmação anterior deste próprio registro:** a primeira redação dizia que o `App.js` era "o arquivo menos coberto do projeto". É falso — `LoginScreen.js` está em **0%**, e `SugerirHospitalScreen` (2,85%), `RevisarSugestaoScreen` (3,03%), `UserScreen` (3,22%), `PrivacidadeScreen` (16,66%) e `GeofencingTaskService` (17,64%) também são piores. O `App.js` é o sétimo. O erro foi pego pelo `code-review` do próprio PR que fecha esta pendência — num PR cujo objetivo era aposentar um comentário factualmente errado. Com ele incluído, a cobertura honesta é 77,5% de statements contra os 78,13% que a exclusão mostrava. (c) O comentário do `PerfilScreen.test.js` errava duas vezes: dizia que "Dados e Privacidade" era o cabeçalho pintado durante o carregamento, quando o cabeçalho é "Perfil e Privacidade" e aquele texto é um título de card renderizado só depois do carregamento. | `code-review` de 03/09/2026 | ✅ Fechada |
| **P-004** | ~~O git-flow documentado não é o do repositório~~ — **corrigido em 03/09/2026**, por decisão do PO: *"corrigir para master"*. O fluxo passa a ser `feature/* → develop (dev) → master (produção)`, com `release/<tag>` como versão fixada; o degrau de homologação sai do documento porque não tem branch nem ambiente. Referências a `main` corrigidas em **5 workflows e 6 documentos**. A primeira redação deste registro dizia "13 referências em 5 workflows e 2 documentos" — contagem só dos workflows, e completude que não se sustentava: o `code-review` achou `main` vivo em mais três documentos correntes, incluindo o `Backlog-MVP-v2.1.md`, que o `CLAUDE.md` lista como leitura obrigatória de sessão. **Achado no caminho:** o `ci.yml` disparava em `[develop, main]` — como `main` nunca existiu, **nenhum push ou PR para a branch de produção rodava CI**. Uma promoção para produção não era validada por nada. Também entrou uma guarda de credencial no `cd-backend.yml`: sem os secrets do ambiente o deploy **falha com mensagem explícita**, em vez de ficar verde sem publicar — promoção para produção que não entrega é o pior caso do falso-verde. | Auditoria de PRs, 03/09/2026 | ✅ Fechada |
| **P-005** | ~~A branch `feature/e8-01-migracao-cloud-run` existe só na máquina local~~ — **encerrada em 03/09/2026 por decisão do PO:** *"Cloud Run não entra nesse escopo, delete."* A branch foi apagada (`d2aabc8`, 626 linhas: workflow `cd-backend-cloudrun.yml`, `deploy/cloudrun/`, `application.properties`, `De-Para`). Nunca chegou ao `origin`, então nada foi removido do repositório remoto. O commit sobrevive no reflog local por ~90 dias, recuperável com `git checkout d2aabc8`. **Consequência registrada:** com a Oracle Cloud inviável (São Paulo sem capacidade Always Free, região *home* imutável) e o Cloud Run fora de escopo, **o destino da migração fica em aberto** — o que mantém o **E8-02** bloqueado. **Uma linha do commit apagado pode valer resgate à parte:** `server.port=${PORT:8080}` no `application.properties`, que torna a porta configurável por variável de ambiente. Não é específica de Cloud Run — vários provedores injetam `PORT`. Não foi resgatada aqui porque alteraria o único caminho de deploy que hoje funciona (`dev` no Render) sem que este PR possa exercitá-lo. | PO | ✅ Fechada |
| **P-006** | Com `master` e `release/<tag>` mapeados para o mesmo ambiente `prod`, os dois usam o mesmo `RENDER_SERVICE_ID_PROD` mas publicam tags de imagem diferentes — e o `POST /v1/services/<id>/deploys` manda `{}`, redeployando a imagem em que o serviço está fixado, não a recém-construída. Consequência: `release/1.0.0` construiria a `:1.0.0` e o serviço subiria a `:prod` — a "versão fixada" nunca seria implantada. As saídas são passar `imageUrl` no corpo do POST ou usar service IDs separados; as duas mudam o único caminho de deploy que hoje funciona (`dev`), e este PR não pode exercitá-las porque o `paths: backend/**` impede o CD de rodar. **Resolver quando o ambiente de produção for criado.** ➕ **Segundo defeito no mesmo caminho, achado em 03/09/2026:** o `cd-backend.yml` filtra por `paths: backend/**`, e o `release.yml` cria a branch com `git checkout -b` + `git push`, **sem commit novo** — um push de criação de branch não carrega diff que case com `paths`, então **criar `release/1.0.0` não dispara o deploy de produção**. ⚠️ **Correção da causa, 03/09/2026:** a primeira redação culpava o filtro de `paths`. O motivo real é outro e mais profundo — o `release.yml` empurra a branch com o **`GITHUB_TOKEN`**, e a **regra de recursão** do GitHub não cria execução de workflow para push feito com esse token. Isso invalida a saída que este registro propunha: **um gatilho `create:` também não funcionaria**, pelo mesmo motivo — quem implementasse a partir da nota anterior construiria a correção, não veria nada disparar e teria de rediagnosticar do zero. As saídas reais são um PAT (ou token de GitHub App) no `release.yml`, ou disparar o deploy por `workflow_dispatch` a partir da branch de release. | `code-review` da P-004, 03/09/2026 | 🟡 Bloqueada até prod existir |
| **P-007** | ~~Proteção de branch~~ — **fechada em 07/09/2026, verificado pela API do GitHub, não por afirmação.** O PO importou os dois rulesets versionados em [`.github/rulesets/`](../../.github/rulesets/). `GET /repos/.../rulesets` mostra os dois com `enforcement: active`: `develop - integracao protegida` (id 22238389, checks `Backend (Spring Boot)` + `Frontend (Expo Web)`) e `master - producao protegida` (id 22238407, os mesmos dois + `Origem do PR (master)`). Os nomes dos checks exigidos batem exatamente com os nomes dos jobs em `ci.yml` e `pr-origem-master.yml` — o segundo passo que o import não faz sozinho, feito corretamente. `GET /repos/.../branches/{develop,master}` confirma `protected: true` nas duas — efeito real, não só ruleset cadastrado. Repositório confirmado público (`private: false`), então a causa-raiz do sumiço original (privado no plano Free) não se repete. **Não feito, e não bloqueia o fechamento:** `bypass_actors` segue vazio nos dois rulesets — o primeiro passo do import (`Edit ruleset → Bypass list → Add bypass → Repository admin`) é opcional pelo próprio README dos rulesets, e continua como decisão em aberto do PO caso um push de emergência precise contornar um CI externo fora do ar. | Auditoria via `gh api`, 07/09/2026 | ✅ Fechada |

---

## M-004 — Cobertura que não falha quando o código quebra não é cobertura

**Data:** 04/09/2026 · **PR:** (Onda 1 de cobertura do frontend)

### Observação do PO

> "Os testes no Front end deve alcançar o minimo e 90%, Todo o front deve alcançar
> 90%. Os testes não devem ser testes para passar e aumentar covarage, devem ser
> testes reais com aplicações reais que irão testar de fato o comportamento do
> sistema e mante-lo seguro e com boa qualidade."

### Diagnóstico

A Onda 1 fechou a meta anterior — "todos os componentes em 90%" — mas só em
*statements*, *functions* e *lines*: em *branches* a pasta `components` está em 76,19%.
Pela régua das quatro métricas a meta antiga nem estava cumprida — e mesmo assim
entregou garantia falsa. O `code-review` provou **por mutação** que 3 dos 19
testes novos passavam com o código de produção quebrado:

| Teste | Mutação aplicada | Resultado antes da correção |
|---|---|---|
| `LoginScreen` — ramo de plataforma | `behavior={Platform.OS === "ios" ? "padding" : "height"}` → `behavior="padding"` | ✅ passava — e era esse teste que levava a tela a **100% de branches** |
| `CSTextField` — "sem label, nenhum rótulo" | `{label ? <Text/> : null}` → `<Text>` incondicional | ✅ passava, com o rótulo vazando como "VAZADO" na tela |
| `CSTextField` — "sem erro e sem dica" | `) : null}` → `) : <Text>linha vazada</Text>}` | ✅ passava |

O padrão: os três **cobriam** o ramo sem **verificar** o ramo. O contador de cobertura
não distingue as duas coisas — ele conta linha executada, não comportamento garantido.
O caso da `LoginScreen` é o mais claro: o número dizia 100% exatamente sobre o único
ramo que ninguém checava.

### O que mudou

1. **Régua do PO:** 90% em **todo** o frontend, nas quatro métricas — não só nos
   componentes. Estado na virada: 78,81 / 66,94 / 76,96 / 79,40.
2. **Validação por mutação vira parte de escrever teste.** Quebrar deliberadamente o
   código que o teste alega proteger e confirmar que o teste falha. Sobreviveu à
   mutação, é teste vacuoso — reescrever, não contabilizar.
3. **Piso do `coverageThreshold` sobe a cada onda**, como o teto de avisos do lint
   (E8-13): 70/58/65/70 → 78/66/76/79 → **79/67/77/80** → 90. Ganho que não vira piso não está
   protegido; apagar os testes novos voltaria a passar no CI.
4. **Ondas por risco, não por facilidade.** A próxima é o `GeofencingTaskService`
   (17,6% de statements, **6,9% de branches**) — o check-in automático por geofence,
   que roda em background, sem ninguém olhando a tela.

### Efeito colateral útil

O mesmo `code-review` achou o **BUG-03**: o controle "Esqueci minha senha"
(`LoginScreen.js:132`) tem `accessibilityRole="button"` e `accessibilityLabel`, e
nenhum `onPress`. A tela tinha acabado de ser certificada a 100% em todas as métricas
sem que nada notasse um botão que não faz nada. Registrado no inventário do E8-05 por
decisão do PO — implementar recuperação de senha é feature nova, não escopo de teste.

### Terceira passada — auditoria pedida pelo PO (04/09/2026)

O PO pediu explicitamente uma verificação de que "as correções realmente estão
implementadas e não houve falsos positivos". A auditoria aplicou **25 mutações** ao
código de produção da Onda 1 e rodou a suíte contra cada uma. **24 morreram** — as dez
correções das duas passadas anteriores estão de fato ativas, inclusive a nota sobre o
`fireEvent.press` recusar o toque por `accessibilityState.disabled`. O que a auditoria
achou de novo:

| Achado | Natureza | Desfecho |
|---|---|---|
| `CSTextField` — "digitar propaga o texto ao chamador" | **Teste vacuoso.** Sobrevivia à remoção de `onChangeText={onChangeText}` do `TextInput`: o `fireEvent` do RNTL sobe a árvore e acha o handler no elemento composto `<CSTextField>`, então o mock é chamado mesmo sem repasse. No aparelho, o campo ficaria mudo | Corrigido — desce até `campo.props.onChangeText`; mutação passou a matar |
| `filaOffline.test.js` — "preserva o `ocorridoEm` informado" | **Bomba-relógio.** Data absoluta `2026-09-03T10:15:00.000Z` num teste que lê de volta pelo `itensDaFila()`, que descarta itens acima de `VALIDADE_MS` (24h). Passou no CI em 03/09 e começou a falhar sozinho em 04/09. Veio da OPS-05 (#75) e **deixou a `develop` vermelha** | Corrigido — data relativa (`Date.now() - 1h`); mutação (ignorar o `ocorridoEm` informado) passou a matar |
| "12 de 12 componentes" (3 documentos) | **Afirmação falsa.** A pasta tem 11 componentes `CS*` mais o barril. Nenhuma leitura fecha em 12/12 | Corrigido para 11 |
| "`components/index.js` em 0/0/0/0" | **Diagnóstico errado.** Módulo só de reexportação: `total: 0` nas quatro métricas, `pct: 100` no `coverage-summary.json`. Não há statement a cobrir e nenhuma onda pode elevá-lo. A causa alegada também é falsa — 7 telas de produção importam o barril | Corrigido; item retirado da fila das ondas |
| "245 testes em 31 suítes" · "9 testes" na `LoginScreen` | Números defasados | Corrigidos para os medidos |
| `jest.setup.js` — `if (!global.fetch) { global.fetch = jest.fn(); }` | **Guard inerte.** O Node 20 tem `fetch` nativo, então a condição nunca era verdadeira e o spy nunca era instalado: o `fetch` real sobrevivia. O `App.test.js` (única suíte sem mock próprio, das 34) montava o `App` e disparava **HTTP de verdade** contra `192.168.0.10:8080`. Sockets TCP e os temporizadores de 20 s do `fetchComTimeout` sobreviviam ao teste — origem única do aviso *"A worker process has failed to exit gracefully"*, ~40 s de parede por execução e não-determinismo | Corrigido — atribuição incondicional, com padrão que rejeita em vez de ir à rede; `App.test.js` declara a resposta que espera. Suíte da tela: ~50 s → **9 s**; aviso eliminado |

**Lição de processo:** data absoluta em teste que atravessa lógica de expiração é a
mesma família do teste vacuoso — o teste deixa de falar sobre o comportamento e passa a
falar sobre o relógio. Entra na régua junto com a validação por mutação.

---

## M-005 — Portão que não passa pelo caminho quebrado aprova o deploy quebrado

**Data:** 06/09/2026 · **PR:** (este PR — BUG-07)

### O que aconteceu

O PO selecionou um raio na aba Mapa e recebeu "Erro interno do servidor". O backend
respondia **HTTP 500** em `GET /api/v1/hospitais?latitude=…&longitude=…&raioKm=5` e
**HTTP 200** na mesma rota sem coordenada. O deploy que publicou esse estado passou
verde nos dois smoke tests do CD.

### Diagnóstico

O smoke test de banco existia justamente porque `/actuator/health` não serve de
porteiro (o indicador do Mongo está desligado no `application.properties`). Mas ele
batia em `/api/v1/hospitais?page=0&size=1` — um `find()` simples, que **não toca
índice nenhum**. O defeito estava exatamente no que aquele caminho não exercita: os
índices declarados nunca eram criados, porque a propriedade estava sob o prefixo
errado e o Boot ignora chave desconhecida em silêncio.

O padrão é o mesmo do M-003 e do M-004, num terceiro lugar: **um portão que não
passa pelo caminho que pode quebrar não é portão.** No M-004 era o teste que passava
com o código de produção quebrado; aqui é o smoke test que passa com o banco sem
índice.

### O que entrou

- Um passo novo no `cd-backend-google.yml` que chama a listagem **com** latitude,
  longitude e `raioKm`, e falha o deploy se não vier 200 — com a mensagem apontando
  para os índices geoespaciais, que é onde a próxima ocorrência vai estar.
- Doze testes novos (4 de integração com Testcontainers, 8 unitários sobre a
  consulta), validados por mutação: seis mutações aplicadas, seis mortas.
- O mesmo exercício de mutação foi repetido sobre as correções anteriores
  (BUG-01, BUG-02, BUG-04, BUG-05 e BUG-06): as seis mutações do frontend também
  morrem, então a cobertura de regressão daquelas entregas é real, e não presumida.

### O que isto não cobre

O smoke test roda depois do deploy, contra a revisão nova. Ele impede que um estado
quebrado seja **declarado bom**; não impede que ele seja publicado. Nenhum ambiente
intermediário exercita a rota geoespacial antes do Cloud Run.

---

## M-006 — Validação alimentada pelo cliente, e configuração que não migra o dado

**Data:** 06/09/2026 · **PR:** (este PR — BUG-08)

### O que aconteceu

O PO relatou que uma pessoa a duas ruas do hospital era computada como paciente. O
backend tinha, desde o Épico 02, uma validação para exatamente isso: o check-in por
geofence resolve o hospital com `$geoIntersects` sobre a posição do usuário e recusa
quem está fora de todo polígono.

Ela nunca recusou ninguém. No evento `Enter`, o app enviava como "posição do usuário"
o **centro da região do geofence** — a coordenada do próprio hospital. O ponto chegava
sempre dentro do polígono, e a validação aprovava por construção.

### Diagnóstico

Duas lições, e a primeira vale além deste bug:

1. **Uma validação de servidor alimentada por um dado que o cliente derivou de si
   mesmo não é validação — é carimbo.** O código do servidor estava correto, a
   consulta estava correta, o índice estava correto (desde o BUG-07), e mesmo assim a
   regra não existia na prática. Isso não aparece em teste de unidade do servidor, que
   passa o ponto que quiser; aparece quando se pergunta **de onde vem** o dado que o
   servidor está conferindo. É a mesma família do M-003 e do M-004 — algo que parecia
   um portão e não era — num lugar novo: o portão estava certo, a entrada dele é que
   era fabricada pelo lado que ele deveria fiscalizar.

2. **Configuração que não migra o dado já gravado não corrige nada.** Os raios do
   geofence vivem em `app.seed.raio-*`, e o `SeedRunner` roda em `skip-if-not-empty`:
   só semeia banco vazio. Reduzir os números no `application.properties` teria efeito
   zero sobre os 340 estabelecimentos em produção — a correção existiria no código, o
   PR passaria verde, e o mapa continuaria desenhando os círculos antigos. Vale para
   qualquer propriedade que só é lida no momento em que o dado nasce.

### O que entrou

- `ReconciliacaoRaioGeofenceRunner`: regrava no startup os geofences fora do raio da
  categoria, idempotente, preservando o centro e **preservando polígono desenhado à
  mão** — a salvaguarda existe porque um geofence editado por um administrador
  descreve o terreno real e vale mais que o círculo da categoria.
- O check-in por geofence passa a enviar a posição real do aparelho, e **não envia
  nada** quando não consegue lê-la. A régua passou a errar para o lado de perder um
  check-in legítimo em vez de inventar um.
- Primeira suíte de testes do `GeofencingTaskService`, que não tinha nenhuma apesar de
  ser quem decide quem vira paciente. Treze mutações no total (7 backend, 6 frontend),
  treze mortas.

### Endurecimento no code-review (mesmo PR)

O `code-review` achou um furo na salvaguarda que preserva polígono desenhado à mão:
`ehCirculoRegular` exigia só "vértices equidistantes", então um **círculo liso desenhado
por ferramenta** (raio uniforme, lados suficientes) também passava e seria regravado com
o raio da categoria no próximo boot — destruindo o desenho do administrador. O guard
passou a exigir **exatamente 32 lados**, que é o que os três únicos caminhos que criam
círculo do produto produzem. Medido no banco real: dos 340 estabelecimentos, **340 têm
anel de 32 lados** — o guard curado não deixa nenhum de fora. Círculo de 16 lados
(ferramenta) é preservado; o teste correspondente mata a mutação.

### O que isto não cobre

A régua nova recusa quem está fora do polígono, mas o dado que ela protege continua
tão bom quanto a coordenada do CNES: as posições vêm com **4 casas decimais** (~11 m)
e marcam o ponto do cadastro, não o centro do terreno. Nenhum raio conserta um centro
errado — e não há, hoje, medição de quantos dos 340 estabelecimentos têm o centro fora
do próprio prédio.

---

## M-007 — Migração que regrava o documento inteiro perde edição concorrente

**Data:** 06/09/2026 · **PR:** #85 (achado suplementar de `code-review`, após o merge do BUG-08)

### O que aconteceu

O `code-review` sobre o diff do BUG-08 encontrou que `ReconciliacaoRaioGeofenceRunner`
lia o `HospitalDocument` inteiro por página, mudava só `geofence`/`atualizadoEm` em
memória e regravava o documento inteiro com `saveAll`. Sem campo de controle de
concorrência, uma edição administrativa (nome, endereço, `ativo` etc., feita por
`HospitalServiceImpl.atualizar` na janela entre a leitura e a escrita do reconciliador)
seria silenciosamente sobrescrita pelos valores antigos — um *lost update*. Janela
pequena, mas real: o reconciliador roda a cada cold start do Cloud Run, que pode
acontecer a qualquer hora do expediente.

### Por que não virou `@Version`

A correção óbvia — anotar `HospitalDocument` com `@Version` para o Spring Data
recusar a escrita em caso de conflito — foi descartada: os 340 documentos já
gravados não têm esse campo, e o Spring Data trata `version == null` como entidade
**nova**. O próximo `save()` de qualquer um deles (deste reconciliador ou de
`HospitalServiceImpl`) tentaria **inserir** um `_id` que já existe, quebrando com
`DuplicateKeyException` em produção — trocaria uma janela de corrida estreita por uma
falha garantida.

### O que entrou

- `ReconciliacaoRaioGeofenceRunner` passa a gravar via `BulkOperations` com update
  parcial e atômico por `_id` (`$set` só em `geofence`/`atualizadoEm`), em vez de
  `saveAll` do documento inteiro. Uma edição concorrente em qualquer outro campo
  nunca é tocada — o problema deixa de existir por construção, sem migração de schema.
- `posicaoAtual()` (`GeofencingTaskService.js`) ganhou timeout de 10 s sobre
  `Location.getCurrentPositionAsync`, que não tem timeout próprio e podia travar a
  confirmação de entrada indefinidamente em GPS instável — mesma classe de falha que
  o `E8-04` já havia blindado no HTTP, mas não replicada aqui.
- Suíte completa revalidada após a mudança: 151 testes de backend e 311 de frontend,
  0 falhas.

### Lição a repetir

**Um reconciliador/migração que só precisa mudar 1-2 campos não deve ler-modificar-gravar
o documento inteiro** — isso arrisca sobrescrever qualquer outro campo alterado por um
caminho concorrente (admin, outro job). Update parcial e atômico pelo identificador é o
padrão a seguir em futuros runners deste tipo (candidato natural: o próximo
`Order`-runner de migração/regravação em massa que precisar tocar poucos campos de um
documento maior).

---

## M-008 — Erros silenciosos críticos em auth/LGPD (auditoria de código morto)

**Data:** 08/09/2026 · **PR:** #98

### O que aconteceu

O PO pediu um code review de backend e frontend atrás de "lógicas mortas, ambíguas
ou que se sobrepõem, código que compromete o comportamento do sistema, códigos e
lógicas que disparam erros silenciosos". Dois agentes independentes leram o
código-fonte completo (não o diff) e encontraram 19 achados priorizados P0→P3
(`Documentos/08-analise tecnica/Auditoria-Codigo-Morto-Logica-Ambigua-Erros-Silenciosos-v1.0.md`).
Os 4 mais graves (P0) tinham o mesmo padrão: **mascaravam uma falha real como
sucesso**, ou **afirmavam uma ação de segurança/LGPD que não acontecia de fato**.

### O que entrou

- `UserServiceImpl.saveUser`: e-mail duplicado agora lança `ConflitoException`
  (409) em vez de devolver `HttpStatus.CREATED` (201) com `success:false` no
  corpo — um cliente que decide por status HTTP via um cadastro duplicado como
  sucesso.
- `AuthServiceImpl.revogar` (logout): `catch (RuntimeException)` genérico
  restrito a `DuplicateKeyException` — antes, qualquer falha na revogação do
  refresh token (inclusive Mongo indisponível) era engolida e o logout sempre
  respondia "sessão encerrada", mesmo com o token continuando válido.
- `AdminUserSeeder`: aborta o seed com log `ERROR` quando `app.seed-admin.senha`
  está ausente/vazio, em vez de criar um admin com hash de senha vazia (nunca
  autentica) e logar "criado com sucesso".
- `AuthDocument`/`AuthRepository` (coleção `auth_logins`) removidos — nunca
  eram escritos em lugar nenhum do sistema; a chamada `deleteByUser_Id` na
  exclusão de conta LGPD era um no-op permanente que, numa auditoria real,
  responderia errado sobre o que é apagado. Documentação corrigida em 3 lugares
  (Especificação da API, De-Para, Relatório de Aderência) + `backend/README.md`,
  que ainda descrevia um contrato de login pré-JWT (achado do `code-review`
  deste próprio PR).

### Lição a repetir

Os quatro achados compartilham a mesma forma: um `catch`/`if` que devolve
sucesso ou segue em frente sem propagar a falha real. Vale grep por
`catch (RuntimeException`/`catch (Exception` genérico e por respostas de
sucesso condicionais (`return new XResponse(false, ...)` com status HTTP fixo
no controller) em revisões futuras — é o padrão que gerou os 4 achados P0 aqui.

---

## M-009 — Bugs de comportamento e telas mortas no frontend (auditoria de código morto)

**Data:** 08/09/2026 · **PR:** #100

### O que aconteceu

Mesma auditoria do M-008 (ver aquela seção para o pedido original do PO):
dois agentes leram o código-fonte completo do backend e do frontend atrás de
código morto, lógica ambígua e erros silenciosos. Este PR entrega os 5 achados
P1 do frontend — bugs de comportamento reais, visíveis ao usuário.

### O que entrou

- `LoginService.logout()`/`excluirConta()` passam a chamar `pararGeofencing()`
  (best-effort) — o monitoramento nativo de geofence continuava rodando depois
  do logout/exclusão de conta.
- **Achado extra, descoberto ao corrigir o item acima:** `PerfilService.deslogar()`
  (botão "Sair" do Perfil) nunca chamava `LoginService.logout()` — o refresh
  token nunca era revogado no servidor quando o usuário saía manualmente pelo
  app, apesar de `LoginService` já estar importado no mesmo arquivo para
  outros usos. Corrigido para delegar.
- `App.js` passa a checar `feedbackAvaliavel()` (RN-09, janela de 24h) antes
  de abrir o formulário de feedback a partir de uma notificação — antes abria
  mesmo vencido, e o usuário só descobria ao tentar enviar (backend 404).
  **Achado do `code-review` deste mesmo PR:** a primeira versão da correção
  checava a validade da pendência *atual*, não se ela era da *mesma visita* da
  notificação tocada — uma notificação de uma visita já substituída por outra
  mais recente ainda abriria o formulário, com o hospital errado. Corrigido
  para exigir os dois: `pendencia.visitaId === data.visitaId` **e** dentro da
  janela de 24h, sobre a mesma pendência.
- `LoginScreen`: removido o link "Esqueci minha senha" sem `onPress`
  (**BUG-03** do inventário de bugs, `De-Para-Backlog-Features.md` §E8-05 —
  decisão anterior do PO em 04/09/2026 tinha sido "registrar e não corrigir";
  revisitada em 08/09/2026: a feature de recuperação de senha continua fora de
  escopo, mas o controle morto sai da tela).
- `UserScreen`: botão "Voltar" do cadastro ganhou `onPress` e o ícone corrigido
  (estava `ArrowRight`, sentido errado para "voltar").
- Removidas `SugestoesPendentesScreen`/`RevisarSugestaoScreen` — registradas
  em `App.js` mas nenhuma navegação do app chegava até elas, e o botão
  "Aprovar" navegava para uma rota (`HospitalForm`) que nunca existiu no
  cliente mobile. `De-Para-Backlog-Features.md` (E1-06) e `Features-MVP-v2.1.md`
  (F-10) atualizados.

### Decisão sobre import circular (achado do `code-review`, não aplicada)

O `code-review` apontou que `LoginService → GeofencingTaskService →
HospitalService/VisitaService → LoginService` fecha um ciclo de imports.
Tentativa de quebrá-lo com `import()` dinâmico foi **revertida**: a interop do
Jest com `jest.mock` sobre import dinâmico exige `__esModule: true` no mock, e
sem isso o binding chegava `undefined` — os dois testes que exercitam
`pararGeofencing()` quebraram. Trocar um risco teórico (o ciclo é seguro hoje
porque nenhum dos quatro módulos lê o binding no topo do arquivo, só dentro de
corpos de função) por um problema demonstrado não valia a pena. Ciclo mantido,
documentado em comentário no topo de `LoginService.js`.

### Lição a repetir

O achado extra do `PerfilService.deslogar()` é o mesmo padrão do M-007 e do
M-008: um módulo já importa a dependência certa para um caso de uso, mas um
método vizinho no mesmo arquivo reimplementa uma versão mais simples (e
incompleta) da mesma operação. Vale grep pelo nome do método “irmão” mais
completo (aqui, `LoginService.logout`) sempre que se mexe numa função de
limpeza/encerramento de sessão.

## M-010 — Um hospital público ausente, achado ao investigar uma lacuna que não era essa

**Data:** 08–09/09/2026 · **PR:** #103 (fechado, não mergeado) → PR seguinte na mesma branch

### O que aconteceu

Ao verificar se a base de 340 hospitais cobria "todos os hospitais existentes"
(pedido do PO), a rede pública SES-DF conferiu 100% contra a lista oficial da
Secretaria de Saúde. Interpretando o pedido de forma ampla, um primeiro PR
(#103, 08/09) classificou um extrato do CNES/DATASUS em PRIVADO/FILANTROPICO
e propôs importar 58 hospitais — mas **isso nunca tinha sido pedido**: o PO
esclareceu depois que hospitais privados ficam para uma versão futura, hoje a
base é só rede pública. PR fechado sem merge, nada foi para produção.

Reaproveitando a mesma extração/normalização/dedup (o PO pediu explicitamente
para não descartar esse trabalho), o mesmo cruzamento CNES foi refeito com o
objetivo certo: quantos hospitais **públicos** da rede SES-DF o CNES lista que
a nossa base não tem. Resposta, depois de verificar manualmente os 21
candidatos que não batiam por nome (a primeira passada não tinha feito essa
verificação individual, por não ser o objetivo daquela importação): **1**
— o Instituto de Cardiologia e Transplantes do Distrito Federal. Os outros 20
já existiam sob sigla diferente (10: HRAN, HRG, HRL etc.) ou são
federais/militares/temporários fora da rede SES-DF (10: Hospital Universitário
de Brasília, hospitais das três Forças Armadas, 5 hospitais de campanha
COVID-19).

### O que entrou

- `hospitais_publicos_complementares.json`: **1 hospital novo** (340 → 341).
  Proveniência completa, incluindo a tabela dos 21 candidatos verificados um a
  um, em `Documentos/07-dados/relatorio-importacao-CNES_PUBLICOS_COMPLEMENTARES_20260909.md`.
- `EstabelecimentoNormalizador`: normalização compartilhada entre o pipeline
  DBF/SHP existente e o novo pipeline JSON, extraída de `SeedMapper` para não
  duplicar Title Case/CNES/CEP pela segunda vez — parte reaproveitada do PR
  fechado, sem alteração.
- `SeedMapper#montarPublicoComplementar`: versão simplificada do que era
  `montarPrivado` no PR #103 — sem campo `tipo` no registro de entrada (é
  sempre PUBLICO, fixo no código), sem a lógica de rejeitar/aceitar por
  classificação. A proteção contra colisão de CNES reclassificar um hospital
  público em silêncio (achado do `code-review` no PR #103) deixou de ser
  necessária: com uma fonte exclusivamente pública, não há mais o risco que
  ela existia para prevenir.

### Lição a repetir

Duas, uma de cada PR desta mesma história:

1. **Verificar o escopo antes de expandir a interpretação de um pedido.** "Tenho
   certeza que pegamos todos os hospitais existentes" foi lido como "inclua
   privados", uma inferência razoável mas que nunca tinha sido confirmada —
   e só foi corrigida depois de o código já estar pronto e o PR aberto. Vale
   perguntar antes de expandir escopo com base em documentação (a
   Especificação da API menciona "públicos e privados" como contexto de
   mercado, não como status de implementação — outra leitura apressada).
2. **Verificação individual dos 21 candidatos** (sigla vs. nome completo)
   exigiu abrir a razão social e o endereço de cada um no CNES — não deu para
   confiar apenas no nome normalizado. A mesma tabela permitiu resolver com
   confiança sigla ambíguas (HRL = "Hospital da Região Leste"; HMAB =
   "Hospital Militar de Área de Brasília") que não teriam batido por nenhum
   critério de string matching.

---

## M-011 — Paginação truncada escondia até 240 hospitais no mapa e 320 na lista

**Data:** 09/09/2026 · **PR:** #105

### O que aconteceu

O PO relatou: com o filtro "1 km" selecionado no mapa, a UBS 05 do Recanto das
Emas aparece; com "Todos" selecionado, ela desaparece — o esperado é o
inverso, já que "Todos" deveria ser um superconjunto. Pediu para verificar se
o mesmo problema afeta outras unidades e a listagem da aba Hospitais.

### Diagnóstico

Medido diretamente contra o backend em produção: **340 hospitais ativos**.
Duas causas, uma no backend e uma em cada tela:

- `HospitalServiceImpl#listar` só usa a busca geoespacial (`$nearSphere`)
  quando `latitude`/`longitude` chegam. Sem elas ("Todos"), cai em
  `buscarPaginado`, que faz `mongoTemplate.find` **sem `Sort`** e pagina o
  resultado em memória — a ordem "natural" do MongoDB não é um contrato.
- `HospitalController` limita `size` a 100 por chamada (`@Max(100)`). O mapa
  pedia `size=100/page=0` para "Todos": só os 100 primeiros (por essa ordem
  instável) chegavam ao cliente — 240 hospitais nunca eram desenhados.
- A aba Hospitais (`HospitaisScreen`) nem informava `page`/`size`: caía no
  default do serviço (`size=20`), sem paginação incremental na `FlatList` —
  320 hospitais nunca apareciam sem busca pelo nome exato.
- Com um raio selecionado, a busca geoespacial reduz o total a poucos
  hospitais, que cabem numa única página — por isso a UBS só aparecia com
  "1 km".

Confirmado por medição: baixando as 4 páginas de 100 contra produção, a UBS
05 do Recanto está no índice 261 de 340 — muito além da janela de 100 que o
mapa pedia. Outras 7 UBS do Recanto (01, 02, 03, 04, 08, 10, 11) estão nos
índices 296–327, mesmo problema.

O PO escolheu, entre três opções apresentadas (paginação incremental, subir o
cap e carregar tudo de uma vez, ou só corrigir a ordenação sem mostrar o
catálogo completo), a **paginação incremental completa**: nenhuma tela deve
voltar a montar centenas de marcadores/cards numa única leva — o risco de ANR
do mapa (`Plano-Sprints-v2.1.md` §21.6, mesma família do BUG-04 já corrigido
nesta tela) continua valendo.

### O que entrou

- `HospitalServiceImpl#buscarPaginado`: `Sort.by("nome").and(Sort.by("id"))`.
  Só por nome não bastava — achado do `code-review` deste PR: o
  `ImportadorEstabelecimentos` (migração CNES) grava direto via
  `hospitalRepository.save`, sem passar por `validarUnicidade`, então dois
  hospitais importados podem legitimamente compartilhar o nome; o `id` entra
  como critério de desempate para garantir ordem total.
- `GeoLocalizacaoScreen` (mapa): com "Todos", percorre todas as páginas em
  sequência até completar o total, atualizando o mapa lote a lote em vez de
  esperar tudo para montar de uma vez.
- `HospitaisScreen`: scroll infinito real (`onEndReached`) com guard de
  geração (`geracaoRef`) contra uma busca/filtro nova enquanto uma página
  seguinte está em voo, e guard de reentrância por `ref` (não por estado) para
  não duplicar requisições num fling rápido — os dois, achados do
  `code-review` deste PR depois da primeira versão da correção.
- `RankingScreen`: a mesma dupla de guards, **fora do escopo original do
  bug relatado** — o `code-review` encontrou a mesma falta de proteção contra
  corrida já existente ali antes deste PR (não era uma regressão desta
  entrega). O PO decidiu corrigir no mesmo PR em vez de abrir dívida técnica
  separada.
- Testes de regressão nos três pontos (backend + 3 telas), cada um validado
  por mutação (falha de fato quando a correção é revertida).

### Lição a repetir

1. **Medir contra produção antes de propor a correção.** A causa só ficou
   inequívoca depois de baixar as 4 páginas reais e localizar o índice exato
   da UBS relatada (261 de 340) — sem isso, a hipótese seria só plausível, não
   verificada (`Verificar antes de afirmar`).
2. **Uma correção que introduz paginação incremental pede o mesmo escrutínio
   que qualquer estado assíncrono concorrente** — o `code-review` achou dois
   bugs de corrida (busca vs. "carregar mais"; reentrância por fling) na
   primeira versão da correção, e um terceiro pré-existente no `RankingScreen`
   só porque ele usa o mesmo padrão. Perguntar ao PO antes de expandir o diff
   para um arquivo fora do bug original, em vez de decidir sozinho.

---

## M-012 — Recuperação de senha: feature nova, 4 achados reais no code-review

**Data:** 10/09/2026 · **PR:** #110

### O que aconteceu

O PO pediu diretamente: "Esqueci minha senha. O usuário deve poder resetar
sua senha caso ele esqueça sua senha". O link já existia no `LoginScreen`
(sem `onPress`), mas foi **removido** em 08/09/2026 (BUG-03) por não ter
endpoint, tela nem envio de e-mail por trás — o PO havia decidido, nas duas
vezes em que o assunto surgiu (04/09 e 08/09), que implementar seria feature
nova e ficaria para uma estória própria. Esta é essa estória.

### Diagnóstico

Não existia nenhuma infraestrutura de e-mail no backend (nenhuma dependência
de mail/SMTP, nenhum secret configurado no CI) — teve que ser criada do zero.
Provedor (Resend) escolhido pelo usuário entre quatro opções apresentadas.
Mecanismo (código de 6 dígitos digitado no app, não link por e-mail) decidido
a partir de uma medição do próprio projeto: `app.json` não declara `scheme`,
então um link exigiria configurar Universal Links (iOS) e App Links (Android)
— infraestrutura à parte, arriscada de acertar sem hardware para validar.

### O que entrou

- `POST /api/v1/auth/esqueci-senha` e `/redefinir-senha` — públicos, já sob o
  rate limit de 10 req/min/IP que `/api/v1/auth/**` já tinha (nenhum código
  novo de rate limit).
- `PasswordResetTokenDocument` (TTL de 15 min, mesmo padrão de
  `RefreshTokenRevogadoDocument`), código hasheado com o `PasswordEncoder`
  (BCrypt) já existente, limite de 5 tentativas.
- `EmailService`/`ResendEmailService` — `RestClient` (sem dependência nova),
  envio assíncrono (achado do code-review, ver abaixo), nunca propaga falha.
- Reset invalida refresh tokens emitidos antes dele: `UserDocument` ganha
  `senhaAlteradaEm`; `AuthServiceImpl.refresh()` — que **já** carrega o
  `UserDocument` a cada renovação — compara o `iat` do token contra esse
  campo, sem nenhuma leitura extra de banco.
- Frontend: `EsqueciSenhaScreen` (duas etapas: e-mail → código+nova senha),
  link restaurado no `LoginScreen`.

### Os 4 achados do `code-review` (aplicados os quatro, nenhum descartado)

1. **Corrida no upsert do código.** `esqueciSenha` do frontend é
   `idempotente: true` (retry em 502/503/504) — duas requisições quase
   simultâneas para o mesmo e-mail liam "nenhum token" e as duas tentavam
   inserir; a segunda estourava `DuplicateKeyException` **sem captura**
   (diferente do `revogar()`, que já trata esse mesmo padrão de corrida há
   mais tempo), virando 500 em vez da resposta genérica sempre-200. Corrigido
   com upsert atômico via `MongoTemplate` — a corrida passa a ser resolvida
   pelo próprio Mongo, não há mais dois inserts concorrentes para capturar.
2. **Canal lateral de tempo.** O ramo "e-mail existe" fazia BCrypt + upsert +
   uma chamada HTTP síncrona ao Resend antes de responder; o ramo "não
   existe" só a consulta — mesmo com o corpo da resposta idêntico, a
   diferença de latência era medível e derrotava a proteção contra
   enumeração de e-mail. Corrigido em duas frentes: um `encode` BCrypt
   descartável no ramo inexistente (normaliza o custo de CPU) e o envio do
   e-mail virou `@Async` (`@EnableAsync` já ativo no projeto, mesmo padrão do
   `FeedbackSalvoEventListener`), tirando a chamada de rede externa do
   caminho de resposta.
3. **Corrida no contador de tentativas.** Um read-modify-write comum
   (ler `tentativas`, somar 1, salvar) perdia incrementos sob tentativas
   paralelas — o mesmo padrão de corrida do achado 1, num campo diferente.
   Corrigido com `$inc` atômico via `findAndModify`.
4. **Precisão do `iat`.** O claim `iat` do JWT só tem precisão de segundo
   (RFC 7519 NumericDate); comparar direto contra `senhaAlteradaEm` (com
   milissegundos) rejeitava, por engano, um refresh token emitido no MESMO
   segundo do reset mas de fato depois dele — um usuário que resetasse a
   senha e fizesse login de novo no mesmo segundo via a própria sessão nova
   ser recusada. Corrigido truncando `senhaAlteradaEm` ao segundo antes da
   comparação, o mesmo nível de precisão que o `iat` já tem.

Um quinto ponto (access tokens já emitidos continuam válidos até expirarem,
até 15 min, porque só o refresh é checado) **não é um achado novo** — já
estava registrado como trade-off explícito no plano antes da implementação,
por não valer a pena acrescentar uma leitura de banco a cada requisição
autenticada só para fechar uma janela de 15 minutos.

### Lição a repetir

1. **O mesmo padrão de corrida apareceu duas vezes na mesma entrega** (achados
   1 e 3) porque os dois vieram de um reflexo comum — "ler, decidir, salvar"
   — em vez de perguntar primeiro se o Mongo já resolve a operação de forma
   atômica. Antes de escrever um find-then-save/read-modify-write num campo
   que pode receber escrita concorrente, checar se `$inc`/upsert do
   `MongoTemplate` já cobre o caso — evita reintroduzir a mesma classe de bug.
2. **Um teste que passa "olhando de fora" pode não testar o mecanismo real.**
   `spy()` sobre `BCryptPasswordEncoder` para verificar o encode descartável
   quebrou a suíte inteira (métodos efetivamente finais no Spring Security,
   que o mock-maker padrão do Mockito não intercepta) — a correção não foi
   contornar com `verify` mais frouxo, foi isolar a verificação num
   `PasswordEncoder` mockado por interface, só naquele teste.

---

## M-013 — Confirmação obrigatória de e-mail no cadastro

**Data:** 10/09/2026 · **PR:** #224

### O que aconteceu

O PO abriu uma lacuna na feature de recuperação de senha (#110): sem confirmar o
e-mail no cadastro, um endereço com erro de digitação ou inexistente nunca recebe o
código de "esqueci minha senha" — a conta fica sem recuperação possível. Só é
possível entregar o reset de senha de forma honesta se o e-mail do cadastro for de
fato do usuário.

### O que mudou

- `POST /auth/registro` (via `UserServiceImpl.saveUser`) dispara, logo após criar a
  conta, o envio de um **código de 6 dígitos** — reutilizando a infraestrutura de OTP
  já criada para o reset de senha, **generalizada** de
  `PasswordResetTokenDocument` para `CodigoVerificacaoDocument` (chave composta
  `email + proposito`, upsert atômico, TTL de 15 min, limite de 5 tentativas com
  `$inc` — as duas correções de concorrência anteriores valem para os dois fluxos).
- `login` passa a recusar **403 `EMAIL_NAO_CONFIRMADO`** até a confirmação — depois
  de validar a senha, portanto sem abrir canal novo de enumeração. É 403, não 401: a
  credencial está correta, o acesso é que está condicionado à confirmação.
- `POST /auth/confirmar-email` e `POST /auth/reenviar-confirmacao` (públicos,
  resposta genérica em ambos os ramos do reenvio — e-mail inexistente e já confirmado
  gastam o mesmo BCrypt dummy que o ramo que envia, sem canal lateral de tempo).
- `EmailVerificadoBackfillRunner` (ApplicationRunner) migra, no startup, as contas
  anteriores à feature para `emailVerificado=true` (`$exists: false` → idempotente):
  sem isso, todo usuário já cadastrado seria trancado para fora no próximo login — o
  "efeito cobra" que uma correção não pode causar.
- Frontend: tela nova `ConfirmarEmailScreen`, alcançada tanto do sucesso do cadastro
  (`UserScreen`) quanto do bloqueio do login (`LoginScreen`), testada de ponta a
  ponta pelo novo `ConfirmacaoEmailFluxoIntegracaoTest` (o código é capturado do
  `EmailService` mockado — só o hash BCrypt é persistido, não há outro jeito de lê-lo).

### Achados do review deste PR

1. **Oráculo de tempo em `confirmarEmail`** (`security-review`): o ramo "código
   inexistente ou vencido" respondia ~80 ms mais rápido que "código errado" (sem o
   BCrypt `matches`) — um canal lateral que, com 2 requisições públicas, distinguia
   contas ativas não confirmadas (preservando o alvo preferencial da força bruta de
   código). Corrigido com o BCrypt dummy no ramo de ausência, igualando os custos.
2. **Skill `code-review` em execução forked travou em loop de deliberação** (0 tool
   uses, 47 s) no momento de revisar este diff — o portão foi cumprido manualmente
   em vez de relançar a skill às cegas ([OBS-005](../../skill-observations/OBS-005-code-review-forked-travado.md)).

---

## M-014 — Mapa e Detalhe do Hospital quebrados na Web pós-migração Mapbox

**Data:** 16/09/2026 · **PR:** #117

### O que aconteceu

Não foi um relato do PO: apareceu durante a verificação ao vivo dos fluxos do app
no Expo Web para escrever um tutorial de usuário (`/documentation-writer`). A aba
Mapa e o Detalhe do Hospital renderizavam tela preta, com o React acusando
`Element type is invalid... Check the render method of HospitalDetalheScreen` /
`GeolocalizacaoContent`.

### Diagnóstico

A migração MapLibre → Mapbox (`@rnmapbox/maps` v10, já em `develop`) importa os
componentes de mapa (`MapView`, `Camera`, `ShapeSource`, `FillLayer`, `LineLayer`,
`MarkerView`) direto de `@rnmapbox/maps` nas duas telas. Essa biblioteca é nativa
(iOS/Android) e não publica build Web — no navegador os componentes chegam
`undefined`, e o React lança o erro ao tentar renderizá-los. `mapbox-gl` (a lib JS
equivalente) já estava no `package.json` desde a migração, mas nunca foi conectada
a nenhuma tela.

### O que mudou

- `frontend/src/utils/mapkit/index.js` (nativo): reexporta `@rnmapbox/maps` sem
  alterar comportamento — Android/iOS não mudam.
- `frontend/src/utils/mapkit/index.web.js`: implementa o mesmo subconjunto de API
  com `mapbox-gl`, cobrindo só o que as duas telas usam de fato — câmera imperativa
  (`setCamera`/`fitBounds`), geofences como fonte GeoJSON com clique detectando
  todas as features sobrepostas no ponto (mesmo contrato que o BUG-11 depende para
  oferecer a lista de escolha), e marcadores React renderizados via portal
  (`react-dom/client`) dentro de um `mapboxgl.Marker`.
- `frontend/src/utils/mapStyle.web.js`: variante Web da URL de estilo e do token de
  acesso (o arquivo original chama `Mapbox.setAccessToken`, inexistente na Web).
- Import trocado de `@rnmapbox/maps` para `../../../utils/mapkit` nas duas telas —
  a resolução por plataforma (`.web.js`) é automática no bundler, sem `if (Platform...)`.

### Achado do `code-review` deste PR

O `value` do `SourceContext.Provider` em `ShapeSource` era um objeto literal novo a
cada render. Como `GeoLocalizacaoScreen` re-renderiza a cada leitura de GPS, isso
fazia o efeito de `FillLayer`/`LineLayer` (dependente da identidade de `origem`)
remover e recriar a layer do geofence continuamente — um "piscar" visível, a mesma
categoria de quebra que este PR corrige. Memoizado com `useMemo`/`useCallback`.

### Achado ao testar o fluxo real (não coberto pelos testes automatizados)

Depois do primeiro deploy da correção, clicar num marcador de hospital **no mapa**
(não na lista) para abrir o detalhe deixava a tela em branco — os testes com mock
não pegam porque não exercitam o desmonte real do `mapbox-gl`. Causa: React desmonta
a árvore de cima para baixo; ao sair da aba Mapa, o cleanup do próprio `MapView`
(`mapa.remove()`) roda **antes** dos cleanups de `ShapeSource`/`FillLayer`/
`LineLayer`/`MarkerView`, que tentam operar num mapa que o mapbox-gl já destruiu por
dentro. Com o catálogo completo (~300 marcadores) montado, o mesmo desmonte em massa
também chamava `root.unmount()` de cada `createRoot` do `MarkerView` de forma
síncrona em pleno commit do React-Native-Web — "Attempted to synchronously unmount a
root while React was already rendering", centenas de vezes. Corrigido envolvendo as
operações de cleanup em try/catch silencioso (cleanup de mapa é best-effort: se ele
já não existe, não há nada a desfazer) e adiando `root.unmount()` com
`queueMicrotask`.

### Verificação

Backend local + MongoDB descartável (container à parte, sem tocar no volume
existente nem no Atlas de dev compartilhado) com os ~339 estabelecimentos reais
importados pelo seed: lista de hospitais, detalhe com geofence, mapa com ~330
marcadores, clique num marcador do mapa (abrir → voltar → abrir outro, em ciclo) e o
seletor de sobreposição do BUG-11 testados manualmente no navegador, sem erros no
console. `npx jest` (390/390) e `npx eslint` (0 erros/avisos nos arquivos novos ou
alterados) sem regressão.

---

## M-015 — Mapa: card do hospital ao tocar no marcador (padrão "Decolar")

**Data:** 20/09/2026 · **PR:** #123 (substitui o #122, fechado pelo GitHub ao renomear a branch) · reenquadramento ao voltar: #124

### O que o PO pediu

Na aba Mapa, ícones de hospital; ao selecionar um, abrir um card com as informações
básicas; ao tocar no card aberto, ir para a página de detalhe (referência: telas de
hospedagem do Decolar, com marcador destacado e card com botão de fechar).

### Achado ao investigar

O critério de aceite 3 da F-07 (`Features-MVP` v2.2) **já exigia** isso — "toque no pin
exibe card de detalhe rápido; toque no card navega para o Detalhe". O código fazia o
contrário: tocar no marcador navegava direto. O Relatório de Aderência dizia
"F-07 funcional" sem notar a diferença. Por isso os testes de BUG-04/05/10/11 —
escritos contra o comportamento antigo — quebraram (8) e foram **adaptados**, não
apagados: cada um continua provando o mesmo risco (desmontar o mapa antes de navegar,
container que reserva espaço, âncora simétrica, seletor de sobreposição).

### O que mudou

- `GeoLocalizacaoScreen`: estado `hospitalSelecionadoId`; toque no marcador seleciona,
  destaca (azul, ordem de renderização por último para ficar por cima) e centraliza a
  câmera sem mexer no zoom; o card (`CSHospitalCard` reaproveitado, com `CSIconButton`
  para fechar) fica **fora** do `MapView` — sobrevive ao desmonte-antes-de-navegar do
  BUG-04 e a seleção persiste ao voltar do detalhe. Marcador vira só ícone.
- `CSHospitalCard`: prop opcional `distancia` ("1,2 km de você"); ausente, a linha some
  (nunca "N/D").
- `mapkit/index.web.js` — **dois defeitos do shim Web só apareceram rodando o app real**
  (o mock do Jest não os pega):
  1. `flyTo({ zoom: undefined })` no `mapbox-gl` vira NaN e descarta o voo: o mapa não
     se mexia ao centralizar sem alterar o zoom. Agora só repassa as chaves informadas.
  2. `mapbox-gl` v2 só reage a resize da janela; o container encolhia quando a
     mensagem de GPS entrava (canvas 615 px num container de 526 → mapa descentrado,
     ~90 px cortados). Agora um `ResizeObserver` chama `map.resize()`.
  3. Os filhos do mapa (a `Camera` entre eles) só montam depois do evento `load`; ao
     **voltar do detalhe**, o efeito de enquadramento da tela rodava com `cameraRef`
     nulo e o `fitBounds` caía no vazio — o mapa reaparecia no Brasil inteiro, com os
     ~340 marcadores num borrão. Achado ao repetir o fluxo com cliques reais (o teste
     BUG-04 de "reenquadrar ao voltar" usa mock síncrono e passava). Agora o `MapView`
     do shim chama `onDidFinishLoadingMap` (mesma prop do `@rnmapbox/maps`) depois da
     montagem dos filhos, e a tela reenquadra nesse gancho. Anterior a este PR, mas
     estragava o fluxo "voltar com o card aberto".

### Achados do `code-review` deste PR

Corrigidos:
- **Seleção pendurada:** o `id` do hospital selecionado ficava guardado quando o raio o
  tirava da lista, e o card **voltava sozinho** ao restaurar o raio. Trocar o raio agora
  fecha o card (2 testes; mutação da correção morta).
- `converterAncora`/prop `anchor` do `MarkerView` Web: código morto depois do BUG-10
  (nenhum chamador em `src`), com comentário que ainda descrevia a âncora assimétrica.
  Removidos.
- Docstring do `CSHospitalCard` dizia que lista e mapa mostram distância (critérios 3 e
  4); só o mapa passa a prop. **O critério 4 da F-07 (distância na lista) segue em aberto.**

Aceitos, com o motivo:
- **Card cortado em tela muito curta:** o "X" fica 20 px acima do card, dentro de um
  container com `overflow: hidden`; some se a área do mapa tiver menos de ~230 px. O app é
  `portrait`, então só ocorre em aparelhos de altura útil < ~560 dp. Não validável aqui.
- **Toque no marcador também dispara o `ShapeSource` (Web):** medido no app real em zoom
  alto — com unidades empilhadas abre o card da de cima **e** o seletor "Várias unidades
  neste local" (que atualiza o card ao escolher). Já ocorria antes do PR e ajuda no caso
  empilhado; com uma unidade só, a seleção dupla é idempotente.
- Área de toque de 40 px (< 48 dp do RNF-01), remontagem dos 2 marcadores a cada troca de
  seleção e três varreduras lineares na lista de ~340: custo baixo, sem aparelho para
  medir; ficam como follow-up.

### Verificação

- `npx jest`: 410/410; `npm run lint`: 0 erros, 16 avisos = o teto (nenhum novo).
- **Mutação** (o critério do PO): 10 mutações na tela/card e 4 no shim Web, todas mortas
  pelos testes; arquivo restaurado e conferido por `diff` depois de cada rodada.
- App Web real contra a API de dev (~340 marcadores), com **cliques reais** e capturas de
  tela: marcador → card → detalhe → voltar (seleção persiste e o mapa reenquadra o DF) →
  trocar de hospital (marcador selecionado exatamente no centro do mapa) → fechar pelo X →
  trocar o raio (o card fecha e não volta ao restaurar "Todos"; canvas 526 px = container);
  zero erros no console.

### O que **não** foi validado

Aparelho físico: o toque no marcador usa props de responder do RN (não há como validar
gesto real aqui) e a área de toque é 40 px, abaixo dos 48 dp do RNF-01. No Web não há GPS
no navegador, então a linha de distância não aparece lá. Possíveis evoluções (fora deste
PR): ícone por categoria (UPA/UBS/hospital), tocar no mapa para fechar o card.

---

## M-016 — Bottom Tabs atrás da barra de navegação do sistema (Android)

**Data:** 22/09/2026 · **PR:** #125

### O que o PO reportou

Capturas de tela do aparelho físico: em celular com a barra de navegação clássica do
Android (os 3 botões na tela, não gestos), a barra de abas (Início/Hospitais/Mapa/Perfil)
ficava atrás dos botões do sistema — impossível tocar nela.

### Diagnóstico

`Tabs()`, em `App.js`, define `tabBarStyle` com `height: 64` e `paddingBottom: 8` fixos.
O `@react-navigation/bottom-tabs` soma sozinho a área de sistema (`insets.bottom`) à
altura e ao padding **quando a tela não define os dois no `tabBarStyle`** — mas um
`tabBarStyle` customizado entra depois no array de estilos da barra e **sobrescreve** os
dois, descartando o inset (confirmado no código-fonte da lib, `BottomTabBar.js`:
`getTabBarHeight` só soma `insets.bottom` se `style.height` não vier definido; o
`paddingBottom` do array default sofre o mesmo destino). Com a barra de gestos o inset é
~0 e o bug não aparece — só se manifesta com a barra clássica, que tem inset real. É por
isso que passou despercebido: a Web e os emuladores usados até aqui não têm barra física.

### O que mudou

- `App.js`: `Tabs()` chama `useSafeAreaInsets()` e soma `insets.bottom` à `height` e ao
  `paddingBottom` do `tabBarStyle`, em vez de valores fixos.
- Teste novo em `App.test.js`: o mock de `react-native-safe-area-context` ganhou um
  `__setMockInsets` (antes devolvia sempre zero, escondendo justamente este bug) para
  simular um aparelho com barra clássica (`insets.bottom: 48`) e afirmar que a `height`/
  `paddingBottom` da barra somam o inset.

### Achado à parte, fora do escopo desta correção

Rodando a suíte inteira várias vezes seguidas, `EsqueciSenhaScreen.test.js` (teste
"'Reenviar código' volta para a etapa e-mail...") falhou de forma intermitente (1 em 4
execuções) por causa de assincronia: `avancarParaEtapaCodigo()` só espera o **mock do
serviço** ser chamado, não a **UI** mudar de etapa, e o teste seguinte pressiona
"Reenviar código" antes de a tela necessariamente já ter trocado de etapa. Não é
código de produção quebrado — é o teste que corre risco de dar falso negativo. Registrado
aqui para abrir tarefa própria; nenhum arquivo desse teste foi tocado neste PR.

### Verificação

- Teste novo mata a mutação (altura/padding fixos de volta, e só um dos dois corrigido).
- `npx jest`: 411/411 (rodado 4× para checar estabilidade — só a flakiness pré-existente
  acima apareceu, e só 1 das 4 vezes). `npm run lint`: 0 erros, 16 avisos = o teto.
- Não testado no aparelho físico que reportou o bug — só a lógica confirmada contra o
  código-fonte da lib e o teste de regressão. Fica como validação pendente do PO no
  próximo APK.

---

## M-017 — Ambiente de homologação e APK que atualiza sem desinstalar

**Data:** 22/09/2026 · **PRs:** #126 (APK) · #127 (homologação)

### O que o PO pediu

Fechar uma tag de homologação levando a `develop` para a `master`, com ambiente
separado, e APK versionado que atualize sem desinstalar — até aqui todo APK novo
exigia desinstalar o anterior (`apk-develop-release-ASSINATURA-EFEMERA-…`).

### Decisões do PO

`master` = homologação (produção fica para `release/<tag>`) · APK em **GitHub
Releases** · banco `saude_monitor_hom` no mesmo cluster Atlas, com usuário próprio ·
APK HML **lado a lado** com o de dev.

### Diagnóstico (medido antes de mudar)

- **Por que o APK exigia desinstalar — duas causas, não uma:** o secret da chave nunca
  foi criado (cada build gerava uma chave nova) **e** o `versionCode` era `1` fixo. Só
  corrigir a chave não bastaria: sem `versionCode` crescente o Android não reconhece o
  APK novo como atualização.
- `master` estava 277 commits atrás da `develop`; o CD do backend mandava `master` para
  secrets `_PROD` inexistentes; nenhum GitHub Release existia.
- **Deriva de documentação:** `deploy/google/setup-gcp.sh` criava secrets
  `saude-monitor-*-dev` que o workflow nunca leu (os de dev em uso se chamam `MONGO_URI`,
  `JWT_SECRET`, `RESEND_API_KEY`, criados à mão); o manual de git-flow ainda descrevia o
  Render e `master` = produção.

### O que mudou

- **APK** (`build.gradle` + `cd-mobile-apk.yml`): chave de release lida de secrets;
  `versionCode`/`versionName` por build; pacote e nome por ambiente (`.dev`/`.hom`;
  sem sufixo reservado a produção). Homologação **falha** sem a chave, em vez de
  publicar um APK que ninguém consegue atualizar depois.
- **`cd-homologacao.yml`** (novo): versão `vX.Y.Z-rc.N` → backend HML + 3 smoke tests →
  APK apontando para a URL recém-publicada → tag + GitHub Release. Se qualquer etapa
  falhar, não há tag. Recusa versão menor que a última homologada.
- **Backend:** `master` → `saude-monitor-backend-hom` com secrets `_HOM`; GitHub
  Environments (`desenvolvimento`/`homologacao`/`producao`) com histórico de deploy.
- `deploy/google/setup-homologacao.sh`: cria os secrets `_HOM` sem expor valores (gera o
  `JWT_SECRET_HOM` sozinho; recusa URI que não aponte para `saude_monitor_hom`).

### Achados do `code-review` (PR do APK), corrigidos antes do PR

Entradas vazias do chamador caíam em valores de dev (URL e versão) · secrets não
declarados no `workflow_call` deixariam o mapa em branco em silêncio · só 1 dos 4
secrets da chave era checado (senha errada só aparecia após ~20 min de Gradle — agora
`keytool -list` antes) · chave de release usável a partir de qualquer branch ·
concorrência cancelando o APK de homologação · `DEPLOY.md` desatualizado. **Aceito:**
build local sem `-Pambiente` sai com o pacote sem sufixo (a CLI do Expo abre o app por
ele; produção ainda não existe).

### Achados do `code-review` (PR do ambiente de homologação), corrigidos antes do PR

- **Disparo manual fora da `master`** publicaria o backend de DEV e uma "rc de
  homologação" apontando para ele — o job `versao` agora recusa outra ref.
- **Backend publicado antes do APK:** se o APK falhasse, o HML ficaria com código novo
  sem rc, e o APK antigo dos testadores falando com uma API que pode ter mudado. A ordem
  virou **APK → backend → tag**; o APK usa a URL determinística do Cloud Run
  (`<serviço>-<nº do projeto>.<região>.run.app`, conferida no serviço de dev) e o job
  final prova que ela responde antes de publicar.
- **`release.yml` cortava produção da ponta da `master`** — que agora é homologação e
  pode ter commit não homologado. Passou a receber a **tag da rc validada**.
- Script de secrets aceitava valor vazio (deixava secret sem versão, tratado como "já
  existe" na execução seguinte); comentário da fila de concorrência prometia algo que o
  GitHub não faz (só 1 execução pendente por grupo); clone completo só para ler tags.
- **Aceito:** toda promoção gera rc, mesmo sem mudança de código — promoção é ato
  deliberado e a rc é o retrato daquele commit.

### Verificação

- **CI real** (run 35768427033, dispatch na branch): APK `com.gabrielvogado.saudemonitor.dev`,
  `versionCode 49`, `1.0.0-dev.49`, nome "Radar Saúde DEV" (lido com `aapt2` no APK
  baixado); assinado pela chave efêmera, como esperado sem os secrets, e com a branch e
  `-ASSINATURA-EFEMERA` no nome do arquivo.
- Gradle local (JDK 17): manifesto HML com pacote `.hom`, nome "Radar Saúde HML",
  versão das propriedades; `signingReport` usa a chave quando fornecida e a `debug` sem
  ela; ambiente inválido derruba o build.
- Lógica do workflow simulada fora do CI: assinatura em 8 cenários e cálculo de versão
  em 6 contra um remoto local (primeira rc, sequência, re-execução no mesmo commit, troca
  de base, versão menor recusada, `1.10.0` sem confundir com `1.1.0`).

### Primeira rc (23/09/2026) — três falhas, três lições

1. **`bad auth` no Atlas:** a senha dentro de `MONGO_URI_HOM` não era a atual do usuário
   `saude_monitor_hom`. O pipeline se protegeu como desenhado — APK pronto, backend
   recusado, **nenhuma tag criada**. Corrigido com nova versão do secret.
2. **Seed parado por CPU:** com o banco vazio, o `SeedRunner` (ApplicationRunner) roda
   **depois** de o Tomcat abrir a porta; o Cloud Run já considera a instância pronta e
   estrangula a CPU entre requisições. O seed só avançava durante as requisições do smoke
   test (114 → 135 → 154 hospitais, medido pela API) e o `/actuator/health` ficava
   `OUT_OF_SERVICE` (readiness só vira `UP` depois dos runners). **Risco:** instância
   desligada no meio deixaria o banco parcial para sempre (`skip-if-not-empty`).
   Destravado alimentando requisições até `Concluído — novos: 339`. **Causa estrutural
   aberta:** vale para qualquer banco vazio no Cloud Run (produção incluída) — o seed
   precisa rodar antes de a porta abrir, ou com CPU sempre alocada.
3. **Reexecução só dos jobs que falharam** não preserva outputs de workflow reutilizável:
   o nome do artefato chegou vazio e o `download-artifact` tentou baixar tudo. O job
   `release` passou a achar o APK pelo commit e tirar a versão do nome do arquivo.

### O que ainda não foi validado

A cadeia inteira (`cd-homologacao.yml`) só roda de verdade no primeiro push na
`master`, depois que o PO criar a chave e os secrets. E "instalar por cima sem
desinstalar" só se confirma num aparelho, com duas rcs seguidas.

---

## M-018 — Rate limit contornável por X-Forwarded-For forjado; limites por ambiente

**Data:** 23/09/2026 · **PR:** #131

### Como apareceu

Ao planejar os testes de desempenho da homologação (100 usuários saindo de uma única
máquina), a leitura do `RateLimitFilter` mostrou duas coisas: os limites da F0-04 (10
logins/min e 60 req/min por IP nas rotas públicas) mediriam o limitador, não o sistema —
e a chave do limite era o **primeiro** endereço do `X-Forwarded-For`, que é escrito pelo
próprio cliente.

### Falha de segurança

Trocando o `X-Forwarded-For` a cada requisição, qualquer cliente caía numa chave nova e
**nunca** era limitado — inclusive no login, anulando a proteção contra força bruta de
senha. Agora vale o endereço acrescentado pelo proxy confiável (o N-ésimo contando da
direita; N = `app.ratelimit.proxies-confiaveis`, 1 no Cloud Run), lendo **todas** as
linhas do cabeçalho (achado do code-review: ler só a primeira reabria o contorno).

### O que mudou

- Limites em `app.ratelimit.*` (padrões iguais aos de antes), validados no startup —
  um `0` faria toda rota pública, inclusive o health check, responder 429.
- Homologação: **300** logins/min e **2000** req/min públicas, dimensionados para a
  jornada de 100 usuários. Não ilimitados: o serviço é público, e login sem limite abriria
  força bruta contra as contas de homologação (achado do code-review — a primeira versão
  usava 100000).
- 429 registrado em log com o IP, **uma vez por IP por janela** (não uma por requisição),
  para conferir em produção que a chave é o cliente e não o proxy.

### Verificação

- Testes novos: cabeçalho forjado, várias linhas de cabeçalho, 0/1/2 proxies, cabeçalho
  curto, limites por configuração. **4 mutações, 4 mortas** (voltar a ler o primeiro
  endereço; ignorar `proxies=0`; limite fixo em 60; ler só a primeira linha).
- Suíte do backend: 270 testes, 0 falhas (com Testcontainers).
- `security-review`: sem achados. `code-review`: 6 achados corrigidos; aceitos —
  reserva no endereço da conexão (no Cloud Run o cabeçalho sempre existe), troca pelo
  `RemoteIpValve` (outro escopo), contadores por instância/IPv6 (pré-existente; hoje
  máximo de 1 instância).

### A conferir depois do deploy

Que no Cloud Run o endereço mais à direita é mesmo o do cliente: o log de 429 mostra a
chave usada; comparar com o IP de quem gerou o 429.
## M-019 — Testes de desempenho da homologação: métricas ao vivo, relatório e limites gratuitos

**Data:** 23/09/2026 · **PR:** #133

### O que o PO pediu

Testes de desempenho "partindo do sistema como um usuário final" — com check-ins,
checkouts e feedbacks, fora o "esqueci minha senha" —, um sistema de análise de métricas
com relatório, acompanhamento **ao vivo** das requisições, e sem estourar os limites
gratuitos do Cloud Run e do Atlas. Ferramenta indicada pelo PO: a skill
`jovd83/performance-testing-skill` (instalada após auditoria: sem `postinstall`, scripts só
leem JSON do k6; varredura do instalador "Safe/0 alertas"). O primeiro nome indicado,
`qaskills`, não existe no npm — nomes parecidos pertencem a outros autores.

### O que mudou

`perf/` (roda no Docker local, custo zero): Prometheus coletando o `/actuator/prometheus`
da homologação (com um ADMIN de coleta e renovação do token de 15 min), k6 enviando as
métricas do lado do usuário por *remote write*, Grafana com painel ao vivo (atualiza a cada
5 s), jornada k6 com 12 fluxos medidos um a um, **vigia** que aborta o teste acima de 90
op/s no Mongo, scripts de preparo/limpeza dos dados de teste e relatório de análise
(cliente + servidor + Mongo por comando + consumo dos limites gratuitos).

### Limites que decidem o desenho (medidos nas páginas oficiais em 23/09/2026)

O gargalo não é o Cloud Run (2 milhões de requisições/mês), é o **Atlas M0: 100
operações/s** — acima disso o Atlas estrangula o cluster, que é o **mesmo do dev**. A carga
foi dimensionada a partir do custo medido de uma jornada, não de um palpite.

### Achados durante a construção

- **Jackson 3 recusa primitivo ausente:** o `LoginRequest` tem `boolean rememberDevice`
  primitivo; um corpo sem ele volta 400 "corpo malformado". O app sempre o envia; os
  scripts passaram a enviar. Vale para qualquer cliente novo da API.
- **Contagem por `increase()` subestimava:** série que nasce no meio da janela perde o
  primeiro valor — o baseline mostrava 15 requisições onde houve 28. O relatório passou a
  usar a diferença dos contadores entre início e fim.
- O Cloud Run não expõe CPU ao contêiner (`process_cpu_usage = -1`); o relatório diz
  "indisponível" em vez de um número falso.
- O renovador do token gravava num volume sem permissão e falhava **sem aviso**; agora
  roda como root e registra a falha.

### Achados do `code-review`, corrigidos antes do PR

- **Vigia cego sob carga:** sem dado no Prometheus (coleta lenta, token expirado, cold
  start) ele lia "0 op/s" e parava de proteger o limite. Agora "sem dado" conta como alerta
  e aborta após 30 s.
- **Limpeza apagava nota real:** apagar o agregado de todo hospital tocado sumiria com a
  nota de quem tem avaliações reais. Agora só apaga onde não sobrou dado real; nos demais
  marca a visita real mais recente para o job do backend recalcular.
- Um usuário de carga inexistente podia ser sorteado (o vigia ocupa um id de VU); o vigia
  somava VUs de execuções anteriores; senhas e URI apareciam como argumento de processo.

### Baseline (23/09/2026, 2 usuários)

24/24 verificações, **0 erros**, **p95 da jornada 165 ms** (meta 300 ms); fluxo mais lento
login (p95 230 ms). **≈ 61 operações de Mongo por jornada** → carga de 100 usuários
dimensionada em ~50 op/s de pico, com início espalhado em 120 s.

---

## M-020 — `raioKm` negativo derrubava a listagem com HTTP 500 (achado do pentest)

**Data:** 23/09/2026 · **PR:** #136

### Como apareceu

Pentest autorizado da homologação (F-01, `Documentos/12-seguranca/Pentest-HML-2026-09-23.md`):
`GET /api/v1/hospitais?latitude=-15.8&longitude=-47.9&raioKm=-5` respondia **HTTP 500**.

### Causa

`HospitalServiceImpl.buscarProximos` passava o parâmetro direto para
`maxDistance(raioKm * METROS_POR_KM)`. Com `raioKm` negativo, o MongoDB recusa a
`maxDistance` negativa e a exceção não tratada virava 500 (erro genérico), em vez de um
400 de validação. `latitude`/`longitude` fora de faixa iam pelo mesmo caminho.

### O que mudou

- `HospitalController.listar`: `@DecimalMin(value="0", inclusive=false)` + `@DecimalMax("1000")`
  em `raioKm`; `@DecimalMin/@DecimalMax` de faixa em `latitude` (-90..90) e `longitude`
  (-180..180). Bean Validation ignora `null`, então o filtro por raio segue opcional.
- Teste em `HospitalListagemValidacaoIntegracaoTest` (contexto completo — o MockMvc
  standalone não instala o `MethodValidationPostProcessor`, então validaria com o bug
  presente). 6 casos; mutação confirmada (sem a constraint, 3 caem com 500/200).

### Verificação

- `raioKm=-5|0|5000` e `latitude=120` → 400 `CAMPOS_INVALIDOS`; `raioKm=5` e sem filtro → 200.
- Suíte do backend: 278 testes, 0 falhas.

---

## M-021 — F-02/F-03 do pentest: 401 vs 403 e HSTS ausente

**Data:** 23/09/2026 · **PR:** #138

### Como apareceu

Achados F-02 e F-03 do pentest de 23/09/2026
(`Documentos/12-seguranca/Pentest-HML-2026-09-23.md`), ambos informativos — o F-01
(`raioKm`, mesma sessão) já tinha sido corrigido no M-020.

### F-02 — 401 em vez de 403 para dono divergente

`NaoAutorizadoException` (401) era usada tanto para "não autenticado" quanto para "está
autenticado, mas o recurso é de outro usuário" (BOLA em visita e feedback) — os dois
casos misturados na mesma classe, apesar de terem semântica HTTP diferente: 401 significa
"sem credencial"; aqui a credencial existe e é válida.

### O que mudou (F-02)

- Nova `AcessoNegadoException` (403, código `ACESSO_NEGADO`) — o mesmo código que
  `RestAccessDeniedHandler` já usa para BFLA (papel insuficiente via Spring Security);
  agora BOLA (dono divergente, decidido em serviço) usa o mesmo código.
- `VisitaServiceImpl.obterAtivaOu409` e `FeedbackServiceImpl.exigirDono` passam a lançar
  `AcessoNegadoException` em vez de `NaoAutorizadoException`. Os demais usos de
  `NaoAutorizadoException` (login, refresh, "usuário não autenticado") ficaram como
  estavam — são 401 de verdade.
- Frontend conferido: o interceptor de refresh de token só age em `status === 401`; o
  tratamento de fila offline trata 400–499 igual. A troca não quebra nenhum fluxo do app.

### F-03 — sem HSTS

Sem `Strict-Transport-Security` nas respostas. Causa: o writer padrão do Spring Security
só emite o cabeçalho quando `request.isSecure()` é verdadeiro — e no Cloud Run o TLS
termina no front-end do Google, a aplicação recebe a conexão como HTTP simples, então
`isSecure()` é sempre falso.

### O que mudou (F-03)

- `SecurityConfig` registra um `HstsHeaderWriter` com `AnyRequestMatcher.INSTANCE`, que
  emite o cabeçalho sempre, sem depender do esquema visto pelo contêiner.
- **Decisão que ficou registrada:** não usar `server.forward-headers-strategy=framework`
  para isso (resolveria o `isSecure()` de forma mais "correta", mas o
  `ForwardedHeaderFilter` do Spring confia cegamente no primeiro endereço de
  `X-Forwarded-For` — reabriria por outro caminho o contorno de rate limit que o M-018
  fechou no `RateLimitFilter`).

### Verificação

- Testes novos: `VisitaServiceImplTest` e `FeedbackServiceImplTest` (dono divergente →
  403), `HospitalListagemValidacaoIntegracaoTest` (cabeçalho HSTS presente numa conexão
  não seguera simulada pelo MockMvc — o mesmo cenário do Cloud Run real).
- 3 mutações, 3 mortas (voltar cada troca ao estado anterior derruba o teste
  correspondente).
- Suíte do backend: 281 testes, 0 falhas. `code-review`: sem achados.

---

## M-022 — Re-medição do Épico 8 (E8-01, E8-02, E8-08): documento alinhado ao número real

**Data:** 24/09/2026 · **PR:** #141

### Como apareceu

Pedido do PO para confirmar o estado real de itens do Épico 8 em vez de repetir o
`De-Para-Backlog-Features.md`, cuja última verificação era de **02/09/2026** — antes da
migração para o Cloud Run e das ondas de teste. Régua da casa: **proibido afirmar um
estado sem medi-lo**. Nada abaixo veio do documento; cada número saiu de uma execução de
24/09/2026.

### E8-01 — cold start: continua **não resolvido** (confirmado pela via autoritativa)

- `gcloud run services describe saude-monitor-backend-hom --region=southamerica-east1`:
  annotation `autoscaling.knative.dev/minScale` **ausente** (⇒ `--min-instances=0`, default
  do Cloud Run) e `maxScale='1'`. O piso que eliminaria o cold start nunca foi aplicado.
- A primeira requisição da sessão veio 200 em 0,23 s — **medida de instância quente**, por
  tráfego recente dentro da janela de ociosidade, **não** por instância mínima; não avalia
  esta estória, exatamente como o próprio E8-01 já registrava.
- Achado lateral: `maxScale=1` é um teto de **uma** instância — irrelevante para o cold
  start, registrado no E8-01 por ser um limite de escala real.
- **Tentativa de reproduzir o cold start:** após **16 min sem tráfego** (da minha parte), a
  primeira requisição voltou 200 em **0,656 s** (a segunda, 0,188 s) — **sem 503 e sem os
  ~14 s do JVM**. A instância ainda estava viva: a janela até escalar a zero é maior que 16
  min, ou tráfego real da homologação resetou o relógio. Resultado empírico **inconclusivo**.
- **Logs do Cloud Run (48 h), fonte autoritativa:** 503 reais em `/actuator/health` existem
  (23/09 12:32, 06:22, 02:43 UTC), mas os do período **coincidem com `DEPLOYMENT_ROLLOUT`**
  nos mesmos instantes — arranque por deploy, não por ociosidade; latência baixa
  (0,007–0,587 s), o 503 falha rápido por falta de capacidade. **Nenhum 503 em 24/09.** O
  cold start segue possível (`min=0`), mas o exemplar limpo por ociosidade continua sendo o
  de 05/09 (14,778 s) — não reproduzido hoje.

### E8-02 — latência quente: os GET **cumprem** o orçamento; o **login não**

12 amostras por endpoint, ponta-a-ponta da máquina local até o Cloud Run (São Paulo),
serviço quente (meta RNF-02: p95 ≤ 300 ms):

| Endpoint | p50 | p95 | max |
|---|---|---|---|
| `GET /actuator/health` | 182 ms | 209 ms | 209 ms |
| `GET /api/v1/hospitais?page=0&size=1` (find) | 226 ms | 242 ms | 263 ms |
| `GET /api/v1/hospitais?...&raioKm=5` (geo, F-07) | 175 ms | **196 ms** | 210 ms |
| `POST /api/v1/auth/login` (conta ADMIN de carga) | 318 ms | **1074 ms** | 4263 ms |

Os GET batem com o k6 do `perf/` (p95 157 ms com 100 usuários, M-019). Os "1,9–4,9 s" do
De-Para eram estado frio/Render antigo, nunca re-medido sobre o Cloud Run quente. **O
login estoura o orçamento** (p50 já em 318 ms, p95 1074 ms), pior que os 310 ms do k6: é o
caminho do **BCrypt**, CPU-bound por desenho, e o `maxScale=1` (uma vCPU) explica a cauda
longa (max 4263 ms). Os usuários de carga `perf-N` foram limpos (login 401); usei a conta
ADMIN coletora, que passa pelo mesmo caminho de autenticação. **Ressalvas:** (a) fechar o
E8-02 exige trazer o login ao orçamento **ou** aceitá-lo como exceção justificada do
BCrypt; (b) 12 amostras de um cliente **não** são teste de carga; (c) o `maxScale=1` limita
sob concorrência acima de uma instância; (d) o cold start (E8-01) segue como o pior caso.

### E8-08 — cobertura: subiu nas duas pontas; frontend ainda **abaixo** dos 90% do PO

Suítes completas rodadas em 24/09/2026, 0 falhas.

- **Frontend** (`jest --coverage`, 411 testes / 42 suítes), lido do `text-summary` da run
  (o `coverage-summary.json` do repositório estava desatualizado, de uma run anterior):
  **84,32%** statements · **73,49%** branches · **80,14%** functions · **85,29%** lines.
  Régua do PO é 90% nas quatro — **nenhuma atinge**; *branches* é a mais distante (−16,5pp).
  Ainda assim, subiu em tudo sobre o último snapshot do De-Para (79,71/67,72/77,67/80,22).
- **Backend** (`gradlew test jacocoTestReport`), lido do `jacocoTestReport.xml`:
  **80,15%** instruções · **65,92%** branches · **79,24%** linhas (piso próprio 65%/50%,
  cumprido). Muito acima do documento (67,49% / 51,78%).

### Decisão do PO (24/09/2026)

Diante dos números acima, o PO decidiu:

- **E8-02 — fechar com exceção documentada.** Os caminhos **GET** cumprem o orçamento do
  RNF-02 sob carga (k6 M-019: 100 usuários, p95 157 ms) e no spot check quente de hoje. O
  **login** é aceito como **exceção justificada**: o BCrypt é lento por segurança, por
  desenho, e trazê-lo abaixo de 300 ms significaria enfraquecer o custo do hash. Estória
  marcada ✅ **com exceção**; placar do Épico 8 vai a 8/15. Se a exceção precisar ser revista,
  o ponto de ataque é o `maxScale=1` (cauda sob concorrência), não o BCrypt em si.
- **E8-01 — só medir, não decidir agora.** A troca para `--min-instances=1` (que eliminaria
  o cold start ao custo de uma instância ociosa cobrada 24/7) **não** foi feita nesta sessão;
  fica para decisão do time. Os números e a config ficam registrados. Estória segue 🟡.

### O que mudou

- `De-Para-Backlog-Features.md`: nota de verificação do cabeçalho, correção do parêntese
  "1–5 s por requisição com o serviço quente" no aviso do Placar (contradito pela medição),
  e apêndice de 24/09/2026 nas linhas **E8-01** (config + sonda de ociosidade + logs),
  **E8-02** (🔴 → ✅ com exceção, GET + login) e **E8-08**. **Placar do Épico 8: 7 → 8 de 15
  (47% → 53%)**, pela decisão do PO abaixo.
- **Armadilha de medição corrigida (PR #142, `fix(testes)`):** o `jest.config.js` ganhou o
  reporter `json-summary`, para o `coverage-summary.json` regenerar a cada run e não mais
  enganar como enganou aqui (mostrava a "Onda 1" sobre uma run de 411 testes). Verificado:
  mtime regenerado e `total` idêntico ao `text-summary`.
- Fora essa correção de test-infra, nenhuma mudança de código: esta entrada é medição e
  alinhamento documental.

### Verificação

- Reprodutível: `gcloud run services describe`, `gcloud logging read` (503/`Starting new
  instance`), `curl -w "%{time_total}"` em laço (GET e `POST /auth/login`), sonda de cold
  start com 16 min de ociosidade, `jest --coverage`, `gradlew jacocoTestReport`. Números
  acima são a saída dessas execuções.

---

## M-023 — Painel Administrativo Web (F-11/Épico 7) retomado: fundação + primeiras estórias

**Data:** 24–25/09/2026 · **PRs:** #143, #144, #145, #147, #148, #150, #151 · **ADRs:** ADR-012, ADR-013

> Registro consolidado da frente do painel (backfill de conformidade — o `CLAUDE.md`
> pede registrar melhorias reais no Historico, e esta frente vinha só em ADRs + De-Para).

### O que apareceu

O Épico 7 (Painel Admin Web), adiado desde 02/09 (D-01), foi **retomado por decisão do PO
em 24/09/2026**. O fluxo de moderação (E1-06) e a gestão de hospitais dependem dele.

### O que mudou

- **Stack e fundação (ADR-012, #143):** SPA **Angular 21** em `admin/` (Node 20.19 não roda
  o v22), autocontida para o split futuro em repos (`radar-saude-mobile`/`painel-admin-frontend`/
  `radar-saude-backend`).
- **CORS (#144):** o backend não liberava a origem do painel (browser); `SecurityConfig` +
  `CorsProperties` passaram a permitir as origens do painel por ambiente. Sem isso, nenhuma
  chamada do painel funcionava (achado na verificação E2E do login).
- **Layout da marca (#145):** Tailwind v4 com tokens da paleta "Clinical Sanctuary" em
  `@theme`, logo do sistema, fontes Manrope/Inter; login e shell interativos.
- **E7-01 login (#145):** enforce **ADMIN-only** (o painel só aceita `papel === ADMIN`,
  inverso do app), guard de rota, interceptor JWT, `TokenStorage`. Verificado E2E pelo PO.
- **E7-09 (parcial) shell (#147):** topbar + navegação lateral com rotas filhas sob o guard.
- **E7-02 listar (#147 + #150 + #151):** página com tabela, busca, paginação; passou a
  consumir o endpoint admin `GET /api/v1/admin/hospitais` (namespace ADMIN, #150) que lista
  inativos. Verificado E2E (TODOS 340 · INATIVOS 0 · sem token 401).
- **E7-03 (parcial) filtros (#148 + #151):** nome, tipo e status; falta região.

### Segurança de sessão (ADR-013)

O PO levantou (25/09) a visibilidade de senha/token no DevTools. Registrado que **não é
vazamento** (DevTools da própria máquina; TLS+HSTS na rede; nada logado — verificado), e
decidida a direção de endurecimento: **refresh token em cookie HttpOnly** + access token só
em memória, sequenciada e a detalhar deploy (mesmo domínio ou BFF/proxy).

### Verificação

- Frontend: **23 testes (Vitest) verdes**, `ng build` limpo, telas conferidas no preview.
- Backend (outras sessões): CORS e listagem admin cobertos por testes MockMvc/integração.
- Revisão do diff antes do merge, com os achados baixos tratados.

---

## M-024 — Feedback pós-saída: piso de 2 min, pedido em 1 min e deep-link da notificação

**Data:** 28/09/2026 · **PR:** #163

### Como apareceu

Relato do PO com quatro comportamentos do fluxo de feedback após check-in/checkout
(manual e por geolocalização, em estados anônimo e logado):

1. A pesquisa era enviada mesmo para quem ficou **menos de 2 min** na unidade.
2. A notificação demorava **~5 min** (percebido como 5–10 min), não os 1–5 previstos.
3. Após "Fechar tudo", tocar a notificação abria a **tela inicial** em vez do feedback.
4. Com o app aberto numa tela qualquer, tocar a notificação **não redirecionava**.

### Causa

1. `agendarFeedback` não olhava a duração da visita — RN-01/RN-07 (visita < 2 min não
   convida, mesmo corte da agregação do backend) não era aplicado no cliente.
2. O atraso usava `visitaId.length % 5`; como o ObjectId do Mongo tem sempre 24
   caracteres, `24 % 5` dava 4 para toda visita e travava o atraso no teto de 5 min.
3. `addNotificationResponseReceivedListener` não recebe a resposta que **inicia** o app
   do zero — ela chega por `getLastNotificationResponseAsync`, que não era lido.
4. O handler fazia `await agendarLembrete(...)` **antes** do `navigate`: uma falha no
   agendamento impedia a navegação.

### O que mudou

- **Piso de 2 min:** `agendarFeedback` recebe a duração e não agenda abaixo do piso;
  online vem da resposta do checkout (`duracaoMinutos`), offline é calculada da entrada
  (util `duracaoMinutosDesde`, arredondado para casar com o inteiro do backend). Vale
  para `HospitalDetalheScreen` (manual) e `GeofencingTaskService` (geofence).
- **Pedido em 1 min:** por decisão do PO (28/09/2026), o convite passou de 1–5 min para
  **1 min fixo** após a saída; o espalhamento por id foi removido (sem propósito com valor
  fixo, e a idempotência do reagendamento se mantém).
- **Cold start:** `App.js` trata `getLastNotificationResponseAsync` no mount e despacha a
  navegação no `onReady` do `NavigationContainer`.
- **Foreground:** a navegação passa a vir **antes** do lembrete, que vira efeito colateral
  tolerante a falha.
- Reidratação: `HomeScreen` passa a `entrada` ao `sincronizarVisitaAtiva`, para o checkout
  offline por geofence ter a duração após reinício do app.

### Verificação

- **420 testes (Jest) verdes**, com casos novos para cada correção; lint no teto (16
  warnings pré-existentes, 0 erros).
- Revisão do diff antes do PR, com os achados tratados (util compartilhado, wire da
  entrada, arredondamento) ou justificados.
- Ressalva: a confirmação do fix 4 em aparelho físico (toque com o app aberto) depende de
  dispositivo/emulador; os demais são cobertos por teste.

---

## M-025 — Edição de geofence no painel (E7-06) e o reconciliador que a desfaria

**Data:** 28/09/2026 · **PR:** #224

### Como apareceu

Ao desenhar a edição do raio do geofence na E7-06, a primeira ideia foi gerar o círculo
novo exatamente como o backend gera (32 lados). Lendo o `ReconciliacaoRaioGeofenceRunner`
(BUG-08), ficou claro que isso não sobreviveria: ele roda **a cada startup**
(`app.geofence.reconciliacao.enabled=true` em todos os ambientes) e regrava todo círculo
regular de 32 lados cujo raio difere do raio da categoria. No Cloud Run, startup = cold
start, então o raio escolhido pelo administrador voltaria sozinho ao padrão pouco depois
de salvo, sem erro nem log visível para quem editou.

### O que mudou

- O painel gera o círculo com **48 lados** (`LADOS_CIRCULO_ADMIN`): o reconciliador o trata
  como polígono próprio e o preserva, que é exatamente a regra já documentada nele
  ("contorno do administrador vale mais que o círculo da categoria").
- Sem mudar o raio, o polígono atual é reenviado intacto; um contorno desenhado à mão não é
  trocado por círculo só porque o nome foi editado.
- Quando o admin troca só a categoria de um hospital com o círculo padrão, a tela avisa que
  o raio passa a seguir o padrão da nova categoria no próximo startup (comportamento do
  reconciliador, agora explícito para quem edita).

### Achados do code-review aplicados no mesmo PR

- Raio medido fora da faixa 30–1000 m (contorno à mão) travava o formulário inteiro; a faixa
  passou a valer só para um raio **novo**. Causa extra: `[min]`/`[max]` no `<input
  type="number">` ativam os validadores de diretiva do Angular por conta própria.
- CNPJ gravado só com dígitos (importação CNES) reprovava a máscara e impedia salvar; agora
  é aceito e enviado mascarado.
- Resposta do PUT que chegasse após sair da tela (cold start de ~15 s) arrastava o usuário
  de volta ao detalhe; a assinatura passou a morrer com o componente.
- A prévia do mapa não se reenquadrava e cortava tiles dentro da animação de entrada; o
  setup do Leaflet (tiles OSM, z19, `ResizeObserver`) virou `criarMapaBase`, compartilhado
  com a página do mapa.

### Verificação

- 72 testes (Vitest) verdes e `ng build` limpo. Mutações conferidas: voltar para 32 lados,
  retirar o `takeUntilDestroyed` do PUT e reaplicar a faixa ao raio original fazem os
  testes correspondentes falharem.
- Pendente: verificação E2E com login ADMIN real contra o backend de dev.

---

## M-026 — Mapa do painel vazio após 15 min e divisões pouco legíveis

**Data:** 28/09/2026 · **PR:** #224

### Como apareceu

No E2E local do Épico 7, o PO abriu o mapa do painel e não viu nenhum hospital, nem
uma divisão clara entre as regiões. A aba de rede mostrou a causa dos hospitais sumidos:
`GET /api/v1/admin/hospitais` → **401**. O access token vive 15 min e o painel nunca o
renovava; passado esse tempo, o guard seguia deixando entrar (havia token guardado), toda
chamada voltava 401 em silêncio e as telas ficavam vazias (o dashboard mostrava "—").

### O que mudou

- **Sessão:** o `authInterceptor` trata o 401 da API renovando o par com
  `POST /api/v1/auth/refresh` (já existia no backend, com rotação) e repete a chamada uma
  vez. Chamadas que recebem 401 juntas compartilham uma única renovação: como o backend
  revoga o refresh anterior na rotação, um segundo `/refresh` com ele derrubaria a sessão
  recém-renovada. Se o refresh for recusado (401/403), a sessão é encerrada e o login abre
  com "Sua sessão expirou"; falha de rede ou 5xx (ex.: 503 do cold start) não desloga.
- **Mapa:** os estabelecimentos passam a ser coloridos por **categoria**, na mesma divisão
  das camadas de pontos da base `multiplas_camadas_saude_14` que gerou o seed (Hospitais,
  UPA, UBS, Policlínicas, CAPS, Centros especializados, Outras unidades), cada uma com
  toggle e contagem; inativos em cinza. As divisões abrem com a **Região Administrativa
  ligada**, cada área com preenchimento próprio, contorno mais forte e nome ao passar o
  mouse (fixo nas camadas de poucas áreas: Região e Macrorregião de Saúde). Os marcadores
  ganharam um pane acima das áreas: antes, uma camada ligada depois deles era desenhada
  por cima e tomava o clique.

### Verificação

- 100 testes (Vitest) verdes e `ng build` limpo. Seis mutações mortas: sem a renovação
  compartilhada, sem a exceção das rotas de auth (laço de refresh), sem o logout na recusa,
  com logout em 503, sem o fallback de categoria e com o toggle de categoria que não remove.
- Na tela (backend local contra o banco de dev): sessão vencida → `POST /auth/refresh` 200 →
  chamada repetida 200 e os 340 estabelecimentos no mapa; refresh inválido → login com o
  aviso de sessão expirada.
- Teste de regressão `sessao-vencida.spec.ts`, pedido pelo PO: sobe os providers reais do
  `appConfig` (não dublês) e cobre token vencido → refresh → chamada repetida, as 4 páginas do
  mapa vencendo juntas com um único refresh, refresh recusado, 503 no refresh e ausência de
  laço. Com o interceptor anterior (o código do bug) ou sem o interceptor no `appConfig`, os
  5 casos falham. Suíte: 105 testes verdes.
- A cobertura do `admin/` não foi medida: `@vitest/coverage-v8` não está instalado no painel.

---

## M-027 — Massa de dados de avaliações para o ambiente de desenvolvimento

**Data:** 29/09/2026 · **PR:** #224

### Como apareceu

Pedido do PO: testar avaliações de hospitais, a visualização das avaliações e o ranking
no ambiente de desenvolvimento. O banco de dev não tinha visitas nem avaliações
suficientes — todo hospital aparecia com "indicadores indisponíveis" (RN-15 exige 5
avaliações) e o ranking era só a lista em ordem alfabética.

### O que mudou

- Novo `MassaAvaliacoesRunner` (backend): 30 usuários de teste, ~890 visitas e ~850
  avaliações em 50 hospitais, com perfis de qualidade (excelente, bom, regular, ruim e
  poucas avaliações) para o ranking ter diferenças claras por nota e por tempo, e os
  demais hospitais sem avaliação. Os agregados são recalculados ao final da carga.
- Três travas contra homologação/produção: perfil Spring `dev`, flag
  `app.massa-avaliacoes.enabled` (padrão `false`) e nome do banco (precisa conter `dev` ou
  `test` e não conter `hom`/`prod`). Idempotente pelo prefixo `massa-dev-` nos `_id`; a
  cada boot recalcula os agregados, e a massa se regera sozinha com mais de 30 dias. Falha
  na carga não derruba a aplicação.
- `cd-backend-google.yml` liga o perfil `dev` e a flag só no serviço de dev.
- Como usar, senha dos usuários de teste e remoção:
  [`07-dados/Massa-Dados-Avaliacoes-Dev.md`](../07-dados/Massa-Dados-Avaliacoes-Dev.md).

### Verificação

- 26 testes unitários novos (gerador e runner): distribuição dos perfis, médias em ordem,
  regras do formulário (RN-10), vínculo avaliação → visita finalizada, janela de 90 dias,
  travas de banco, idempotência, validade de 30 dias, carga interrompida, `recriar`, senha
  aplicada e retirada depois da carga, e falha do banco sem derrubar a aplicação.
- Teste de integração com Mongo real (Testcontainers, roda no CI): ranking por nota e por
  tempo ordenado com hospitais sem indicadores no fim, login de usuário de teste com
  histórico de avaliações e segunda execução sem duplicar nada.

### Correção pós-merge (29/09/2026)

O primeiro deploy do dev com a massa (#171) falhou no smoke test: `/actuator/health`
respondeu 503 (`OUT_OF_SERVICE`) nas 6 tentativas. A carga era um `ApplicationRunner`, e o
readiness só fica pronto depois de todos eles; no Cloud Run a CPU fora de requisição é
mínima depois que a porta abre, então a carga (inserções + recálculo de 50 agregados no
Atlas) não terminava dentro da janela do smoke test. A carga passou a rodar em segundo
plano (`@Async` no `ApplicationReadyEvent`), fora do caminho de startup; teste de
regressão garante que ela não volte a ser `ApplicationRunner`.

---

## M-028 — Check-in e check-out automáticos com o app fechado

**Data:** 04/10/2026 · **PR:** #224

### Como apareceu

Teste de campo do PO no Hospital Regional de Ceilândia (03/10/2026), mais de duas horas
no hospital: a entrada na zona do hospital não foi registrada com o app fechado e só
aconteceu quando o app foi aberto. O check-out tinha a mesma dependência.

### Causas

1. **O APK não podia pedir localização em segundo plano.** O APK é gerado pelo Gradle a
   partir do `frontend/android/` versionado, sem `expo prebuild`. As permissões
   `ACCESS_BACKGROUND_LOCATION`, `FOREGROUND_SERVICE` e `FOREGROUND_SERVICE_LOCATION`
   estavam só no `app.json` e nunca chegaram ao `AndroidManifest.xml`. Sem elas, o
   Android nega o pedido da permissão "o tempo todo" na hora, e o geofencing nativo nem
   chegava a ser ligado.
2. **A tolerância de 2 min (RN-01) e de 5 min (RN-03) era um `setTimeout` em memória.** O
   SO acorda o app no evento da região, mas o iOS o suspende em segundos e o Android
   congela ou mata o processo bem antes dos 2 minutos. O timer só disparava quando o
   usuário abria o app.
3. **A visita ativa ficava só em memória.** Uma saída entregue a um processo novo não
   encontrava a visita e não fazia o checkout.

### O que mudou

- `AndroidManifest.xml` com as três permissões. No `app.json`, o plugin do
  `expo-location` passa a habilitar o modo de localização em segundo plano do iOS
  (`UIBackgroundModes: location`) e o serviço em primeiro plano do Android.
- Estado do geofencing (visita ativa e entradas/saídas aguardando a tolerância) salvo no
  AsyncStorage, com gravações em série. Só ids e instantes: nenhuma coordenada fica em
  disco.
- Durante a tolerância, o app liga atualizações de localização em segundo plano. No
  Android isso aparece como uma notificação fixa: "Confirmando sua chegada ou saída do
  hospital". O acompanhamento é desligado assim que nada está pendente; fora dessas
  janelas, quem vigia é o geofencing nativo, de baixo consumo. Cada leitura, cada evento
  e a abertura do app confirmam o que já venceu.
- Monitora os 19 hospitais mais próximos mais uma região de recálculo em volta do
  usuário (o iOS aceita no máximo 20 regiões). Quando o usuário sai dela, a lista é
  refeita em segundo plano.
- Antes de pedir a permissão "o tempo todo", o app explica para que ela serve
  (divulgação exigida pelo Google Play). Se o usuário recusar, o app não insiste por 3
  dias.
- Uma entrada sem sinal de GPS volta para a fila por até 30 min em vez de se perder. Uma
  saída antiga de um hospital não encerra a visita de outro. Um checkout que recebe 404
  ou 409 esquece a visita local. Um logout no meio de um check-in não regrava a visita.
- A Home só sincroniza a visita com o geofencing a partir de uma resposta do servidor:
  uma falha de rede não apaga mais a visita guardada.

### Verificação

- 29 testes novos no `GeofencingTaskService` (de 9 para 38), que agora tem 96% de cobertura de linhas.
  Os cenários de segundo plano simulam a morte do processo: os timers somem, o módulo é
  recarregado do zero e o tempo avança. Também foram adicionados testes da Home.
- Exige um **build nativo novo** (APK do CD ou dev build). O Expo Go não roda tarefas de
  localização em segundo plano. No aparelho, é preciso conceder a localização
  "Permitir o tempo todo".

---

## M-029 — Avaliação da visita pendente até 24h (sem depender da notificação)

**Data:** 04/10/2026 · **PR:** #224

### Como apareceu

Pedido do PO: o feedback deveria ficar pendente para o usuário que não conseguiu responder
na hora ou ficou com o celular descarregado.

### Causas

1. **A notificação era o único caminho até o formulário.** Quem dispensava ou não via a
   notificação não tinha onde avaliar dentro do app.
2. **Só existia uma pendência por vez.** Uma segunda visita no mesmo dia apagava a
   pendência da primeira.
3. **O lembrete único (E3-03) nunca chegava.** Ao gravar a pendência, o app cancelava o
   lembrete que tinha acabado de agendar. Além disso, ele só era agendado quando o usuário
   tocava no primeiro pedido, ou seja, quem não viu o pedido ficava sem lembrete.
4. **Celular descarregado dentro do hospital perdia a avaliação.** Sem sinal por 10 min, o
   backend encerra a visita como `GPS_INTERROMPIDO` (RN-06). O app nunca passava pelo
   checkout, então não agendava nada, e o `POST /feedbacks` só aceitava `FINALIZADA`.

### O que mudou

- **App:** cada visita encerrada vira uma pendência gravada no AsyncStorage (sobrevive ao
  app fechado e ao celular desligado) até ser respondida, dispensada ou completar 24h após
  a saída (RN-09). A pendência é gravada antes de qualquer chamada de notificação, então
  uma falha de permissão ou de agendamento não a apaga. A pendência antiga (chave única)
  é migrada.
- **Home:** card "Avaliação pendente" com o hospital, o prazo ("Responda até hoje às
  14:30"), o botão "Avaliar" e "Agora não". Some quando não há pendência.
- **Lembrete:** pedido (1 min) e lembrete único (+6h) agendados juntos na saída.
- **Servidor:** novo `GET /api/v1/contas/feedbacks/pendentes` (logado) com as visitas que
  ainda aceitam feedback. O app soma essas visitas à lista local, o que cobre o celular que
  apagou dentro do hospital e o app reinstalado, e agenda o lembrete delas se a notificação
  já estiver permitida.
- **Regra:** `POST /feedbacks` aceita visita `GPS_INTERROMPIDO` e recusa (404) a visita com
  a janela de 24h vencida. Antes, a visita seguia avaliável até a próxima passada do job
  `SEM_FEEDBACK`.
- **Privacidade:** logout e exclusão de conta apagam as pendências do aparelho, porque o
  hospital visitado é dado de saúde (LGPD, art. 11).

### Verificação

- Backend: 6 testes novos no `FeedbackServiceImplTest` e 1 no `ContaControllerTest`.
- Frontend: `FeedbackNotificationService.test.js` reescrito (24 testes), novo
  `FeedbacksPendentesCard.test.js` (12) e testes de logout no `LoginService`. Suíte: 479
  testes passando.
- O `code-review` do diff apontou 10 achados, e 9 foram corrigidos neste PR: corrida do
  logout com a sincronização, pendência perdida quando o agendamento falha, 404 da fila
  offline apagando a pendência, NPE com hospital sem nome, notificação de visita
  dispensada reabrindo o formulário, visita do servidor sem lembrete, nome genérico
  migrado, prazo calculado em três lugares e consulta ao servidor a cada foco. Ficou de
  fora só a duplicação da busca de nomes de hospital, que já existia no serviço de visitas.

---

## M-030 — Trava de contagem de testes e SonarQube Cloud na esteira

**Data:** 04/10/2026 · **PR:** #224

### Como apareceu

Pedido do PO: "a quantidade de testes não pode ser menor ou igual ao cenário de testes
anterior, e isso a esteira deve avaliar", e configurar o Sonar gratuito no mobile, no admin
e no backend.

### O que mudou

- **Trava de contagem de testes** (job `Trava de contagem de testes` do `ci.yml`, só em PR).
  Cada job de área conta os testes **executados** no relatório real da execução (XML JUnit
  no backend, `--json` do Jest no frontend, reporter `json` do Vitest no admin) e publica a
  contagem como artefato. O job da trava compara com a contagem do CI de push do commit da
  base contra o qual o PR rodou (o primeiro pai do merge commit do PR; se esse CI não
  estiver verde, o ancestral verde mais próximo, com aviso). Comparar com o "último CI
  verde" da branch, achado do `code-review`, misturaria código diferente num re-run.
  Regra:
  - área cujo código de produção o PR altera: a contagem precisa **subir**;
  - demais áreas: a contagem **não pode cair** (PR só de documentação ou de workflow não
    tem teste a acrescentar numa área que não tocou).
  - Teste ignorado (`@Disabled`, `it.skip`, `it.todo`) não conta: trocar um teste por um
    skip reprova.
  - "Código de produção" segue o recorte da cobertura de cada área: `backend/src/main/java`,
    `frontend/src` + `App.js` sem `__tests__`, `css` e `theme`, `admin/src/app` (`.ts` e
    `.html`, sem `.spec.ts`) + `admin/src/main.ts`.
  - Sem contagem na base (primeira execução, ou base sem CI verde há mais de 90 dias, a
    retenção do artefato), a trava só registra e avisa.
- **SonarQube Cloud** (plano gratuito; o repositório é público, então não há limite de
  linhas). Três projetos, um por área, analisados no próprio `ci.yml` depois dos testes:
  backend pelo plugin Gradle `org.sonarqube` com a cobertura do JaCoCo, frontend e admin
  pela `sonarqube-scan-action` com o `lcov`. O admin passa a medir cobertura
  (`@vitest/coverage-v8`; sem piso por enquanto, 92% de linhas na medição de hoje).
  A análise só roda quando o secret `SONAR_TOKEN` existe: até o PO configurar, o passo
  é pulado sem reprovar o CI. Passo a passo em `10-git-flow/MANUAL.md` §4.4.
- `checkout` com histórico completo nos três jobs: o Sonar usa o blame para separar o
  código novo do antigo.

### Verificação

- Regras da trava exercitadas localmente (área alterada com contagem igual reprova, sem
  alteração e contagem igual passa, queda reprova, base ausente passa com aviso).
- Contagem real: admin 105 testes no `vitest.json`; backend lida do XML JUnit.
- `./gradlew help --task sonar` resolve o plugin; o `ng test` com cobertura e reporter
  `json` gera `coverage/admin/lcov.info` e `test-results/vitest.json`.
- A análise do Sonar não pôde ser executada fora do CI (a sessão não alcança o
  sonarcloud.io): a primeira execução real acontece no CI depois de o secret existir.

---

## M-031 — Cobertura mínima de 90% no código novo e cobertura total que não cai

**Data:** 04/10/2026 · **PR:** #224

### Como apareceu

Pedido do PO: "os testes não devem ser aceitos como passed se o coverage estiver menos de
90%". Escolha do PO entre as opções apresentadas: **os dois** — 90% no código que o PR
altera e a cobertura total de cada área sem poder cair.

Exigir 90% no total já travaria todo PR de backend (78,8% hoje) e de mobile (83,6%) até
alguém escrever os testes que faltam no código antigo. Por isso o total funciona como
catraca: só sobe, até chegar à meta.

### O que mudou

- **90% no código novo** (passo "Cobertura do código novo (mínimo 90%)" em cada job de
  área do `ci.yml`, só em PR). O `diff-cover` cruza o relatório de cobertura da área
  (JaCoCo XML no backend, `lcov` no frontend e no admin) com as linhas alteradas pelo PR
  em relação à branch de destino e reprova abaixo de 90%. Área que o PR não altera passa
  sem medir.
- **Cobertura total que não cai** (job `Trava de contagem de testes`, agora "de contagem
  de testes e de cobertura"). O `contagem_testes.py contar` grava também a cobertura de
  linhas da área; o `comparar` reprova o PR que altera o código de produção da área e
  deixa a cobertura dela abaixo da base, com folga de 0,1 ponto. Área que o PR não altera
  só registra: achado do `code-review`, código dependente de tempo cobre uma linha a mais
  ou a menos entre execuções e reprovaria um PR de documentação. Na área que já passou de 90%, o piso é a própria meta:
  sem esse teto, código novo coberto a exatamente 90% baixaria um total de 95% e
  reprovaria um PR que cumpre a regra do código novo. Base sem cobertura registrada (CI
  anterior a esta mudança) só registra.
- O resumo do job mostra, por área, testes e cobertura da base e do PR.

### Verificação

- `diff-cover` exercitado localmente com o JaCoCo do backend (`--src-roots
  backend/src/main/java`) e com o `lcov` do frontend e do admin reescrito para caminhos
  relativos à raiz do repositório.
- Leitura da cobertura conferida nos três formatos (admin 92,33% no `lcov.info`).
- Na primeira execução real, a base ainda não tem cobertura registrada: a catraca do total
  só passa a valer depois do primeiro CI de push na `develop` com esta mudança.

---

## M-032 — Cliente HTTP único no app (Fase 0 da SDD de TanStack Query e Zustand)

**Data:** 05/10/2026 · **PR:** #183

### Como apareceu

A Auditoria Técnica v4.0 do app e a SDD de adoção de TanStack Query e Zustand
(`08-analise tecnica/`) puseram como pré-requisito unificar o cliente HTTP. Conferido
contra a `develop` em `08-analise tecnica/Conferencia-Auditoria-v4-e-SDD.md`:

1. **Cinco cópias do mesmo `request()`.** `HospitalService`, `VisitaService`,
   `FeedbackService` e `PerfilService` tinham cada um o seu, e o `HospitalService` lançava
   erro sem `status` nem `data`: um 404 era indistinguível de um 500 no domínio mais
   consultado do app.
2. **Exclusão de conta sem renovação do token (LGPD, F0-05).** `LoginService.excluirConta()`
   tinha a quinta cópia, sem o tratamento de 401: com o access token vencido (15 min), a
   exclusão falhava com "Sessão expirada" mesmo com refresh token válido.
3. **Ciclo de import.** Os serviços importavam o `LoginService` para o interceptor 401, e o
   `LoginService` importava o `GeofencingTaskService`, que importa `HospitalService` e
   `VisitaService`.

### O que mudou

- `frontend/src/core/api/apiClient.js`: `apiRequest` com `Authorization`, timeout e retry
  (`fetchComRetry`), renovação em 401 com a coordenação por geração de `config/sessao.js`,
  `signal` para cancelamento e `idempotente`. Erros fora de 2xx viram `ApiError
  { status, data, message }` (`core/api/apiError.js`).
- Os quatro serviços e a exclusão de conta passam a usar o cliente único. O download do
  PDF de exportação (binário) reaproveita a mesma renovação.
- O `apiClient` não importa o `LoginService`: o refresh e o logout são registrados por
  `core/api/sessaoApi.js`, carregado no `index.js` antes das tarefas de geofencing. O ciclo
  de import acabou.
- ADR-001 passa a "Implementado". A auditoria v4.0, a SDD e a conferência entram no
  repositório em `08-analise tecnica/`.

### Verificação

- `apiClient.test.js` (16 testes): contrato do `ApiError`, `signal`, `idempotente`,
  renovação, encerramento só quando o servidor rejeita o refresh, falha de rede
  classificada.
- `LoginService.test.js`: exclusão de conta com token vencido renova e conclui; com refresh
  rejeitado, encerra a sessão. `HospitalService.test.js`: erro da API com `status`.
- Suíte do app: 489 → 508 testes, todos passando. Linhas alteradas com 100% de cobertura
  (`diff-cover`). Lint sem aviso novo (16).

---

## M-033 — Sessão global e cache de queries no app (Fase 1 da SDD de TanStack Query e Zustand)

**Data:** 05/10/2026 · **PR:** #184

### Como apareceu

Auditoria Técnica v4.0, §4.2.2: o usuário logado era relido do AsyncStorage no foco de
cada tela. Quando o interceptor 401 encerrava a sessão, nenhuma tela era avisada: o
Perfil continuava mostrando a conta até o próximo foco. O Histórico refazia as duas
consultas a cada foco, sem cache.

### O que mudou

- **Sessão global** (`core/stores/sessaoStore.js`, Zustand): o `LoginService` grava o
  usuário a cada login, renovação, logout e exclusão de conta, e o app hidrata o store do
  `TokenStorage` ao abrir. Perfil e Histórico leem dali e reagem na hora, inclusive ao
  logout feito pelo interceptor 401. Sem persistência própria: o `TokenStorage` continua
  sendo a única cópia no aparelho (correção à §6.4 da SDD, que gravava o usuário uma
  segunda vez).
- **TanStack Query** (`core/query/`): `QueryClient` com cache de 2 min, sem retry próprio
  (o `apiClient` já repete com backoff; somar os dois chegaria a 9 requisições), ligado ao
  foco do app (`AppState`) e à conexão (`expo-network`). Fábrica central de chaves.
- **Logout limpa só o dado pessoal do cache** (`visitas` e `conta`); o catálogo público de
  hospitais fica.
- **Histórico** passa a usar `useQuery`, com a chave por usuário e recarga ao voltar à tela
  (só com sessão: o `refetch` do TanStack Query ignora o `enabled`).
- Perfil e Histórico esperam o app ler o usuário gravado antes de decidir que é anônimo,
  para não piscar o convite ao login para quem já está logado.
- ADR-004 (Context API) marcado como substituído.

### Verificação

- Testes novos: `sessaoStore` (7), `queryClient`/`queryKeys` (7), `setupQueryClient` (7),
  `useRecarregarNoFoco` (2), Perfil (5: conta da sessão, sem piscar o convite ao login
  antes de ler o usuário gravado, logout pelo interceptor, Sair, exclusão), Histórico (4:
  logout com a tela aberta, sem consultar a API antes de ler o usuário, erro e nova
  tentativa, erro sem mensagem), `LoginService` (sessão em dia no login, renovação e logout) e `signal` no
  histórico dos dois serviços.
- Suíte do app: 508 → 543 testes. Linhas alteradas com 98% de cobertura (`diff-cover`;
  das 3 linhas sem cobertura, 2 são o `onReady` do `App.js`, só reindentado). Lint sem aviso
  novo (16).

---

## M-034 — Heartbeat e geofencing seguem a visita ativa em qualquer tela (Fase 2 da SDD)

**Data:** 05/10/2026 · **PR:** #185

### Como apareceu

Auditoria Técnica v4.0, §4.2.2, confirmada no código: quem alimentava o heartbeat
(E2-09) e o `sincronizarVisitaAtiva` do geofencing era só a Home, e só quando a aba
Início ganhava foco. Sequência real do defeito: abrir o app, ir para Hospitais, fazer
check-in manual e seguir para o detalhe sem voltar ao Início. O heartbeat nunca
começava, e o geofencing não conhecia a visita para o checkout automático. No caminho
inverso, um checkout manual no detalhe deixava o heartbeat da visita encerrada rodando
até o próximo foco da Home.

### O que mudou

- **`VisitaAtivaSync`** (`screens/visitas/hooks/`), montado na raiz do `App.js`: observa
  a query compartilhada da visita ativa (`useVisitaAtiva`, chave por usuário, fresca por
  30 s) e liga ou desliga o heartbeat e o `sincronizarVisitaAtiva` em qualquer tela. O
  geofencing nativo também passa a ser iniciado ali.
- Mantém as regras que a Home já seguia: só sincroniza com resposta do servidor (o dado
  indefinido da abertura não apaga a visita guardada pelo geofencing), falha de rede não
  para o heartbeat, e erro real do servidor para o heartbeat sem apagar a visita guardada.
  Entrada e hospital continuam indo junto (a SDD repassava só o id).
- Check-in manual na lista, checkout manual no detalhe, check-in e checkout automáticos do
  geofencing com o app aberto e o envio da fila offline marcam a visita ativa como
  desatualizada (`invalidarVisitaAtiva`), e o observador segue a visita nova na hora. A volta do app ao primeiro plano também recarrega a visita
  (`refetchOnWindowFocus`).
- A Home volta a ser só apresentação.
- Fora do escopo: o polling de 60 s da visita ativa proposto na SDD (uma requisição por
  minuto por usuário, sem ganho para um heartbeat de 30 min).

### Verificação

- `VisitaAtivaSync.test.js` (8 testes), incluindo o cenário do defeito (check-in em outra
  aba liga o heartbeat) e o checkout manual parando o heartbeat. Os 4 testes de visita da
  Home migraram para lá; a Home ficou com 1 teste de apresentação. No
  `GeofencingTaskService.test.js`, check-in e checkout automáticos avisam o observador.
- Suíte do app: 543 → 549 testes. Linhas alteradas com 100% de cobertura (`diff-cover`).

---

## M-035 — Leituras de hospitais com TanStack Query (Fase 3 da SDD)

**Data:** 05/10/2026 · **PR:** #186 (entrou na `develop` pelo #191)

### Como apareceu

Auditoria Técnica v4.0 e SDD (§2, item 2): Hospitais, Ranking e Mapa controlavam a
paginação e as corridas entre respostas com refs manuais (`geracaoRef`,
`buscandoMaisRef`, `cargaEmAndamentoRef`), e o Detalhe buscava hospital e indicadores
em sequência, sem cache. Voltar a uma tela já vista refazia todas as chamadas.

### O que mudou

- **`screens/hospitais/hooks/useHospitais.js`**: `useHospitaisLista` e
  `useRankingHospitais` (`useInfiniteQuery`), `useHospital` e `useIndicadoresHospital`
  (`useQuery`) e `useHospitaisMapa`. Cada busca, filtro, ordem ou raio é uma chave
  própria: a resposta de um critério antigo é descartada pela biblioteca e a requisição
  é cancelada pelo `signal`, o que elimina as três refs.
- `HospitalService.listar`, `ranking`, `buscarPorId` e `buscarIndicadores` aceitam
  `signal`.
- **Hospitais:** a busca vai à consulta 400 ms depois da última tecla, normalizada e
  filtrada de novo no cliente, como antes. O destaque do check-in ativo usa a mesma
  chave do Detalhe, então abrir o detalhe desse hospital não repete a chamada.
- **Ranking e Hospitais:** `fetchNextPage` com `cancelRefetch: false`, para que dois
  `onEndReached` seguidos não peçam a mesma página duas vezes.
- **Detalhe:** hospital e indicadores em paralelo; se os indicadores dedicados falharem,
  continua valendo o fallback embutido. Uma atualização que falha com o hospital já na
  tela não troca a tela pelo erro.
- **Mapa:** o catálogo continua vindo em lotes de 100, agora pelas páginas da consulta.
  Uma falha no meio mantém os lotes já carregados, mostra o aviso e não repete sem fim.
  A posição do recorte por raio é fixada ao escolher o raio, como antes.
- Ficam para a Fase 4: a visita ativa que Hospitais e Detalhe ainda consultam por conta
  própria e as mutações de check-in, checkout e feedback.

### Verificação

- Os testes de corrida que protegiam as refs (refresh com página em voo, troca de
  filtro com página antiga chegando depois, dois `onEndReached` seguidos) continuam
  passando sem as refs. O de `onEndReached` pegou o `cancelRefetch` padrão.
- Novos: `useHospitais.test.js`, `signal` no `HospitalService`, refresh e rodapé do
  Ranking, erro e busca normalizada em Hospitais, atualização com falha no Detalhe e
  página do meio com falha no Mapa.
- Suíte do app: 549 → 564 testes. Linhas alteradas com 100% de cobertura (`diff-cover`).

---

## M-036 — Check-in, checkout e feedback com mutações (Fase 4 da SDD)

**Data:** 05/10/2026 · **PR:** #187 (entrou na `develop` pelo #191)

### Como apareceu

Depois da Fase 3, Hospitais e Detalhe ainda consultavam a visita ativa por conta própria
a cada foco (três consultas da mesma visita com o `VisitaAtivaSync`), guardavam cópias
locais dela e chamavam o `VisitaService` direto para check-in e checkout. O envio do
feedback também não avisava o cache, e o histórico da conta podia mostrar a lista sem a
avaliação recém-enviada.

### O que mudou

- **`useCheckinManual` e `useCheckoutManual`** (`screens/visitas/hooks/useMutacoesVisita.js`):
  ao confirmar, gravam a visita só na chave da visita ativa do usuário e pedem a
  confirmação ao servidor. Nada é escrito em `visitas.all` (defeito 5 da conferência).
  O `VisitaAtivaSync` reage na hora: liga ou desliga o heartbeat e avisa o geofencing.
- **`useVisitaAtivaDaTela`**: Hospitais e Detalhe leem a mesma query do observador
  global, recarregada ao voltar para a tela. Mantém as regras de antes: sem conexão
  fica a última visita conhecida, erro real do servidor mostra "sem visita", e um
  check-in ou checkout guardado na fila offline vale na tela até a próxima resposta do
  servidor. Esse estado otimista fica na tela, fora do cache, para o observador não
  parar o heartbeat por causa de uma visita sem id.
- **`useEnviarFeedback`**: POST na criação e PUT na edição. Depois de gravar, o
  histórico da conta é marcado como desatualizado.
- Não entrou: a troca de `FlatList` por `FlashList` citada na SDD. É uma dependência
  nova de renderização de lista, sem relação com o estado do app, que pede validação de
  desempenho no aparelho; fica para um PR próprio.

### Verificação

- `useMutacoesVisita.test.js` (6 testes): chave certa no check-in sem tocar outra query
  do domínio, checkout, falha sem efeito no cache, estado otimista até a próxima
  resposta, nada antes de ler a sessão e o feedback com POST/PUT.
- Detalhe: voltar à tela sem conexão depois de um checkout enfileirado não traz o
  cronômetro de volta.
- Testes de tela ajustados ao servidor real: depois do check-in ou checkout, a próxima
  consulta da visita ativa responde com o estado novo.
- Suíte do app: 564 → 570 testes. Linhas alteradas com 100% de cobertura (`diff-cover`).

---

## M-037 — Visitas longas deixam de cair como GPS_INTERROMPIDO entre dois heartbeats

**Data:** 05/10/2026 · **PR:** #188

### Como apareceu

Conferência da Auditoria Técnica v4.0 (`08-analise tecnica/Conferencia-Auditoria-v4-e-SDD.md`,
§2): o `VisitaGpsInterrompidoJob` encerrava como `GPS_INTERROMPIDO` toda visita sem sinal
há mais de 10 min (RN-06), mas o app só manda heartbeat a cada 30 min (RN-23), e só com
o app aberto. Toda visita que passava de 10 a 25 min sem checkout de geofence era
encerrada com `saida` no check-in e duração de poucos minutos, distorcendo o tempo
mediano (RN-15). As duas regras se contradiziam no Documento Negocial.

### Decisão do PO (05/10/2026)

"As duas": janela de 45 min agora, e o app mandando sinal em segundo plano num PR
separado.

### O que mudou

- `VisitaServiceImpl.LIMITE_GPS_INTERROMPIDO`: 10 → 45 min. Cobre um heartbeat perdido
  e o ciclo de 15 min do job. O último sinal continua sendo o mais recente entre
  heartbeat e posição, e a saída continua sendo esse último sinal.
- RN-06 (Documento Negocial v2.1) e E2-05 (Backlog v2.2) atualizadas.

### Verificação

- `VisitaServiceImplTest`: visita 31 min sem sinal (entre dois heartbeats) continua
  ativa, e o corte consultado no Mongo é agora menos 45 min. Os dois testes que usavam
  15 min sem sinal passaram para 50 min.

---

## M-038 — Sinal da visita com o app fechado

**Data:** 05/10/2026 · **PR:** #189

### Como apareceu

Na conferência da Auditoria v4 apareceu que o heartbeat do app (`HeartbeatService`) só
roda com o app aberto, a cada 30 min, enquanto o `VisitaGpsInterrompidoJob` encerrava a
visita como `GPS_INTERROMPIDO` após 10 min sem posição. Com o app fechado nada chegava, e
quem continuava no hospital tinha a visita cortada. Escolha do PO: **as duas** correções,
em PRs separados. A janela de 45 min no backend é a primeira (M-037); esta é a segunda.

### O que mudou

- Com visita aberta e nenhuma entrada ou saída pendente, a tarefa de acompanhamento do
  `GeofencingTaskService` continua ligada num **modo de visita**: leitura a cada 5 min (a
  economia de bateria vem do intervalo) e notificação fixa "Visita em andamento". A cada leitura,
  se o último sinal tem 9 min ou mais, manda `POST /visitas/{id}/heartbeat` com a posição
  da própria leitura. Na prática, um sinal a cada ~10 min.
- Entrada ou saída pendente continua no modo de 30 s, que tem prioridade. A troca de modo
  chama `startLocationUpdatesAsync` de novo com a tarefa ligada, o que só troca as opções:
  desligar e religar deixaria um intervalo sem serviço em primeiro plano, e o Android 12+
  recusa iniciar outro com o app em segundo plano. O modo ligado fica salvo no estado.
- A vez do sinal é reservada no estado antes do envio, para leituras simultâneas não
  duplicarem o heartbeat. Falha de rede desfaz a reserva (a próxima leitura tenta de
  novo); 404 ou 409 esquecem a visita e desligam o acompanhamento.
- RN-23 e o heartbeat na especificação da API passam a descrever os dois intervalos.

### Verificação

- 13 testes novos em `GeofencingTaskService.test.js` (modo de visita, intervalo, leitura
  em processo novo, corrida, falha de rede, visita fechada, troca de modo, estado antigo).
- Pendente em campo: APK novo com "Permitir o tempo todo", visita de mais de 45 min com o
  app fechado, conferir no painel que a visita segue `EM_ATENDIMENTO` e que a notificação
  fixa some no checkout.

---

## M-039 — CI e Sonar também em PR empilhado

**Data:** 05/10/2026 · **PR:** #190

### Como apareceu

Observação do PO: "aparentemente o sonar não rodou em todas as branches". Os PRs da SDD
de TanStack Query e Zustand estão empilhados (cada um com base na branch do anterior), e
o `ci.yml` só disparava em PR para `develop` ou `master`. Só o primeiro da pilha tinha CI
e Sonar; os outros só seriam medidos depois de reapontados para a `develop`.

### O que mudou

- `pull_request` do `ci.yml` passa a aceitar também bases `feature/**` e `bugfix/**`.
- Nesses PRs, o `diff-cover` mede só as linhas do próprio PR (compara com a branch de
  base). A trava de contagem e de cobertura total compara com o ancestral verde mais
  próximo da base, que é um commit da `develop`, porque branch de trabalho não tem CI de
  push. Na prática a régua é a da `develop`, e os testes das fases anteriores da pilha
  contam a favor.

### Verificação

- Gatilho conferido com o YAML carregado (`develop`, `master`, `feature/**`, `bugfix/**`).
- A primeira execução real acontece nos PRs empilhados ao serem atualizados depois do
  merge deste.

---

## M-040 — Pacote `agregado` do backend passa a se chamar `indicador`

**Data:** 08/10/2026 · **PR:** #194

### Como apareceu

Pergunta do PO: "na arquitetura do backend há um nome que me deixa confuso, Agregado, o
que seria agregado dentro do sistema?". O pacote calcula e guarda o resumo público de cada
hospital (nota média, número de avaliações, tempo mediano). "Agregado" vinha de agregação
no sentido de banco de dados, mas em DDD a palavra quer dizer outra coisa (*aggregate*, um
grupo de entidades com uma raiz), e o endpoint e os DTOs já falavam em indicadores.

### O que mudou

- Pacote `br.com.saude_monitor.api.agregado` passa a `br.com.saude_monitor.api.indicador`
  (código e testes).
- Classes: `AgregadoService` → `IndicadorService`, `AgregadoServiceImpl` →
  `IndicadorServiceImpl`, `AgregadoHospitalJob` → `IndicadorHospitalJob`,
  `AgregadoHospitalRepository` → `IndicadorHospitalRepository`, `AgregadoHospitalDocument`
  → `IndicadorHospitalDocument`; teste `FeedbackEAgregacaoIntegracaoTest` →
  `FeedbackEIndicadorIntegracaoTest`. Campos e comentários que chamavam o resumo de
  "agregado" seguem o novo nome.
- **Sem mudança de comportamento nem de contrato:** endpoints, JSON e a coleção
  `agregados_hospitais` no MongoDB continuam iguais. Renomear a coleção exigiria migrar os
  dados de cada ambiente sem ganho para quem lê o código.
- Documentos vivos atualizados (Árvore Tecnológica v2.1, Especificação da API v2.4, Features
  MVP v2.3, ADRs, De-Para, auditorias e planos que citavam as classes). Os arquivos de
  `_historico/` ficam como estavam.

### Verificação

- Backend compilado e testes rodados com o JDK 25: 332 testes, todos os unitários
  verdes (os 32 do pacote `indicador` inclusive). Os 13 que precisam de Docker
  (Testcontainers) só rodam no CI.
- A trava de cobertura do CI (90% nas linhas alteradas) apontou quatro linhas renomeadas
  sem teste, todas em caminhos de falha: o detalhe de um hospital com seus indicadores e o
  recálculo que falha no ouvinte do feedback, no job em lote e na exclusão de conta. Cinco
  testes novos cobrem esses caminhos (a falha num hospital não interrompe os outros nem a
  exclusão de conta).

---

## M-041 — Exclusão de conta passa a apagar aparelho, GPS e comentário

**Data:** 14/10/2026 · **PR:** #224

### Como apareceu

Análise de prontidão para a Play Store (14/10/2026): para publicar, a política de
privacidade precisa dizer o que acontece com os dados quando a pessoa exclui a conta. A
exclusão zerava o `usuarioId` das visitas e dos feedbacks e chamava o resultado de
"anonimizado", mas ficavam o `dispositivoId` (que liga as visitas do mesmo aparelho entre
si), os pontos de GPS de cada visita e o comentário livre do feedback, que pode trazer nome,
telefone ou o caso da pessoa. Com isso a afirmação "anonimizado" não se sustentava.

### O que mudou

- `UserServiceImpl.excluirConta`: nas visitas do usuário, além de zerar o `usuarioId`,
  remove `dispositivoId` e `pontosAmostrais`; nos feedbacks, remove `comentario`.
- Fica o que os indicadores usam: hospital, entrada, saída e duração da visita; notas e
  respostas fechadas do feedback. Os indicadores públicos não mudam.
- Visita ainda aberta no momento da exclusão perde o vínculo com o aparelho e é encerrada
  pelo job de GPS interrompido (RN-06), como qualquer visita sem sinal.

### Verificação

- Dois testes novos em `UserServiceImplTest` leem o `$set` e o `$unset` enviados ao
  MongoDB: as visitas perdem `dispositivoId` e `pontosAmostrais` e mantêm duração e
  hospital; os feedbacks perdem o comentário e mantêm a nota.

---

## M-042 — Site público com política de privacidade, termos e exclusão de conta

**Data:** 14/10/2026 · **PR:** #224

### Como apareceu

Análise de prontidão para a Play Store (14/10/2026), bloqueadores B3 e B4: a Play exige
uma política de privacidade num endereço público e um link web onde a pessoa pede a
exclusão da conta sem precisar do app. A política existia só dentro do app, com base legal
incompleta (art. 7º, I, quando localização em hospital é dado sensível de saúde, art. 11),
sem identificar o controlador nem dar um contato; os Termos de Uso não existiam.

### O que mudou

- Pasta nova `site/` com páginas estáticas para `https://saudemonitor.dev` (domínio do PO
  no Cloudflare): `/privacidade`, `/termos`, `/exclusao-de-conta` e uma página inicial.
  HTML puro, sem JavaScript nem cookies, com cabeçalhos de segurança em `_headers`.
- Política v1.0: controlador e contato (`privacidade@saudemonitor.dev`), tabela de dados
  com finalidade e momento da coleta (inclusive localização com o app fechado), dado de
  saúde com consentimento específico (art. 11, I), operadores (Google Cloud, MongoDB
  Atlas, Resend, provedor de mapas), retenção e o que a exclusão apaga (M-041), direitos
  do art. 18 e prazo de 15 dias.
- Termos v1.0: aviso de que não é serviço de saúde (SAMU 192), natureza estimada dos
  números, regras de uso dos comentários e foro do domicílio do usuário.
- `site/wrangler.jsonc` publica como Worker de arquivos estáticos com domínio próprio;
  passo a passo em `site/README.md`.

### Verificação

- `wrangler deploy --dry-run` lê os arquivos de `public/` sem erro.
- Os fatos da política foram conferidos no código: campos de `UserDocument`,
  `VisitaDocument` e `FeedbackDocument`, intervalos do `GeofencingTaskService` e o que
  `UserServiceImpl.excluirConta` apaga.

### Pendente com o PO

- Publicar (`npx wrangler deploy` em `site/`) e criar o encaminhamento de
  `privacidade@saudemonitor.dev` no Email Routing do Cloudflare.
- Revisão jurídica do texto, se quiser, antes do lançamento público.

---

## M-043 — Textos legais do app alinhados à política publicada

**Data:** 14/10/2026 · **PR:** #224

### Como apareceu

Análise de prontidão para a Play Store (14/10/2026), bloqueador B3. Dentro do app:

- a tela de privacidade citava só o art. 7º, I, sem tratar localização em hospital como
  dado sensível, e não dizia quem é o controlador nem como falar com ele;
- no cadastro, os links "Termos de Uso" e "Política de Privacidade" abriam a mesma tela, e
  não existiam Termos;
- o rodapé "Termos" do login e do cadastro não era clicável;
- o aceite falava em "Clinical Sanctuary", nome do Design System, e não em "Radar Saúde";
- os selos prometiam "Criptografia ponta a ponta", que o app não tem (a conexão é HTTPS),
  e "Dados anônimos e agregados", quando a conta guarda nome e e-mail. A Play recusa app
  com afirmação enganosa sobre dados.

### O que mudou

- `config/linksLegais.js` concentra os endereços publicados (M-042), a versão dos termos
  (antes repetida em `PerfilService` e no cadastro) e `abrirLinkLegal`, que abre o link
  no navegador sem quebrar a tela quando não há navegador.
- `PrivacidadeScreen`: resumo novo com controlador, contato, dado de saúde (art. 11, I),
  o que é público e o que a exclusão apaga (M-041), mais links para a Política completa e
  os Termos.
- Cadastro: "Termos de Uso" e "Política de Privacidade" abrem as páginas publicadas; o
  aceite cita o Radar Saúde.
- Login e cadastro: rodapé "Termos" vira link; os selos passam a "Conexão criptografada"
  e "Estatísticas sem identificar você"; os cabeçalhos de login, confirmação de e-mail e
  "esqueci a senha" mostram "Radar Saúde".
- O aviso de LGPD, os selos e o rodapé, que eram o mesmo bloco copiado no login e no
  cadastro, viram o componente `CSRodapeLegal` (com `CSAvisoLgpd`). O aviso dizia "Suas
  avaliações são anônimas"; passa a dizer que a nota e o tempo de cada hospital são
  calculados sem mostrar quem respondeu.

### Verificação

- 3 testes novos de `linksLegais`, 5 da `PrivacidadeScreen` (a tela não tinha teste), 4 do
  `CSRodapeLegal`, 5 no cadastro (os links, o rodapé e a versão aceita) e 1 no login
  (rodapé). Suíte completa do app verde: 55 suítes, 607 testes; 100% das linhas novas
  cobertas.
- A primeira versão deste PR reprovou no SonarQube Cloud por duplicação em código novo
  (3,3%, limite 3%), justamente por causa do bloco copiado; o componente resolve.

---

## M-044 — Aviso de localização em segundo plano no formato da Play Store

**Data:** 14/10/2026 · **PR:** #224

### Como apareceu

Análise de prontidão para a Play Store (14/10/2026), bloqueador B5. A política de
localização em segundo plano do Google Play exige, antes do pedido de "Permitir o tempo
todo", uma divulgação no app que diga que dado é coletado, para qual recurso e que a coleta
acontece **mesmo com o app fechado ou fora de uso**. O aviso existente dizia "sem você
abrir o app", formulação que o Google costuma recusar na revisão. Além disso, a notificação
fixa durante a visita dizia "Avisaremos o hospital que você continua lá", mas nada é
enviado ao hospital: o sinal vai só para o backend do Radar Saúde.

### O que mudou

- `GeofencingTaskService.textoDivulgacaoLocalizacao(plataforma)`: texto novo que diz
  coleta, finalidade, "mesmo quando o app está fechado ou não está em uso", que a
  localização só é enviada perto de hospitais e não é usada para publicidade, e qual opção
  escolher no Android ou no iOS. O fluxo continua o mesmo: aviso com "Agora não" e
  "Continuar", e só depois o pedido do sistema.
- Notificação da visita: "Visita em andamento. Registrando que você continua no hospital."

### Verificação

- 3 testes novos no `GeofencingTaskService.test.js` (texto do Android, do iOS e da
  notificação); o teste do aviso antes do pedido passa a exigir a frase da política.
  Suíte do serviço: 56 testes verdes.

---

## M-045 — Manifesto de release sem sobreposição de tela e sem HTTP aberto

**Data:** 14/10/2026 · **PR:** #224

### Como apareceu

Análise de prontidão para a Play Store (14/10/2026), itens A4 e A5. O
`AndroidManifest.xml` principal, que vale também para o APK/AAB de release:

- declarava `SYSTEM_ALERT_WINDOW` (desenhar sobre outros apps), que só o menu de
  desenvolvimento do React Native usa e que o manifesto de `debug` já declara. Permissão
  sensível sem uso no app é motivo comum de questionamento na revisão da Play;
- apontava para um `network_security_config.xml` que liberava HTTP sem criptografia para
  dois IPs da rede local do PC de desenvolvimento (`192.168.100.11` e `.20`), além de
  emulador e localhost. Nenhum ambiente usa mais esses endereços: dev, homologação e
  produção falam com o Cloud Run em HTTPS.

### O que mudou

- `SYSTEM_ALERT_WINDOW` sai do manifesto principal (continua nos manifestos de `debug` e
  `debugOptimized`).
- O `network_security_config.xml` e o atributo `android:networkSecurityConfig` são
  removidos. O release passa a recusar HTTP em qualquer endereço, que é o padrão do
  Android desde a API 28. Os builds de `debug` continuam com `usesCleartextTraffic=true`
  nos próprios manifestos, para o Metro e um backend local.

### Verificação

- Build nativo do APK pelo `cd-mobile-apk.yml` disparado nesta branch (o CI de PR só
  exporta a versão web).
- Consequência aceita: um APK de **release** gerado localmente não fala mais com um
  backend em `http://` na rede local; para isso, use o build de `debug`.

---

## M-046 — AAB de produção para a Play Store

**Data:** 14/10/2026 · **PR:** #224

### Como apareceu

Análise de prontidão para a Play Store (14/10/2026), bloqueador B2: a Play Store só aceita
AAB (Android App Bundle) para app novo, e o pipeline só gerava APK. Além disso, o push em
`release/**` publicava apenas o backend; não existia build do app de produção. Ao revisar
o fluxo apareceu um terceiro problema: o `release.yml` cria a branch `release/X.Y.Z` com o
`GITHUB_TOKEN`, e push feito com esse token não dispara outros workflows (regra do GitHub
contra recursão). O deploy de produção do backend, que depende desse push, nunca rodaria.
Até aqui nenhuma `release/` tinha sido criada, então o defeito não tinha aparecido.

### O que mudou

- `cd-mobile-apk.yml`: entrada `formato` (`apk` ou `aab`, padrão `apk`), também no disparo
  manual. Com `aab`, roda
  `bundleRelease` e publica o `.aab`; só aceita a variante release. A chave de release
  passa a assinar também builds de `release/*`.
- `cd-producao.yml` (novo): no push ou disparo de `release/X.Y.Z`, calcula o versionCode
  (`X*1000000 + Y*10000 + Z*100`), gera o AAB do pacote de produção apontando para a URL
  determinística do Cloud Run de produção e cria a GitHub Release `vX.Y.Z` com o AAB.
- `release.yml`: depois de criar a branch, dispara por `workflow_dispatch` o
  `cd-backend-google.yml` e o `cd-producao.yml` nela.
- `MANUAL.md` §3.4 e §4.1 e `deploy/android/README.md` (Play App Signing com a chave de
  release como chave de upload).

### Verificação

- `actionlint` nos workflows alterados: só o aviso que já existia sobre o secret opcional
  `ANDROID_KEYSTORE_BASE64`.
- Disparo manual do `cd-mobile-apk.yml` nesta branch com `formato: aab` para exercitar o
  `bundleRelease` (assinado com a chave de debug, porque a branch não é integrada).

---

## M-047 — Visita e feedback anônimos só para o aparelho dono (SEG-02)

**Data:** 18/10/2026 · **PR:** #224 · **Épico 9**

### Como apareceu

Análise de Escalabilidade, Segurança e Custo para o DF v1.0, gap SEG-02 (Alto), achado por
leitura de código: o dono só era conferido quando a visita tinha `usuarioId`. Para visita
anônima, quem tivesse o id fazia checkout e heartbeat, e o feedback era aceito para qualquer
visita encerrada, inclusive a de usuário logado. Os ids são `ObjectId` (carimbo de tempo e
contador), então o id de uma visita própria leva aos vizinhos. Com isso dava para encerrar a
visita de outra pessoa ou avaliá-la primeiro e bloquear a avaliação legítima (RN-12 aceita uma
só). O pentest de 23/09/2026 cobriu só o BOLA de usuário logado.

### O que mudou

- Backend: `VisitaDono` concentra a regra. Visita logada pertence ao `usuarioId`; visita
  anônima pertence ao `dispositivoId` do check-in (comparado em tempo constante). Checkout,
  heartbeat e `POST /feedbacks` recebem `dispositivoId` no corpo e respondem 403 a quem não é
  dono. No feedback a recusa vem antes da checagem de duplicidade.
- No feedback, a conferência de dono vem logo depois de achar a visita, antes das regras de
  status, janela e duplicidade: um estranho recebe o mesmo 403 para visita em andamento,
  encerrada ou já avaliada.
- Estar logado não dá posse de visita anônima alheia (antes, qualquer usuário logado podia
  sinalizar internação numa visita anônima). A sinalização de internação também aceita o
  `dispositivoId`, para quem começou a visita anônima e fez login depois.
- App: checkout, heartbeat e feedback mandam o `dispositivoId` sempre, também com login (para
  quem entrou na conta no meio de uma visita anônima). Checkout guardado na fila offline antes
  desta versão ganha o `dispositivoId` no reenvio. Se o armazenamento do aparelho falhar ao
  ler o id, o pedido sai sem ele, em vez de perder o checkout e a fila offline.
- `DispositivoId.obter()` compartilha a leitura em andamento: duas chamadas na primeira
  execução geravam ids diferentes, e o checkout podia levar um id diferente do check-in.
- Das opções do relatório, ficou a B (dono pelo usuário ou pelo aparelho). A A (token secreto
  devolvido no check-in) não foi feita: o `dispositivoId` já é um UUID v4 aleatório que a API
  nunca devolve, então cumpre o mesmo papel sem guardar mais um segredo no aparelho e na fila.

### Efeito para quem usa

APK antigo que faz visita anônima recebe 403 no checkout, no heartbeat e no feedback. Não há
produção; a homologação precisa do APK novo.

Efeito aceito: quem fez check-in logado e perdeu a sessão antes de avaliar recebe 403 ao
avaliar sem login (antes a avaliação entrava como anônima). Era exatamente esse caminho que
deixava avaliar a visita de outra pessoa. A visita logada não guarda o aparelho, de propósito,
para não ligar o `dispositivoId` à conta.

### Verificação

- Backend: 388 testes (integração com Mongo real incluída), 0 falhas; `VisitaAnonimaDonoIntegracaoTest`
  cobre heartbeat, checkout e feedback por intruso sem e com outro aparelho, e confirma que a
  tentativa não consome a avaliação do dono. Cobertura das linhas alteradas: 100%.
- App: 55 suítes, 616 testes; cobertura das linhas alteradas: 100%.

---

## M-048 — Pontos de GPS apagados ao encerrar a visita e vínculo pessoal só por 90 dias (DAD-01, ARQ-04)

**Data:** 18/10/2026 · **PR:** #224 · **Épico 9**

### Como apareceu

Análise de Escalabilidade, Segurança e Custo para o DF v1.0. **DAD-01 (Alto):** os pontos de
GPS da visita (`pontosAmostrais`) não tinham prazo nem expurgo, e a visita ficava ligada para
sempre à conta e ao aparelho. Estar numa unidade de saúde em data e hora conhecidas é dado
sensível (art. 11 da LGPD), e o Documento Negocial v2.1 §11 promete "dados de localização
agregados sem vínculo pessoal após 90 dias". **ARQ-04 (Médio):** o heartbeat lia a visita,
acrescentava um ponto e fazia `save()` do documento inteiro: a lista crescia sem limite (~144
pontos em 24 h, todos regravados a cada heartbeat) e o `save()` podia desfazer um encerramento
feito pelo job no meio do caminho, o mesmo padrão do M-007.

### O que mudou

- Premissa P9 da análise (sem resposta do PO, vale a sugestão): apagar os pontos ao encerrar
  e desvincular a identidade após 90 dias.
- Checkout, expiração (24 h) e GPS interrompido apagam `pontosAmostrais`. Ficam hospital,
  entrada, saída, duração e status. Nada no sistema lia os pontos depois do encerramento.
- Heartbeat, checkout e sinalização de internação viram update atômico condicionado à visita
  ainda estar ativa (`findAndModify`). O heartbeat leva também o filtro de dono no próprio
  update (um acesso ao banco por chamada; a visita só é lida para responder 404/403/409 quando
  nada foi atualizado) e usa `$push` com `$slice`, guardando só os 50 pontos mais recentes. Se a
  visita foi encerrada entre a leitura e a escrita, a resposta é 409, como para visita já
  encerrada.
- O job de feedback sem resposta passa a mudar só o status (`updateMulti` condicionado a
  `FINALIZADA`), em vez de regravar as visitas lidas, o que podia devolver dados apagados pela
  retenção no meio do caminho.
- Jobs: a marcação de SUSPEITA é um `updateMulti` com a condição de tempo no próprio update. A
  expiração e o GPS interrompido encerram cada visita só se `ultimoHeartbeat` não mudou desde a
  leitura, então um heartbeat que chegue no meio mantém a visita aberta.
- `RetencaoDadosPessoaisJob` (todo dia às 3h30, horário de Brasília), em três etapas isoladas
  (a falha de uma não impede as outras): apaga os pontos que tenham sobrado em visitas já
  encerradas, inclusive as encerradas antes desta versão; visitas com entrada há mais de 90 dias
  perdem `usuarioId`, `dispositivoId` e pontos; feedbacks criados há mais de 90 dias perdem
  `usuarioId` e o comentário e ficam `anonimizado`, como na exclusão de conta (M-041). Tudo é
  idempotente, então rodar em duas instâncias não muda o resultado. `entrada` ganha índice
  próprio para o filtro do job.
- Política de privacidade (`site/`, versão 1.1): §7 diz que as posições são apagadas ao fim da
  visita e que o vínculo com a conta e o aparelho dura 90 dias.

### Efeito para quem usa

O histórico de visitas e de avaliações do app passa a mostrar só os últimos 90 dias. Os
indicadores públicos não mudam.

### Verificação

- Backend: 401 testes, com integração em Mongo real (`VisitaRetencaoGpsIntegracaoTest`:
  heartbeat acrescenta ponto, checkout apaga a trilha, visita de 91 dias perde conta e aparelho
  e a recente não). Cobertura das linhas alteradas: 100%.

---

## M-049 — Só avaliação com prova de presença conta no indicador público (SEG-01, parte de código)

**Data:** 18/10/2026 · **PR:** #224 · **Épico 9**

### Como apareceu

Análise de Escalabilidade, Segurança e Custo para o DF v1.0, **SEG-01 (Crítico)**: o check-in
`MANUAL` aceitava qualquer `dispositivoId` sem conferir posição, e o `ocorridoEm` retroativo de
até 24 h valia no check-in. Com check-in retroativo, checkout e feedback, três chamadas HTTP
viravam uma avaliação com qualquer duração, e o mínimo de 5 avaliações para publicar a nota caía
em segundos. É o ataque mais provável contra um produto de transparência pública.

### O que mudou

- Premissa P10 da análise (sem resposta do PO, vale a sugestão): a avaliação anônima continua
  possível (RN-20), mas só conta no indicador público com prova de presença. Esta entrega é a
  solução B da análise; a atestação do aparelho (A) depende do console da Play Store e a
  quarentena de rajadas (C) vem depois.
- A visita grava `presencaComprovada` no check-in. É `true` quando a posição enviada está dentro
  do geofence do hospital (o `GEOFENCE` já validava; o `MANUAL` com posição passa por um
  `$geoIntersects` no próprio hospital) e o check-in chegou até 45 min depois da entrada
  informada, a mesma janela do GPS interrompido (RN-06). O check-in `MANUAL` continua aceito de
  qualquer lugar.
- O indicador (`IndicadorServiceImpl.recalcular`) conta nota e tempo só das visitas com prova de
  presença, e dos feedbacks delas (as visitas são lidas em lote). Visitas anteriores à regra não
  têm a marcação: para elas vale a origem `GEOFENCE` com até 45 min entre a entrada e o
  recebimento, o que os campos guardados permitem conferir.
- O app manda a posição do aparelho no check-in manual quando a permissão de localização já
  existe (última leitura de até 2 min, ou leitura ao vivo com limite de 5 s). Nunca pede
  permissão nesse caminho.
- A massa de avaliações do dev é marcada como comprovada, para o indicador do dev não mudar.

### Efeito para quem usa

A nota e o tempo publicados passam a contar só visitas com prova de presença. Quem faz check-in
manual longe do hospital, sem permissão de localização, ou com o check-in chegando mais de
45 min depois (fila offline longa) continua com a visita e a avaliação registradas, mas elas não
entram no indicador. Nos ambientes de dev e homologação, avaliações feitas por check-in manual
de teste deixam de contar.

### Limites conhecidos

- A posição vem do aparelho e pode ser falsificada por quem escreve um script; a atestação do
  aparelho é o que fecha isso.
- A prova é só no check-in; heartbeats com posição fora do hospital ainda não retiram a prova.

### Verificação

- Backend: 420 testes, com integração em Mongo real (`FeedbackEIndicadorIntegracaoTest`: o
  feedback de check-in manual de dentro do hospital entra no indicador; o de check-in anônimo
  sem posição é aceito e fica fora). Cobertura das linhas alteradas: 100%.
- App: testes da leitura de posição sem permissão, com cache, ao vivo e com GPS travado.

---

## M-050 — Seed e tarefas de inicialização com trava distribuída (SOL-02)

**Data:** 18/10/2026 · **PR:** #224 · **Épico 9**

### Como apareceu

Análise de Escalabilidade, Segurança e Custo para o DF v1.0, **SOL-02 (Crítico)**: o backend
roda com `--max-instances=1` no Cloud Run, e o próprio workflow explica por quê: o `SeedRunner`
lê `count()` e só depois grava, então duas instâncias subindo juntas contra o banco vazio
importariam tudo duas vezes. O mesmo vale para o seed do admin (dois admins, ou falha de chave
duplicada no boot) e para a massa de avaliações do dev. Com uma instância só, o teto do sistema
é 1 vCPU.

### O que mudou

- Nova `TravaDistribuida` (pacote `config.trava`): cada tarefa tem um documento na coleção
  `travas_execucao` com `_id` igual ao nome da tarefa. Adquirir é um único upsert condicionado
  a "não existe ou já venceu"; se outra instância tem a trava válida, o índice único do `_id`
  recusa a inserção. A trava tem validade e só a instância dona a libera, sempre no fim da
  tarefa, com ou sem erro.
- Passam a rodar sob a trava: seed de hospitais, reconciliação de raio de geofence,
  reconciliação de região administrativa, importação CNES, seed do admin e massa de avaliações
  do dev. A instância que não consegue a trava pula a tarefa em vez de esperar, porque outra já
  está fazendo o mesmo trabalho.
- Se a instância dona morrer no meio, a trava vence (2 a 15 min, conforme a tarefa) e a próxima
  subida refaz o trabalho. As tarefas já eram idempotentes (upsert por `codigoCnes`/`importKey`
  com índice único, update condicionado), então refazer não duplica nada.
- A `TravaDistribuida` serve também aos jobs agendados, que entram no SOL-05.

### O que fica para a infraestrutura

Subir `--max-instances` no `cd-backend-google.yml` (a análise sugere 10 na homologação e 20 em
produção). O comentário do workflow que trava o limite em 1 deixa de ter motivo com este PR.

### Verificação

- Backend: 429 testes. `TravaDistribuidaIntegracaoTest` com Mongo real: segunda instância não
  adquire trava válida, só a dona libera, trava vencida é retomada, a tarefa libera a trava
  mesmo com erro, e oito instâncias disputando a mesma tarefa executam uma vez só. Cobertura das
  linhas alteradas: 100%.

---

## M-051 — Rate limit por identidade e renovação de sessão fora do limite por IP (ARQ-02)

**Data:** 18/10/2026 · **PR:** #224 · **Épico 9**

### Como apareceu

Análise de Escalabilidade, Segurança e Custo para o DF v1.0, **ARQ-02 (Crítico)**: o rate limit
contava tudo por IP (60/min nas rotas públicas, 10/min em login e refresh). As operadoras móveis
usam CGNAT, então centenas de celulares saem pelo mesmo IP. No pico, o check-in e o heartbeat de
uns levavam 429 por causa dos outros, e a renovação de sessão (o refresh do access token de 15
min) também, o que derruba quem tem sessão válida.

### O que mudou (comportamento)

- **Rotas públicas** passam a contar por pessoa: o usuário do access token válido, depois a
  instalação do app (cabeçalho `X-Cliente-Id`) e só então o IP. O limite continua 60/min.
- **Teto por IP**: todo o tráfego limitado que sai de um mesmo IP soma num teto de abuso,
  600/min por padrão (`APP_RATELIMIT_IP_POR_MINUTO`), que nunca fica abaixo dos outros limites.
  É o que segura quem troca de `X-Cliente-Id` a cada chamada.
- **Login**: além dos 10/min por IP, 10/min por conta (e-mail normalizado). Tentar senha contra
  uma conta deixa de escapar trocando de IP.
- **Refresh**: deixa de ter limite por IP. Fica limitado a 10/min pelo próprio refresh token
  (o contador guarda o SHA-256, não o token).
- **App**: sem login, toda chamada leva `X-Cliente-Id`, um UUID aleatório gerado na primeira
  execução e guardado no aparelho. É separado do `dispositivoId` de propósito: aquele é a prova
  de dono da visita anônima (SEG-02) e não deve ir em todo cabeçalho; este não dá acesso a nada.
- CORS aceita o cabeçalho `X-Cliente-Id`.
- A resposta 429 continua no envelope padrão (`LIMITE_EXCEDIDO`), agora também vinda do
  `AuthController` no login e no refresh. O log da primeira rejeição por janela não traz e-mail
  nem id, só o tipo da chave ("usuário autenticado", "instalação do app") ou o IP.

### O que fica para depois

Os contadores continuam em memória, por instância: com N instâncias o limite efetivo é N vezes
maior. Para limite por pessoa isso é aceitável; o teto global por IP fica para a borda (SOL-03).

### Verificação

- Backend: testes do filtro com usuários e instalações diferentes no mesmo IP, token inválido e
  refresh token caindo no IP ou na instalação, rotas de autenticação por IP, teto por IP contra
  troca de `X-Cliente-Id`, refresh sem limite por IP; login limitado por conta trocando de IP e
  refresh limitado por token, no `AuthController`.
- App: o cabeçalho vai sem login e não vai com login; falha do armazenamento não impede a chamada.

---

## M-052 — Catálogo público com cache HTTP e cache curto do usuário no filtro JWT (ARQ-01 servidor, ARQ-03)

**Data:** 18/10/2026 · **PR:** #224 · **Épico 9**

### Como apareceu

Análise de Escalabilidade, Segurança e Custo para o DF v1.0. **ARQ-01 (Crítico)**: a lista por
raio recebe a posição exata de cada pessoa, então nenhuma resposta serve para outra, e o ranking
lê todos os hospitais a cada chamada; nada tinha `ETag` nem `Cache-Control` público. É a maior
parte do tráfego, igual para todo usuário, batendo na origem e no banco. **ARQ-03 (Médio)**: o
filtro JWT lia a conta no Mongo a cada requisição autenticada.

### O que mudou (comportamento)

- **Novo `GET /api/v1/catalogo`** (público): todos os estabelecimentos ativos, com indicadores,
  em ordem de nome, no mesmo formato da listagem. Traz `versao` (SHA-256 do conteúdo) e responde
  com `ETag: W/"<versao>"`; quem manda `If-None-Match` com a versão atual recebe **304** sem
  corpo. `Cache-Control: max-age=60, public, s-maxage=300`.
- O servidor monta o catálogo **no máximo uma vez a cada 5 min por instância** (P8, atraso
  aceito nos dados públicos). Nota, tempo e cadastro novos aparecem no catálogo dentro dessa
  janela; cadastro, edição e ativação pelo admin descartam o catálogo da instância que recebeu a
  alteração. A listagem por raio e o detalhe continuam lendo do banco, como antes.
- **Ranking** responde com `Cache-Control: max-age=0, public, s-maxage=300`: uma borda pode
  guardá-lo por 5 min; o aparelho sempre confere, então quem acabou de avaliar não vê lista velha.
  Sem borda (hoje), nada muda na prática.
- **gzip** nas respostas JSON acima de 2 KB, quando o cliente aceita. O `ETag` é fraco (`W/`)
  justamente porque os bytes mudam com a compressão e o conteúdo não.
- **Conta do token em memória por 60 s** (Caffeine, até 10 mil contas por instância). O access
  token já vale 15 min, então papel e situação desatualizados por até 1 min não mudam o risco. A
  exclusão da conta (LGPD) descarta a entrada na hora na instância que a recebeu; nas outras, o
  token da conta excluída para de autenticar em até 60 s (antes parava na hora).
- Rate limit: `GET /api/v1/catalogo` entra no grupo público.

### O que fica para depois

O app ainda não usa o catálogo (APP-01, último PR desta série) e não há borda (SOL-03). A opção
B do ARQ-01 (arredondar a posição para a lista por raio ficar cacheável) não foi feita: o app
ainda não foi publicado na loja, então não há versão antiga instalada a manter.

### Verificação

- Catálogo: reaproveitamento dentro de 5 min, nova leitura depois disso e depois de alteração do
  admin, versão estável para o mesmo conteúdo e diferente quando um indicador muda, 200 com
  `ETag` e `Cache-Control`, 304 com a versão atual e 200 com uma versão velha; consulta só de
  ativos, ordenada por nome e id.
- Cache de conta: uma leitura no banco dentro da validade (inclusive com o e-mail em outra
  caixa), nova leitura depois da validade e depois da exclusão, conta inexistente não guardada.
- Contrato OpenAPI: 39 operações, 21 públicas.

---

## M-053 — Jobs periódicos disparáveis pelo Cloud Scheduler, com trava e log (SOL-05, ARQ-08)

**Data:** 18/10/2026 · **PR:** #224 · **Épico 9**

### Como apareceu

Análise de Escalabilidade, Segurança e Custo para o DF v1.0, **SOL-05 (Alto)**: os quatro jobs de
15 min (indicadores, expiração de visitas, GPS interrompido e feedback sem resposta) e o de
retenção diário rodavam em `@Scheduled`. No Cloud Run com cobrança por requisição, a CPU é
estrangulada entre requisições e o próprio guia do Cloud Run avisa que timers podem não
executar. Os jobs não deixavam log, então um job parado só aparecia nos dados, e com N
instâncias cada um rodava N vezes. **ARQ-08 (Baixo)**: o recálculo do indicador em `@Async`
depende desse job como rede de segurança.

### O que mudou (comportamento)

- **Novo `POST /internal/jobs/{nome}`**, fora do contrato público, para o Cloud Scheduler disparar
  cada job. Só aceita o token OIDC que o Google emite para a conta de serviço configurada
  (`APP_JOBS_CONTA_SERVICO`), com a audiência configurada (`APP_JOBS_AUDIENCIA`). Sem essas duas
  variáveis, a rota recusa tudo com 403, que é o estado dos ambientes atuais.
- **Uma execução por vez**: cada job roda sob a trava distribuída do SOL-02 (`job-<nome>`). Com
  várias instâncias, ou com o disparo interno e o Cloud Scheduler ligados juntos, o job roda uma
  vez e as outras chamadas respondem `PULADO`.
- **Log** de início, de fim com a duração e de erro com a exceção, em cada execução.
- **Falha** do job vira 500 para o Cloud Scheduler tentar de novo. No disparo interno, o erro
  fica no log como antes.
- **Disparo interno** (`@Scheduled`) continua ligado por padrão (`APP_JOBS_AGENDAMENTO_INTERNO`),
  com os mesmos intervalos, agora passando pela trava.
- **ARQ-08**: opção A da análise, sem mudança no `@Async`; o job `indicadores` confiável cobre a
  perda de um recálculo.

### Para ativar (etapa de infraestrutura, não feita aqui)

1. Criar uma conta de serviço para o agendador, com permissão de invocar o serviço.
2. Criar 5 agendamentos no Cloud Scheduler com destino HTTP `POST <url>/internal/jobs/<nome>`,
   token OIDC dessa conta e audiência `<url>`: 4 a cada 15 min e `retencao-dados` às 03:30.
3. Configurar `APP_JOBS_AUDIENCIA=<url>` e `APP_JOBS_CONTA_SERVICO=<e-mail da conta>` no serviço.
4. Conferir no log os `[Job] … concluído` e então `APP_JOBS_AGENDAMENTO_INTERNO=false`.

### Verificação

- Executor: cada nome chama seu job sob a própria trava, trava ocupada pula sem executar, nome
  desconhecido não toca na trava, falha do job sobe para quem disparou.
- Segurança da rota com tokens assinados por chave local no lugar do Google: aceita a conta
  configurada (com e sem `https://` no emissor), recusa sem token, outra conta, e-mail não
  verificado, outra audiência, outro emissor, token vencido e outra chave; sem configuração,
  recusa tudo com 403 sem chamar o executor.

---

## M-054 — E-mail de código dentro da requisição, piso de tempo e limite por destino (SOL-09, SEG-03)

**Data:** 18/10/2026 · **PR:** #224 · **Épico 9**

### Como apareceu

Análise de Escalabilidade, Segurança e Custo para o DF v1.0. **SOL-09 (Médio)**: os e-mails de
código saíam em `@Async`. No Cloud Run com cobrança por requisição, a tarefa em segundo plano
fica sem CPU e o código podia atrasar até a próxima requisição de qualquer pessoa, ou se perder
sem log; o "Reenviar código" podia piorar. **SEG-03 (Médio)**: cadastro, reenvio e "esqueci a
senha" só tinham limite por IP, e o login revelava pelo tempo de resposta se o e-mail tinha conta
(só rodava o BCrypt quando a conta existia).

### O que mudou (comportamento)

- **Envio síncrono** dos códigos (cadastro, reenvio e "esqueci a senha"), com teto de 500 ms
  para conectar e 1 s para a resposta do Resend. Envio que estoura o teto é registrado em log e
  o usuário toca em "Reenviar".
- **Piso de 2 s** no `esqueci-senha` e no `reenviar-confirmacao`: a resposta sai 2 s depois da
  chegada, exista ou não a conta. Fecha o canal de tempo que o `@Async` fechava e também o resto
  que ele deixava (a gravação do código só acontecia com conta). Essas duas telas ficam ~2 s mais
  lentas.
- **Cadastro** envia o código na própria requisição, sem piso: ele já responde 409 para e-mail
  cadastrado (opção E da análise), então o tempo não revela nada novo.
- **Limite por destino**: no máximo 5 códigos por hora para o mesmo endereço, somando os três
  fluxos. O excedente não gera nem envia código, e a resposta não muda; o código anterior
  continua valendo. Contagem por instância, em memória.
- **Login de e-mail sem conta** roda o mesmo BCrypt de uma senha errada, sobre um hash
  descartável calculado uma vez.
- **Desligamento**: o Spring espera as tarefas `@Async` pendentes (ex.: recálculo de indicador)
  por até 8 s, dentro dos 10 s em que o Cloud Run ainda dá CPU.

### O que fica para depois

Limite por aparelho, regra de bot e alerta de envio anômalo dependem da borda (SOL-03) e da
atestação do aparelho (SEG-01 A). Fechar a enumeração no cadastro é decisão de produto: o 409
continua, porque ajuda quem esqueceu que já tem conta. Conferir nos logs do Resend se já houve
código atrasado ou perdido (verificação aberta da análise).

### Verificação

- Piso: espera o que falta, não espera quando a operação passou do piso, espera também em erro e
  preserva a interrupção da thread.
- Limite: 5 por hora, o sexto recusado mesmo com o e-mail em outra caixa, outro destino livre,
  nova janela zera; no serviço, o sexto "esqueci a senha" responde igual e não envia.
- Login de e-mail inexistente chama o BCrypt com o hash descartável, calculado uma vez.
- Resend: teto menor que o piso; o construtor da aplicação põe o teto numa cópia do builder.

---

## M-055 — Contenção de falhas, pool do banco e configuração remota (ARQ-05, SOL-07, ARQ-09)

**Data:** 18/10/2026 · **PR:** #224 · **Épico 9**

### Como apareceu

Análise de Escalabilidade, Segurança e Custo para o DF v1.0. **ARQ-05 (Alto)**: com virtual
threads o Tomcat não limita mais quantas requisições a instância atende ao mesmo tempo; num pico,
todas disputam as conexões do banco, estouram o tempo juntas e a falha volta como 500, que o app
trata como erro definitivo. Não havia como segurar as gravações numa manutenção sem tirar o app do
ar. **SOL-07 (Médio)**: o driver do MongoDB usava os padrões de servidor dedicado (100 conexões
por instância, 2 min esperando conexão, 30 s escolhendo servidor, leitura sem prazo); no Atlas
compartilhado, com teto de 500 conexões no cluster, poucas instâncias esgotavam o banco.
**ARQ-09 (Médio)**: modo evento e versão mínima do app só mudavam com novo deploy.

### O que mudou (comportamento)

- **Teto por instância**: no máximo 80 requisições ao mesmo tempo
  (`APP_CONTENCAO_REQUISICOES_SIMULTANEAS`). Acima disso a requisição recebe na hora 503
  `SERVICO_SOBRECARREGADO` com `Retry-After: 5`, sem esperar vaga. `/actuator/**` fica de fora,
  para a verificação de saúde não cair por instância cheia. O 503 sai com CORS e cabeçalhos de
  segurança (o filtro fica dentro da cadeia do Spring Security).
- **Banco indisponível vira 503**: conexão do pool esgotada, servidor não encontrado ou consulta
  acima do prazo respondem 503 `BANCO_INDISPONIVEL` com `Retry-After: 5`, em vez de 500
  `ERRO_INTERNO`. O app já repete 503 respeitando o `Retry-After`.
- **Pool do MongoDB**: até 20 conexões por instância (`APP_MONGO_POOL_MAXIMO`, era 100), 2 s
  esperando conexão (era 2 min), 5 s escolhendo servidor (era 30 s), leitura de até 30 s (era sem
  prazo) e conexão ociosa fechada em 60 s. Os valores valem mesmo que a `MONGO_URI` traga os seus.
  Com 20 por instância, 20 instâncias ainda ficam abaixo das 500 conexões do Atlas compartilhado.
- **Configuração remota** (coleção `configuracao_remota`, documento `atual`): modo somente leitura,
  versão mínima do app e mensagem de manutenção. `GET /api/v1/configuracao` é público (cache de
  1 min) e `PUT /api/v1/admin/configuracao` é só ADMIN. Cada instância relê a cada 30 s; se o banco
  falhar, mantém o último valor lido. Sem documento, tudo liberado e sem versão mínima.
- **Modo somente leitura**: com ele ligado, `POST`, `PUT`, `PATCH` e `DELETE` em `/api/**`
  respondem 503 `MODO_SOMENTE_LEITURA` com `Retry-After: 300`; as consultas seguem. Login,
  renovação e saída da sessão continuam aceitos, e o próprio `PUT` da configuração também, para o
  ADMIN poder desligar o modo. Os jobs periódicos são pulados enquanto o modo estiver ligado.
  `APP_SOMENTE_LEITURA_FORCADO=true` liga o modo por variável de ambiente, para quando o banco nem
  pode ser lido.
- **Contrato**: 2 endpoints novos (41 operações, 22 públicas no OpenAPI).

### O que fica para depois

O app passa a ler `GET /api/v1/configuracao` e a mostrar a tela de atualização e o aviso de
manutenção no APP-03. O teto de 80 e o pool de 20 são estimativas até a prova de carga (PERF-01);
ajustar por variável de ambiente sem novo build. Tela no Painel Admin para a configuração fica
como item novo (hoje é pelo `PUT`).

### Verificação

- Teto: dentro dele atende e devolve a vaga; acima, 503 com `Retry-After` no envelope padrão; o
  Actuator passa mesmo com a instância cheia; a vaga volta quando a requisição falha.
- Modo somente leitura: gravação recusada com 503, mensagem configurada ou padrão; consultas,
  sessão, configuração e jobs internos (`/internal/**`) passam; desligado, nada muda.
- Configuração: lida uma vez por 30 s, mantém o último valor com o banco fora, cai no padrão sem
  nada lido, variável de ambiente força o modo, alteração vale na hora na instância que a recebeu.
- Pool: o customizador vence o `maxPoolSize` da URI. Banco indisponível vira 503 sem vazar a
  mensagem do driver. Jobs pulados no modo somente leitura sem tocar a trava.

---

## M-056 — Swagger fora de produção, admin sem senha padrão e contêiner sem root (SEG-07, SEG-06)

**Data:** 18/10/2026 · **PR:** #224 · **Épico 9**

### Como apareceu

Análise de Escalabilidade, Segurança e Custo para o DF v1.0. **SEG-07 (Baixo)**: Swagger UI e
`/v3/api-docs` públicos em qualquer ambiente, e a senha padrão de admin (`admin123`) no
`application.properties`, neutralizada só pelo `APP_SEEDADMIN_ENABLED=false` do deploy. Um deploy
sem a flag criaria um admin com senha conhecida num serviço público. **SEG-06 (Médio)**: a imagem
do backend rodava como root e trazia `curl`.

### O que mudou (comportamento)

- **Perfil `prod`** (`application-prod.properties`, ativado pelo `cd-backend-google.yml` em
  `release/**`): `/v3/api-docs` e `/swagger-ui.html` respondem 404. Desenvolvimento e homologação
  não mudam.
- **Seed de admin desligado por padrão** (`APP_SEEDADMIN_ENABLED`, antes ligado), sem e-mail nem
  senha padrão no código. Ligado sem `ADMIN_EMAIL`, sem `ADMIN_SENHA` ou com senha de menos de
  12 caracteres, **a aplicação não sobe** (antes pulava o seed com uma linha de log, ou criava o
  admin com `admin123`). Nenhum deploy muda: todos já passam `APP_SEEDADMIN_ENABLED=false`. Quem
  roda o backend local e ainda não tem admin na base precisa ligar o seed com as duas variáveis
  (`backend/.env.example`); um admin já existente não é afetado.
- **Contêiner**: a aplicação roda como o usuário `app` (UID 10001), sem privilégio, e o `curl`
  saiu da imagem final (servia só ao deploy da Oracle Cloud, que não existe mais).

### O que fica para depois

Do SEG-06: base fixada por *digest*, Trivy na imagem e nas dependências, Dependabot e SBOM na
release. Mexem na esteira e geram PRs automáticos, então ficam para a fase de infraestrutura.

### Verificação

- `OpenApiProducaoTest`: com o perfil `prod`, contrato e Swagger UI respondem 404 (Mongo real).
- Seed: boot falha sem senha, com senha em branco, com `admin123` e sem e-mail; não duplica
  quando já há admin; cria com credencial válida.
- A imagem não foi construída nesta sessão (sem Docker para build); o build do CD confirma.

---

## M-057 — Catálogo local no geofencing e versão mínima do app (APP-01, APP-03)

**Data:** 18/10/2026 · **PR:** #224 · **Épico 9**

### Como apareceu

Análise de Escalabilidade, Segurança e Custo para o DF v1.0. **APP-01 (Crítico)**: a cada
saída da região de recálculo, com o app fechado, o geofencing pedia ao servidor os hospitais num
raio de 5 km da posição exata. Na meta de uso do DF, estimado em ~333 req/s só disso, mais que todo
o resto do tráfego, e nada cacheável. **APP-03 (Médio)**: não havia versão mínima: uma correção
de escala ou de segurança dependia de cada pessoa atualizar o app.

### O que mudou (comportamento)

- **Catálogo no aparelho** (`CatalogoLocal`): o app baixa `GET /api/v1/catalogo` (ARQ-01) e guarda
  no armazenamento local, com a versão. Com o app aberto, a cópia mais velha que 5 min é conferida
  com `If-None-Match` (304 sem corpo quando nada mudou); no recálculo em segundo plano, a cópia de
  até um dia vale sem rede. Sem rede, vale a cópia guardada, por mais velha que seja.
- **Geofencing**: a escolha dos 19 estabelecimentos monitorados (a até 5 km, mais próximos
  primeiro) é feita no aparelho sobre o catálogo. O recálculo em segundo plano deixa de fazer
  requisição quase sempre. Mesmo comportamento de antes quando não há catálogo nenhum (primeiro uso
  sem internet): na abertura mantém as regiões registradas; em segundo plano registra só a região de
  recálculo curta.
- **Versão mínima**: ao abrir e ao voltar ao primeiro plano, o app lê `GET /api/v1/configuracao`
  (ARQ-09). Se a versão instalada estiver abaixo de `versaoMinimaApp`, a navegação dá lugar à tela
  "Atualize o Radar Saúde", com o botão para a Play Store (app da loja, ou a página web). O sufixo de
  homologação não conta (`1.0.0-rc.5` vale como `1.0.0`). Sem rede, sem mínima ou com versão
  ilegível, o app segue normal. O geofencing e a fila offline continuam rodando por baixo.
- **Backend**: o CORS aceita o cabeçalho `If-None-Match`, para a versão web do app.

### O que fica para depois

As telas de lista, mapa e ranking continuam na listagem paginada: passá-las para o catálogo local é
o próximo passo do ARQ-01. A borda (SOL-03) ainda não existe, então o 304 vem da origem. O aviso de
manutenção do modo somente leitura aparece hoje só como a mensagem do 503 nas gravações; um aviso
fixo na tela fica como item novo. Atualização OTA (EAS Update) não entrou.

### Verificação

- `CatalogoLocal`: baixa e guarda; cópia dentro da idade vale sem rede; cópia vencida conferida com
  `If-None-Match`; 304 como erro ou como corpo vazio mantém a cópia; versão nova substitui; sem rede
  vale a cópia; sem cópia e sem rede, falha; chamadas simultâneas fazem uma requisição.
- Geofencing: só entra quem está a até 5 km; idade de 5 min no primeiro plano e de um dia no
  recálculo em segundo plano; os testes de regiões, permissão e recálculo seguem verdes sobre o
  catálogo.
- Versão mínima: compara pelos três números; bloqueia só abaixo da mínima; botão abre a loja e cai
  na página web; sem rede segue normal; confere de novo ao voltar ao primeiro plano.
- App: 655 testes, lint com 11 avisos (teto 16), `tsc` limpo. Sonar local sem issue nas linhas
  alteradas.

---

## Anexo A — Matriz de roteamento de skills (transcrição)

> O arquivo operacional é `.claude/skills-roteamento.md`, que **não é versionado**
> (ver a atualização de 03/09/2026 na seção M-002). Esta transcrição existe para que
> a regra sobreviva à perda da máquina — a lição do item 1.

**Regra:** ativar **uma skill por área tocada pela tarefa — não uma por tarefa**. A
área é determinada pelos arquivos que a tarefa vai tocar, não pelo assunto da frase
do usuário.

| Área tocada | Skills obrigatórias | Complementares |
|---|---|---|
| `backend/` — Spring Boot 4, Java 25, MongoDB | `java` | `software-architect` (mudança estrutural ou novo ADR) · `security-review` (autenticação, JWT, LGPD, endpoint público) |
| `frontend/` — Expo 55, React Native, `react-native-web` | `expo-skills` | `run` (confirmar na tela real) |
| `deploy/`, `.github/workflows/`, `render.yaml` | `software-architect` | `update-config` |
| `Documentos/` | — | `software-architect` (decisão arquitetural, ADR, De-Para) |
| `.claude/`, `CLAUDE.md`, hooks, permissões | `update-config` | `fewer-permission-prompts` · `claude-automation-recommender` |
| Gráfico, painel ou relatório visual | `dataviz` | — |
| Integração com LLM / API Claude | `claude-api` | — |

**Portões, independentes da área:**

- Antes de abrir qualquer PR: `code-review` sobre o diff.
- Se o diff toca autenticação, tokens, dados pessoais ou endpoint público: `security-review`.

**Skills que NÃO se aplicam a este repositório:**

- `quarkus` — o backend é **Spring Boot 4**, não Quarkus. Não ativar por semelhança de "backend Java".
- `awesome-llm-apps-fullstack-developer` — o produto não tem camada de LLM.
- `lobehub-react` — **removida da coluna de `frontend/` em 03/09/2026** ([OBS-003](../../skill-observations/OBS-003-skill-anunciada-nao-e-skill-ativada.md)). O conteúdo dela é `@lobehub/ui`, antd, Next.js App Router e `react-router-dom`; verificado no `package.json` que **nenhuma das cinco existe**. O projeto é Expo/React Native com React Navigation e componentes próprios (`CS*`).

---

## M-058 — Nomes de métodos do Épico 9 no padrão do Java

**Data:** 19/10/2026 · **PR:** #206 a #216 (um commit em cada) · **Épico 9**

### Como apareceu

Revisão do PO sobre o código dos PRs #206 a #216: vários métodos tinham nome de substantivo
(`obter()`, `nomes()`, `identidade()`, `etapa()`), booleano sem pergunta (`pertenceA`,
`comprovada`, `permitir`, `endpointsHabilitados`) ou abreviação (`obterAtivaOu409`). A regra
seguida é a convenção da Oracle mais Clean Code: lowerCamelCase, começar por verbo, booleano como
pergunta (`is`/`has`), nome que diz o que faz e unidade no nome quando há medida.

### O que mudou

Só nomes, sem mudança de comportamento, nos métodos criados (ou com regra nova) no Épico 9, em
backend, app e auxiliares de teste. Principais trocas:

- Booleanos: `VisitaDono.pertenceA` → `isDonoDaVisita`; `PresencaVisita.comprovada`/`noCheckin` →
  `isComprovada`/`isComprovadaNoCheckin`; `ConfiguracaoRemotaService.modoSomenteLeitura` →
  `isModoSomenteLeitura`; `JobsProperties.endpointsHabilitados` → `isEndpointsHabilitados`;
  `isAtualizacaoObrigatoria` no app (era `precisaAtualizar`).
- Verbo e intenção: `CatalogoService.obter`/`invalidar` → `obterCatalogo`/`invalidarCache`;
  `ConfiguracaoRemotaService.obter` → `obterConfiguracao`; `RateLimitFilter.identidade`/`excedeu` →
  `identificarCliente`/`bloquearSeLimiteExcedido`; `UsuarioAutenticadoCache.carregar`/`esquecer` →
  `carregarUsuario`/`removerDoCache`; `TempoMinimoResposta.garantir` → `executarComTempoMinimo`;
  `LimiteEnvioEmail.permitir` → `tentarRegistrarEnvio`; `ExecutorJobs.nomes` → `listarNomes`;
  agendamentos `indicadores()` etc. → `executarIndicadores()` etc.; `VisitaServiceImpl.obterAtivaOu409`
  → `obterVisitaAtivaDoDono`; no app, `CatalogoLocal.estabelecimentos` → `obterEstabelecimentos`.
- Unidade: `decorrido(inicio)` → `calcularMilissegundosDesde(inicioEmNanos)`; `comTimeout(promise, ms)`
  → `aguardarComTimeout(promise, timeoutEmMs)`.

Ficam como estão, por regra da linguagem ou do framework: métodos sobrescritos (`doFilterInternal`,
`shouldNotFilter`), acessores de `record` (o Java usa o nome do componente, sem `get`), métodos `@Bean`
(o nome é o nome do bean) e os `handleX` do `GlobalExceptionHandler`, no padrão do arquivo. Métodos que
já existiam na `develop` antes do Épico 9 ficam para outro PR, se o PO quiser.

### Verificação

Backend compilado em cada um dos 11 PRs e suíte completa verde no último; app com 656 testes, lint
com 11 avisos (teto 16), `tsc` limpo.

---

## M-059 — Teste de campo da rc.6: lista sem esperar o servidor, temporizador da visita automática e checkout na hora certa

**Data:** 21/10/2026 · **PR:** #220 · **Origem:** teste de campo do PO na homologação v1.0.0-rc.6

### Como apareceu

O PO testou o APK `radar-saude-hom-1.0.0-rc.6.apk` na UPA Riacho Fundo II, sem login, em
21/10/2026, e mandou capturas com os horários:

1. A aba Hospitais demorou a mostrar a lista, dando a impressão de que nada estava guardado no
   aparelho.
2. O check-in automático já estava ativo quando a lista abriu (notificação "Visita em andamento"
   às 17:02), mas o detalhe do hospital não mostrava o temporizador.
3. Depois de sair da UPA, o checkout só aconteceu mais de 10 minutos depois, com o PO já em
   Samambaia. A notificação "Confirmando sua chegada ou saída" (sinal de que o app soube da saída)
   só apareceu às 17:34.

### Causa

1. A lista vinha sempre do servidor, página a página, e o cache do TanStack Query fica só na
   memória. Com o app recém-aberto e o backend de homologação frio (Cloud Run com
   `--min-instances=0`), a primeira página demorava. O catálogo completo, com os mesmos campos da
   lista, já estava guardado no aparelho desde a M-057, mas só o geofencing o usava.
2. O cartão com o temporizador só aparecia para check-in **manual**, por escolha antiga
   ("jamais para visitas GEOFENCE"). A visita automática abria o detalhe sem nada.
3. A saída dependia só do evento de "saiu da região" do Android, que em segundo plano chega com
   muito atraso. As leituras de GPS da visita aberta (a cada 5 min, para o sinal da RN-06) nunca
   conferiam se a pessoa continuava perto do hospital. E o checkout ia ao servidor sem o instante
   da saída: a visita registrava a hora do envio, contando os 5 min de tolerância da RN-03 e o
   atraso do SO como tempo de permanência.

### O que mudou (comportamento)

- **Lista na hora:** a aba Hospitais mostra a cópia do catálogo guardada no aparelho, com o mesmo
  filtro de tipo, a mesma busca sem acento e a mesma ordem por nome, enquanto a primeira página do
  servidor não chega e quando o servidor falha. A resposta do servidor substitui a cópia assim que
  chega. Com o servidor fora, a tela avisa que a lista é a guardada no aparelho e pode estar
  desatualizada (as notas e tempos da cópia podem ter horas). Sem cópia guardada (primeiro uso), a
  tela usa o catálogo assim que ele termina de baixar.
- **Temporizador na visita automática:** o detalhe do hospital mostra "Check-in automático ativo"
  com o tempo de permanência. O botão "Não estou aqui" continua só no check-in manual (decisão do
  PO em 21/10/2026): a visita automática é encerrada pelo geofence.
- **Saída pela posição:** na visita automática, cada leitura do acompanhamento confere a distância
  até o hospital (centro e raio lidos uma vez da cópia do catálogo, sem rede, e guardados na
  visita). Fora da região mesmo descontando a precisão da leitura, a saída passa a contar dali (a
  RN-03 continua exigindo 5 min fora); dentro mesmo somando a precisão, uma saída pendente de um
  Exit falso é desfeita. Leitura ambígua, com mais de 2 min ou anterior à entrada não decide nada,
  e o Exit do SO continua valendo. O check-in manual fica de fora: ele é aceito de qualquer lugar e
  quem o encerra é a pessoa. A leitura da visita aberta passa de 5 para 2 min (o sinal ao backend
  continua a cada ~10 min).
- **Horário real da saída:** o checkout automático manda `ocorridoEm` com o instante em que a
  saída foi vista (Exit do SO ou leitura fora). O backend já aceitava o campo (OPS-05); sem rede,
  a fila guarda o mesmo instante. A duração calculada no aparelho, sem rede, também vai só até a
  saída. O convite de feedback continua partindo do momento do checkout, para não cair no passado.
  Limite conhecido: o instante vem do relógio do aparelho, como já acontece na fila offline; um
  relógio muito atrasado em relação ao servidor encurta a visita (o backend nunca grava saída antes
  da entrada).

### Efeito esperado

Na mesma ida à UPA, a lista aparece ao abrir a aba, o detalhe mostra o tempo de permanência, e o
checkout sai entre ~5 e ~7 min depois de deixar a área (no máximo 2 min para a leitura notar, mais
os 5 min da RN-03), com a hora real da saída gravada no servidor.

### Verificação

Testes novos no app: saída pela leitura com o horário dela, espera dos 5 min, Exit falso desfeito
por leitura no hospital, leitura ambígua, velha ou anterior à entrada ignorada, check-in manual
fora da regra, centro do hospital guardado na visita, hospital fora do catálogo, catálogo
indisponível, checkout pelo Exit com o horário do Exit, convite de feedback a partir de agora,
`ocorridoEm` no checkout online e na fila, leitura da cópia do catálogo, lista da cópia enquanto o
servidor não responde, com o servidor fora (com o aviso), com filtro, com busca e na ordem do
backend, e temporizador da visita automática sem o "Não estou aqui". Duas mutações conferidas
(tirar a conferência da tarefa e tirar a exceção do check-in manual), cada uma derrubando os testes
correspondentes. Suíte do app em 60 suítes / 687 testes, lint com 11 avisos (teto 16), `tsc` limpo.
Falta o PO repetir o trajeto no aparelho com o APK que sair deste PR.

---

## M-060 — Render aposentado: sem rollback para o Render e sem keep-alive

**Data:** 22/10/2026 · **PR:** #224 · **Origem:** decisão do PO ("não utilizaremos mais o Render")

### Como estava

Desde a virada para o Google Cloud Run (04/09/2026, ADR-011), o Render tinha ficado como caminho
de rollback: `cd-backend-render.yml` sem gatilho `push`, só `workflow_dispatch`, construindo a
imagem no GHCR e disparando o deploy pela API do Render. O `keep-alive-backend.yml`, que existia
só para impedir a hibernação do plano free do Render, estava com o `cron` comentado e sem nenhuma
URL de destino (as variáveis `BACKEND_HEALTH_URL_*` nunca foram criadas e o padrão foi esvaziado em
05/09/2026). Os blueprints `render.yaml` (raiz) e `backend/render.yaml` continuavam no repositório,
e os guias de deploy ainda ensinavam a criar o Web Service no Render.

### O que mudou

- Removidos `.github/workflows/cd-backend-render.yml`, `.github/workflows/keep-alive-backend.yml`,
  `render.yaml` e `backend/render.yaml`.
- O keep-alive não foi repontado para o Cloud Run: lá o cold start vem de `--min-instances=0`, e
  manter a instância acordada por ping é pagar a instância ociosa por fora, sem a medição que
  `--min-instances=1` deixaria explícita (mesma conclusão registrada no próprio workflow em
  04/09/2026). Nenhum outro workflow chamava os dois arquivos removidos.
- `.github/DEPLOY.md`, `Documentos/10-git-flow/MANUAL.md`, `deploy/google/README.md`,
  `backend/README.md` e `backend/.env.example` deixam de descrever o Render (passo de criação do
  serviço, variáveis no painel, secrets `RENDER_*`, linha dos workflows). A imagem Docker passa a
  constar no Artifact Registry, que é o que o `cd-backend-google.yml` usa. O ADR-011 ganha a nota da
  aposentadoria. Documentos de análise e históricos que citam o Render ficam como estão: registram
  o que era verdade na data deles.

### Efeito esperado

Um único caminho de deploy do backend (Cloud Run) nos workflows e nos guias. O rollback passa a
ser voltar o tráfego para uma revisão anterior do Cloud Run.

### Pendente fora do repositório (PO)

- Apagar o Web Service `saude-monitor-backend-dev` no painel do Render (em 05/09/2026 ele ainda
  respondia em `saude-monitor.onrender.com`; não foi possível medir agora, o proxy da sessão bloqueia
  o host).
- Apagar os secrets `RENDER_API_KEY_DEV` e `RENDER_SERVICE_ID_DEV` do GitHub e revogar a API key no
  Render.
- Opcional: apagar as imagens `ghcr.io/gabrielvogado/saude-monitor-backend`, que só o Render usava.

---

## M-061 — Lista de hospitais só baixa o catálogo quando ele muda

**Data:** 22/10/2026 · **PR:** #224 · **Origem:** pedido do PO no thread de testes de campo

### Como apareceu

O PO pediu que a lista de hospitais deixasse de ir ao servidor repetidas vezes. A ideia dele era
o painel admin disparar um evento para o app sempre que um hospital fosse incluído, alterado ou
excluído, e o app trocar a cópia guardada só nesse caso. Avaliamos e o PO escolheu, pelo cartão
de decisão, a alternativa com a versão do catálogo na configuração remota.

### Por que não um evento do painel para o app

1. A lista leva nota e tempo de espera, que mudam a cada avaliação, e não pelo painel. Só com o
   evento, os números do app congelariam.
2. Avisar todos os aparelhos exige push (FCM), que o app não tem. O Android atrasa ou descarta
   esses avisos com o app fechado ou sem internet, então o app precisaria conferir a versão
   sozinho de qualquer forma.
3. Na meta do DF (~2 mi de instalações), um aviso faria todos os aparelhos baixarem a lista no
   mesmo segundo, o pico que a análise de escala quer evitar.

### Como era

- A aba Hospitais pedia `GET /api/v1/hospitais` em páginas de 50, considerava a resposta fresca
  por 2 min e buscava de novo ao voltar ao primeiro plano, ao puxar a tela e ao rolar até o fim.
  Ao recarregar, refazia todas as páginas já abertas.
- O catálogo guardado no aparelho (M-057) trazia os indicadores. A versão dele mudava a cada
  avaliação, e o app o conferia a cada 5 min com o app aberto.

### O que mudou (comportamento)

- **Catálogo só com dados do painel:** `GET /api/v1/catalogo` vem sem indicadores
  (`indicadores: null`). A versão (SHA-256 do conteúdo, também no `ETag`) só muda quando um
  estabelecimento é criado, alterado, ativado ou desativado, pelo painel ou pela carga de dados.
  O painel não precisou mudar: salvar um hospital já descarta o catálogo montado.
- **Versão na configuração remota:** `GET /api/v1/configuracao`, que o app já lê ao abrir e ao
  voltar ao primeiro plano, traz `versaoCatalogo`. Se ela difere da cópia do aparelho, o app
  baixa o catálogo uma vez e a lista relê a cópia nova; se é igual, nada vai à rede. Sem banco
  no momento, a configuração chega sem a versão e o app mantém a cópia.
- **Lista e busca no aparelho:** a aba Hospitais não pagina mais no servidor. A lista, o filtro
  de tipo e a busca sem acento saem da cópia guardada, na mesma ordem por nome e id.
- **Indicadores numa resposta só:** nota e tempo de todos os estabelecimentos vêm de
  `GET /api/v1/catalogo/indicadores` (mapa por id, `ETag` e o mesmo cache de 5 min na borda),
  buscado só com a aba aberta e válido por 5 min no app. Sem servidor, a lista continua na tela,
  sem nota, com o aviso "Sem conexão com o servidor".
- **Puxar para atualizar:** confere o catálogo (304 quando nada mudou) e busca os indicadores.
- **Rede de segurança:** se a configuração não chegar, a cópia vale por até um dia com o app
  aberto (antes 5 min). Passado esse prazo, a lista confere em segundo plano e, se a cópia
  mudou, mostra a nova sem precisar fechar a tela.
- **Nota antiga nunca aparece:** cópias do catálogo gravadas antes desta mudança ainda trazem
  nota. A lista ignora essa nota e mostra só a que veio de `/catalogo/indicadores`.
- **Sem gravação à toa:** com a mesma versão, o aparelho regrava a data de conferência da cópia
  no máximo uma vez por hora, e não a cada volta ao primeiro plano.
- **Atraso de uma alteração do painel:** a instância que recebeu a alteração descarta na hora o
  catálogo e os indicadores. As outras instâncias levam até 5 min, e a configuração tem cache de
  1 min, então o app vê a versão nova em até cerca de 6 min.

### Efeito esperado

Abrir o app custa uma chamada pequena de configuração. A lista só é baixada quando alguém muda
um hospital, e a mudança chega ao app na próxima vez em que ele é aberto ou volta ao primeiro
plano. Nota e tempo custam uma chamada por aparelho a cada 5 min de uso da aba, com uma resposta
que a borda pode servir a todos.

### Fora desta mudança

- O mapa continua lendo `GET /api/v1/hospitais` em páginas de 100: trocar pela cópia do catálogo
  é o próximo passo natural.
- O detalhe do hospital continua lendo o próprio hospital e os indicadores dele no servidor.
- O APK da rc.7 ainda usa a listagem paginada: a lista dele continua funcionando, mas a cópia do
  catálogo deixa de trazer nota até o próximo APK.

---

## M-062 — Mapa lê a cópia do catálogo no aparelho

**Data:** 22/10/2026 · **PR:** #225 · **Origem:** segunda etapa da M-061, pedida pelo PO

### Como era

- Com "Todos", o mapa pedia `GET /api/v1/hospitais` em páginas de 100, em sequência, até
  completar o catálogo (~340 estabelecimentos, cerca de 4 chamadas). Com um raio, pedia ao
  servidor os hospitais em volta da posição do GPS.
- A resposta valia 2 min no app: voltar à aba depois disso buscava tudo de novo, mesmo sem
  nenhum hospital ter mudado.

### O que mudou (comportamento)

- **Mesma cópia da lista:** o mapa lê a cópia do catálogo guardada no aparelho (M-061), que só
  é baixada de novo quando a versão da configuração remota muda. Abrir o mapa não vai ao
  servidor para os hospitais.
- **Raio calculado no aparelho:** 1, 5, 10 ou 25 km filtram pela distância entre o GPS e o
  centro de cada estabelecimento, sem chamada ao servidor. Estabelecimento sem posição
  conhecida fica fora do recorte.
- **Nota e tempo:** o card do hospital selecionado usa `GET /api/v1/catalogo/indicadores`, a
  mesma chamada única da lista, válida por 5 min. Sem servidor, o mapa continua com os
  hospitais da cópia, sem nota.
- **Câmera parada:** a nota e o tempo entram só no card, e não na lista de marcadores, então
  uma atualização deles não redesenha os marcadores nem reenquadra o mapa enquanto a pessoa
  navega.
- **Marcadores em lotes:** os marcadores entram 100 por quadro, como antes entravam por página,
  para não montar centenas de uma vez (risco de ANR, BUG-04).
- **Erro:** só aparece quando não há cópia guardada e o download falha.

### Efeito esperado

Com a lista e o mapa na cópia local, a leitura de hospitais deixa de ser repetida: o catálogo é
baixado uma vez por mudança no painel, e nota e tempo custam uma chamada a cada 5 min de uso.
`GET /api/v1/hospitais` continua no servidor para versões antigas do app.

### A conferir no aparelho

- Desempenho do mapa com os ~340 marcadores em "Todos" (rolagem e zoom).
- Troca de raio com o GPS ligado: os marcadores de fora somem na hora.

## M-063 — Editar a avaliação em até 15 dias e ver o hospital no Histórico

**Data:** 22/10/2026 · **PR:** #228 · **Origem:** pedido do PO, com print da aba Avaliações do Histórico

### Como era

- O card da aba Avaliações dizia só "Avaliação", a data, a nota e o comentário. Quem avaliou
  mais de um hospital não sabia qual era qual.
- O backend aceitava `PUT /api/v1/feedbacks/{id}` por 24h depois da criação, mas o app não
  tinha nenhum caminho até a edição: o formulário só abria pela notificação ou pelo card de
  pendências, sempre para criar.
- O job de rede de segurança do indicador (`recalcularPendentes`) só olhava `criadoEm`: uma
  nota alterada de avaliação antiga dependia apenas do evento.

### O que mudou (comportamento)

- **Prazo de 15 dias, no backend:** o dono edita a avaliação até 15 dias depois de criá-la,
  quantas vezes quiser. Depois disso o `PUT` responde 409. A regra de dono não mudou: outra
  conta, ou avaliação anônima, recebe 403. Responder continua limitado a 24h após a saída.
- **Hospital e prazo na resposta:** `GET /contas/feedbacks` (e o `GET`/`PUT` do feedback)
  trazem `hospitalNome` e `editavelAte`. Os nomes do histórico saem numa consulta só por página.
  `editavelAte` é nulo na avaliação anônima, que não tem dono para editar.
- **App:** o card mostra o nome do hospital como título, "Avaliação de dd/mm/aaaa" e, dentro do
  prazo, "Pode editar até dd/mm/aaaa" com o botão Editar. O formulário abre com as respostas
  gravadas, salva pelo `PUT` e mostra "Avaliação atualizada!". Se o prazo vencer com a tela
  aberta, explica o prazo em vez de dizer que a visita já foi avaliada.
- **Indicador:** a edição grava `editadoEm` e dispara o recálculo do hospital, como antes. O job
  de 15 min passa a incluir os feedbacks editados desde a última passada. A visita não muda, então
  a avaliação só conta no indicador se a visita tiver prova de presença (SEG-01), como na criação.
  A nota nova aparece em `GET /catalogo/indicadores` depois do cache de até 5 min.

### Decisões assumidas

O prazo conta da criação da avaliação, a edição pode ser repetida dentro dele e avaliação anônima
não é editável (não aparece no Histórico nem tem dono logado). Com o prazo de 15 dias, a
avaliação continua bem dentro dos 90 dias em que fica ligada à conta (DAD-01 B).

## M-064 — Mapa com um hospital só não vai ao zoom máximo

**Data:** 22/10/2026 · **PR:** #229 · **Origem:** teste da rc.8 pelo PO

### Como era

- O mapa enquadrava a câmera na caixa que cobre os hospitais exibidos. Com o filtro de 1 km
  sobrou um hospital só: a caixa tinha área zero, o `fitBounds` levou o mapa ao zoom máximo e
  ele ficou cinza, sem tiles, com a escala marcando 0,4 m. O mesmo acontecia com vários
  estabelecimentos no mesmo ponto.

### O que mudou (comportamento)

- **Área mínima:** a caixa do enquadramento tem pelo menos ~1,1 km de lado, em volta do centro
  dos hospitais. Com mais hospitais espalhados, o enquadramento continua igual.
- **Posição do GPS no enquadramento:** com um raio selecionado, a posição usada no recorte
  entra na caixa, então a pessoa vê onde está em relação aos hospitais próximos.

### A conferir no aparelho

- Filtro de 1 km com um hospital só: o mapa mostra as ruas em volta, com o marcador e a posição.

---

## M-065 — README que apresenta o produto, com o guia técnico em Documentos/

**Data:** 23/10/2026 · **PR:** #232 · **Origem:** pedido do PO

### Como era

- O `README.md` da raiz era só o passo a passo para subir backend e app na máquina. Quem chegava
  ao repositório (público final, parceiro, investidor) não via o que o Radar Saúde faz nem como
  ele é usado.

### O que mudou

- **README de apresentação:** problema, como funciona em três passos, tutorial tela a tela com um
  GIF por tela (início, hospitais, ranking, mapa, visita, avaliação, perfil e histórico), por que
  o número é confiável, modelo (gratuito para o cidadão, receita do poder público), estágio atual
  e links para desenvolvedores. Nada que ainda não existe no app é prometido.
- **Guia técnico preservado:** o conteúdo antigo foi para
  `02-arquitetura-tecnica/Guia-Ambiente-Local-v1.0.md`, sem alteração, linkado no fim do README e
  no índice.
- **GIFs reproduzíveis e sem dado pessoal:** gravados com o app na Web (react-native-web) e a API
  respondida por dados fictícios ("Hospital Exemplo ..."), em `doc/assets/readme/`, todos abaixo
  de 2,5 MB. A detecção automática e o mapa com ruas não aparecem na Web; o detalhe está no PR.

---

## M-066 — Deploy do backend espera o readiness de verdade

**Data:** 23/10/2026 · **PR:** #234 · **Origem:** deploy dev falhando nos merges do #224 e do #228

### Como era

- O Cloud Run usava a sonda TCP padrão: a revisão era dada por pronta quando a porta abria. Os
  `ApplicationRunner` de inicialização (seed, reconciliações de raio e de região, backfill de
  e-mail) rodam depois disso e só então o readiness passa a `UP`. Sem requisição, a CPU fica
  estrangulada fora da fase de startup, e eles se arrastavam.
- O smoke test do CD dá 60 s ao `/actuator/health`. O #223 passou com ~42 s; o #224 e o #228
  ficaram em `503 OUT_OF_SERVICE` nas 6 tentativas e o deploy dev ficou vermelho, com a revisão
  nova já recebendo tráfego.

### O que mudou

- **Sonda de startup HTTP** em `/actuator/health` (inclui o readinessState e é público) com até
  230 s, e `--cpu-boost`. A fase de startup, com CPU cheia, dura até o readiness ficar `UP`; o
  `gcloud run deploy` só termina aí e a revisão nova só recebe tráfego pronta.
- **Falha segura:** se o readiness não ficar `UP` no prazo, o deploy falha e o tráfego continua na
  revisão anterior, em vez de ir para uma revisão que responde 503.
- Vale para dev e homologação (o `cd-homologacao.yml` chama este workflow).

### Efeito colateral aceito

- No cold start (`--min-instances=0`) a primeira requisição espera os runners terminarem, agora com
  CPU cheia, em vez de ser atendida antes deles.

### Medição depois do merge (23/10/2026, logs do Cloud Run)

- O app sobe em 11–13 s e a sonda de startup passa em ~20 s do início da instância; as tarefas de
  inicialização levam ~1 s com CPU cheia. Os ~4 min do passo de deploy são espera do próprio Cloud
  Run até a revisão ficar Ready, sem atividade no contêiner.
- No primeiro CD da develop, o Cloud Run desligou a instância do rollout logo após a sonda e, com
  `--max-instances=1`, respondeu `429` "no available instance" por mais de 1 min sem o pedido chegar
  ao app; a nova tentativa do mesmo commit passou. O smoke test passa a esperar até ~3 min quando a
  resposta é 429/503/sem conexão, e falha na hora com qualquer outro código (PR #236).

---

## M-067 — Alarme de CD vermelho e conferência do CD após o merge

**Data:** 23/10/2026 · **PR:** #235 · **Origem:** decisão do PO depois do deploy dev vermelho (M-066)

### Como era

- O deploy dev ficou vermelho nos merges do #224 e do #228 e ninguém viu: o merge era dado por
  entregue sem olhar os runs de CD que ele disparava, e uma falha no Actions só aparecia para quem
  abrisse a aba.

### O que mudou

- **Alarme (`alarme-cd.yml`):** ao fim de cada CD na `develop`, na `master` ou numa `release/**`,
  uma falha abre a issue `CD vermelho: <workflow> (<branch>)` (rótulo `cd-vermelho`, atribuída ao
  dono do repositório, que é notificado); falha repetida comenta na mesma issue; o primeiro verde
  do mesmo CD comenta e fecha. Cancelamentos são ignorados.
- **Regra de entrega (MANUAL §3.1, passo 5):** o merge só está entregue com os runs de CD do commit
  do merge verdes; CD vermelho é trabalho da mesma entrega.


---

## M-068 — Checkout que chega atrasado corrige a visita encerrada sem sinal

**Data:** 23/10/2026 · **PR:** #237 · **Origem:** teste de campo do PO no Hospital Regional de Ceilândia (23/10/2026)

### Como era

- O check-in automático foi feito com internet; a saída aconteceu sem rede, e o Histórico mostrou a
  visita como **GPS interrompido** com **0 min** de permanência.
- Sem internet, o aparelho para de mandar o sinal da visita. Depois de 45 min, o
  `VisitaGpsInterrompidoJob` encerra a visita com a saída no último sinal recebido, que era o próprio
  check-in (RN-06). Quando a conexão volta, o checkout guardado na fila chega com a hora real, mas a
  visita já está encerrada: o servidor responde 409 e o app descarta o item.
- Com sinal fraco (timeout, servidor sem responder ou 5xx), o checkout nem entrava na fila: só o
  erro "sem internet" era guardado. A fila também só era enviada com o app aberto.

### O que mudou

- **Backend:** o job marca a visita com `encerradaSemSinal`. O checkout que chega depois, com
  `ocorridoEm` dentro da janela de 24h e sem `gpsIndisponivel`, troca a saída do último sinal pela
  saída real, recalcula a duração e encerra como `FINALIZADA`, com `processadoEm` novo para o
  indicador do hospital ser recalculado. A troca é um update condicionado ao estado que o job
  deixou: uma segunda cópia do checkout recebe 409. Visita encerrada pelo aparelho, pela pessoa ou
  antes da regra não muda. A regra de dono (SEG-02) continua valendo.
- **App:** o checkout também vai para a fila quando o servidor não respondeu (timeout, servidor
  indisponível ou 5xx), com aviso próprio e a hora do pedido como saída quando o aparelho não
  informou outra. No reenvio, essas falhas deixam o item na fila sem gastar tentativa (antes,
  cinco timeouts seguidos descartavam o checkout); a validade de 24h da fila continua valendo.
  As tarefas de segundo plano (evento de região e leitura do acompanhamento) tentam enviar a
  fila depois de tratar o evento, no máximo uma vez a cada 2 min, sem esperar a pessoa abrir o
  app.
- Atualizados RN-06 no `Documento-Negocial-v2.1.md` e o checkout na `Especificacao-API-v2.4.md`.

### O que ficou de fora

- Check-in automático feito sem internet: a visita só existe no servidor quando a fila envia o
  check-in, e a saída depois disso não gera checkout. Fica para uma entrega própria
  (`analises/Funcionamento-Offline-App-2026-10-23.md`, pasta do projeto).
- Precisa de teste de campo: entrar com internet, sair sem rede, esperar mais de 45 min e reconectar.
  O esperado é a visita aparecer como Finalizada com o tempo real.

---

## M-069 — Crash reporting no app: os erros que ninguém via passam a chegar ao Sentry

**Data:** 28/10/2026 · **PR:** (este PR) · **Origem:** E8-07 / OPS-03, item 2 do guia de pendências de 25/10/2026

### Como era

- Nenhuma ferramenta de crash reporting no app. O crash do PR #46 e o ANR do BUG-04 só foram
  descobertos porque alguém contou, e sem a pilha de chamadas nem o modelo do aparelho.
- As tarefas de segundo plano (geofencing, sinal da visita, agendamento do feedback) tratavam a
  falha com um `console.warn`, que ninguém lê num aparelho de usuário.

### O que mudou

- **App:** `@sentry/react-native` 7.11 (versão indicada pelo Expo 55). O novo
  `src/config/monitoramento.js` liga o Sentry só quando há `EXPO_PUBLIC_SENTRY_DSN`, então dev
  local e testes seguem sem enviar nada. O `index.js` importa `src/config/iniciarMonitoramento.js`
  antes dos outros módulos do app (os `import` sobem para o topo do arquivo, e uma chamada no corpo
  só rodaria depois de `App` e do geofencing já carregados), o que cobre também o erro no
  carregamento dos módulos e o processo que o SO acorda só para a tarefa de geofencing.
- **Sem dado pessoal (LGPD art. 11):** antes de qualquer envio, o app deixa do usuário só o código
  aleatório que o Sentry cria na instalação (conta em quantos aparelhos o erro aconteceu, como diz
  a política), reduz a requisição a método e rota sem query string, apaga campos de posição,
  e-mail, nome, telefone, token e identificador do aparelho em qualquer nível e troca JWT,
  `Bearer`, e-mail e coordenada com 4 ou mais casas decimais, no texto e em número. Sem
  `sendDefaultPii`, captura de tela, replay nem tracing.
- **Erros nativos** (crash em Java/Kotlin, ANR) são montados pelo SDK nativo e não passam pelo
  `beforeSend` em JavaScript. O `LimpezaSentry.kt` aplica a mesma limpeza do lado nativo, nas duas
  filas de processamento do SDK (a comum e a do ANR da sessão anterior, lido na abertura
  seguinte); o JS o instala no `onReady` do `Sentry.init`, depois que o SDK nativo liga.
- **Erros silenciosos:** os sete `catch` que só escreviam no console nas tarefas de segundo plano
  passam a registrar o erro, com o local como tag. Não são enviados: falha de rede, item da fila
  offline, resposta HTTP de erro (5xx o backend registra, 401 é sessão vencida, e os 4xx são
  recusas de negócio esperadas, como a posição fora do geofence que a região nativa maior do
  BUG-08 provoca de propósito) e as recusas do Android que o app contorna (serviço em primeiro
  plano com o app em segundo plano no Android 12+, permissão de localização revogada). O 400 com
  campo reprovado, que é payload montado errado pelo app, continua indo. O resto gastaria a cota
  de 5 mil erros por mês do plano gratuito.
- **Build:** `android/app/build.gradle` aplica o `sentry.gradle` à mão (o projeto não usa
  `expo prebuild`), que envia o mapa de código no build de release, e só quando token, org e
  projeto estão no ambiente: faltando qualquer um, no CI ou na máquina de quem roda um release
  local, o build sai igual ao de antes. O `metro.config.js` usa o `getSentryExpoConfig`, que grava
  um Debug ID no bundle e no mapa, e o Sentry casa um com o outro sem depender de release e dist
  baterem. O `cd-mobile-apk.yml` recebe quatro secrets opcionais (`EXPO_PUBLIC_SENTRY_DSN`,
  `SENTRY_AUTH_TOKEN`, `SENTRY_ORG`, `SENTRY_PROJECT`) e o ambiente (`EXPO_PUBLIC_AMBIENTE`).
- **Política de privacidade** (`site/`, versão 1.2): Sentry como operador, a transferência
  internacional (EUA), a base legal (legítimo interesse) e o prazo de até 90 dias.

### O que ficou de fora

- Painel `admin/`: sem deploy hoje, o Sentry dele só pegaria erros de quem roda o painel na
  própria máquina. Entra quando o painel for publicado.
- Backend: o Error Reporting do Google Cloud lê as exceções do log, e depende do log estruturado
  (OPS-02, item 11 do guia).
- Validação: o E8-07 fica parcial até um erro forçado no APK de homologação aparecer no Sentry com
  a linha do código e sem dado pessoal.

---

## M-070 — Sinal e saída da visita deixam de ser recusados com a sessão vencida; entrada sem internet ganha saída

**Data:** 04/11/2026 · **PR:** (este PR) · **Origem:** teste de campo do PO no Hospital Regional de Ceilândia (29/10/2026, APK da rc.10)

### Como era

- O Histórico mostrou de novo a visita automática como **GPS interrompido** com **0 min**, já com o
  M-068 no aparelho. O PO entrou, fez login no Wi-Fi do hospital, a entrada foi registrada, e na
  saída o Wi-Fi caiu sem dados móveis; a internet voltou mais de 10 min depois.
- **Dados de homologação (consulta só leitura ao banco e aos logs do Cloud Run, 04/11/2026):** as
  visitas de 23/10 e 29/10 nesse hospital têm saída = entrada, nenhum ponto amostral e o último sinal
  igual à entrada. O check-in chegou **com internet** (201). Nenhum checkout chegou. A única chamada
  depois do check-in foi um heartbeat ~41 min depois, recusado com **403**, e logo em seguida o app
  renovou a sessão (`/auth/refresh` 200). Nos dois dias o 403 veio antes da renovação.
- **Causa do 403:** o access token dura 15 min, e o app só renovava ao receber 401. As rotas de visita
  aceitam quem não fez login (OPS-03): com o token vencido, o filtro JWT segue sem usuário e a visita
  do usuário logado responde 403 ("não é sua"), nunca 401. Sinal e checkout de toda visita
  automática com mais de 15 min, feitos sem o app aberto renovando antes, eram recusados; na fila
  offline, o checkout recusado (4xx) era descartado.
- **Também no código:** a entrada confirmada sem internet ia para a fila sem o aparelho guardar a
  visita, então a saída não gerava checkout nem o sinal saía depois que a fila entregava a entrada.
  Era a lacuna que o M-068 deixou de fora.
- Não explicado pelos dados do servidor: por que nenhum sinal chegou nos primeiros 15 min (com o
  token ainda válido). Pode ter sido a saída logo depois da entrada, já sem internet, ou o
  acompanhamento em segundo plano não ter ligado. O Sentry da rc.11 (M-069) registra
  `geofencing.acompanhamento` e `geofencing.sinalVisita` e deve responder no próximo teste.

### O que mudou (só app)

- **Renovação antes do pedido** (`core/api/apiClient.js`): o app lê o `exp` do access token e, se
  ele já venceu (ou vence em menos de 1 min) e há refresh token, renova a sessão antes de enviar.
  Vale para todos os pedidos, inclusive os das tarefas de segundo plano. Sem internet para renovar,
  o pedido falha com o erro de conexão, e o checkout vai para a fila como antes.
- **Visita provisória:** com o check-in na fila, o geofencing guarda uma visita provisória com a
  chave do item na fila e o mesmo horário dele. Ela mantém o acompanhamento ligado no modo de visita,
  então a saída é vista pelo Exit do SO ou pela posição da leitura. Não manda sinal (o servidor ainda
  não a conhece), não é apagada quando o servidor responde que não há visita ativa e some depois de
  24h, a validade da fila.
- **Saída na fila atrás da entrada:** a saída da provisória vai para a fila com o horário real
  (`ocorridoEm`), ligada à chave da entrada. O `SincronizacaoOffline` envia o check-in, grava o
  número devolvido na saída que o espera (também no disco) e envia a saída logo em seguida. Entrada
  recusada leva a saída junto. Sem a entrada na fila, a saída só usa a visita aberta da mesma
  unidade que começou antes dela.
- **Geofencing avisado:** com a pessoa ainda no hospital, a provisória ganha o número da visita e
  passa a mandar sinal; com a saída já na fila, é esquecida; a saída entregue agenda o convite de
  feedback com a duração do servidor.
- **Uma chave por entrada** na fila (`checkin:<hospital>:<instante>`) e **fila em série** (leituras e
  escritas em disco uma de cada vez).
- Backend sem mudança.

### O que ficou de fora

- O backend continua respondendo 403, e não 401, a um token vencido numa rota pública de visita. Com
  a renovação antes do pedido o app não depende mais disso; responder 401 quando há cabeçalho
  `Authorization` inválido é uma melhoria possível do lado do servidor.
- Sinal da visita sem internet continua sem fila: a saída com o horário real já corrige a visita que
  o job encerrou (M-068). Caso que sobra: mais de 45 min no hospital sem internet e reconectar ainda
  lá dentro (o primeiro sinal recebe 409 e o app esquece a visita).
- Precisa de teste de campo com o APK novo: visita automática de mais de 15 min com o app fechado,
  saída sem internet e reconexão depois. O esperado é a visita como Finalizada com o tempo real.

---

## M-071 — Mapa volta para MapLibre, sem cobrança por usuário ativo

**Data:** 09/11/2026 · **PR:** (este PR) · **Origem:** pedido do PO; decisão D3 do `Plano-Escala-Infraestrutura-DF-v1.0` e P6 da `Analise-Escalabilidade-Seguranca-DF-v1.0`

### Como era

- O mapa do app usava `@rnmapbox/maps` v10 com o estilo `Street` da conta Mapbox, e a Web usava
  `mapbox-gl` v2 atrás do adaptador `utils/mapkit`. O Mapbox cobra por usuário ativo do SDK: na
  conta do plano de escala, +~US$ 500/mês na fase P2 e +~US$ 4.700/mês na P4, mais que todo o resto
  da infraestrutura somado.
- O build dependia do Maven privado da Mapbox em `android/build.gradle` e do segredo
  `EXPO_PUBLIC_MAPBOX_TOKEN`. Sem o token o APK saía com o mapa em branco.
- A Web criava o mapa com `attributionControl: false`.

### O que mudou (só app e pipeline do APK)

- **Bibliotecas:** `@maplibre/maplibre-react-native` v11 (Fabric, SDK nativo no Maven Central, sem
  token) e `maplibre-gl` v5 na Web. A v5 e não a 6: a 6 é só ESM e carrega o worker por
  `import.meta.url`, que o bundler Web do Metro não resolve.
- **Tiles:** estilo vetorial Liberty do OpenFreeMap (`src/utils/mapStyle.js`, `MAP_STYLE`), gratuito,
  sem chave e sem limite de acessos, mas sem SLA. Se o provedor cair, o mapa fica sem fundo e
  marcadores, geofences e lista seguem funcionando. `mapStyle.web.js` deixou de existir: sem token,
  o arquivo é o mesmo nas duas plataformas.
- **Adaptador nativo** (`src/utils/mapkit/index.js`): a v11 renomeou a API (`Map`, `GeoJSONSource`,
  `Layer`, `Marker`, câmera por `setStop`). O adaptador mantém o que as telas usam (`MapView`,
  `Camera.setCamera`/`fitBounds`, `ShapeSource`, `FillLayer`, `LineLayer`, `MarkerView`), então
  GeoLocalizacaoScreen e HospitalDetalheScreen só trocam o nome da constante do estilo. A câmera
  entra pela posição inicial e só se move com um centro ou zoom NOVO nas props, para uma leitura de
  GPS não desfazer o zoom do usuário. Falha do módulo nativo vira aviso no console, não exceção.
- **Atribuição:** ligada nos dois lados (OpenStreetMap/OpenMapTiles, exigida pelo provedor). Na Web
  fica compacta, aberta no começo e recolhida ao mexer no mapa.
- **Build e CI:** sai o Maven privado da Mapbox do `android/build.gradle`. Sai
  `EXPO_PUBLIC_MAPBOX_TOKEN` do `cd-mobile-apk.yml` e da tabela de secrets do MANUAL (§4.3). O
  AndroidManifest versionado não muda: a biblioteca só declara `INTERNET` e localização, que o app
  já tem.
- **Testes:** novo `mapkit.test.js` com o contrato do adaptador nativo (conversão da câmera,
  `fitBounds` em `[oeste, sul, leste, norte]`, toque com `features`, `paint` das camadas). As telas
  passam a mockar o próprio `utils/mapkit`, não a biblioteca.
- **Validado na Web** (export do Expo + Playwright, API e estilo simulados porque o proxy da nuvem
  não alcança o OpenFreeMap): marcadores, toque abrindo o card, filtro de 1 km sem zoom máximo
  (M-064), geofence no Detalhe do Hospital e atribuição.

### O que ficou de fora

- **Teste no aparelho:** o APK DEV precisa ser conferido em campo (mapa com tiles reais, toque no
  geofence, marcadores, voltar do detalhe). A API nativa da v11 só roda no aparelho.
- **PMTiles próprio:** antes da fase P2, servir um recorte do DF pelo saudemonitor.dev (Cloudflare
  R2) e trocar só a URL de `MAP_STYLE`. O MapLibre nativo lê `pmtiles://` desde a 11.7 (a
  biblioteca traz a 13.6.1); na Web é preciso registrar o protocolo com o pacote `pmtiles`.
- O segredo `EXPO_PUBLIC_MAPBOX_TOKEN` pode ser apagado do repositório depois do merge, e a conta
  Mapbox encerrada.

---

## M-072 — Teste do teto por IP deixa de falhar na virada do minuto

**Data:** 09/11/2026 · **PR:** (este PR) · **Origem:** CI do PR #246 (promoção da v1.0.0-rc.12)

### Como era

- O job Backend do PR #246 falhou em `RateLimitFilterTest.tetoPorIpBarraQuemTrocaDeInstalacaoACadaChamada`
  e passou ao ser executado de novo, sem mudança de código.
- O `RateLimitService` conta numa janela fixa de 1 minuto alinhada ao relógio do sistema
  (`System.currentTimeMillis()`). O teste faz 100 chamadas aceitas e espera 429 na 101ª. No CI as
  chamadas levaram segundos e atravessaram a virada do minuto (a falha é das 19:35:00): o contador
  zerou e a 101ª passou.

### O que mudou (só backend, sem mudança de comportamento em produção)

- `RateLimitService` recebe o relógio em milissegundos (`LongSupplier`) por um construtor de pacote.
  O construtor público, o que o Spring usa, passa `System::currentTimeMillis`, como antes.
- O `RateLimitFilterTest` inteiro usa um relógio parado (`RELOGIO_PARADO`): os outros testes com 60 a 100 chamadas pelo MockMvc tinham o mesmo risco.
- Novo teste `contadorRecomecaQuandoAJanelaDeUmMinutoVira`: com o relógio no último milissegundo da
  janela, a 11ª chamada de autenticação é barrada; um milissegundo depois, volta a passar.
## M-073 — Painel admin sem token no `sessionStorage`: refresh em cookie `HttpOnly` (ADR-013, SEG-05)

**Data:** 05/11/2026 · **PR:** (este PR) · **Origem:** ADR-013 (aceito pelo PO em 25/09/2026) e gap SEG-05 da Análise de Escalabilidade e Segurança

### Como era

- O painel guardava access e refresh token no `sessionStorage` (`token-storage.ts`). Um XSS no
  painel lia os dois e, com o refresh de 30 dias, mantinha a sessão de um administrador, que edita
  hospitais e geofences.
- O painel usava o login e o refresh do app, com o refresh no corpo, e o logout do painel só
  limpava a aba: o refresh não era revogado no servidor.

### O que mudou

- **Backend:** rotas novas só do painel, `POST /api/v1/auth/painel/login`, `/refresh` e `/logout`.
  O login aceita só `ADMIN` (conta de outro papel recebe o mesmo 401 de senha errada). O refresh
  sai só no cookie `__Host-painel_refresh` (`Secure`, `HttpOnly`, `SameSite=Strict`, `Path=/`,
  `Max-Age` de 30 dias), com a mesma rotação e blacklist por `jti` do app; o logout revoga e apaga
  o cookie. Contrato do app sem mudança.
- **CSRF:** o `PainelCsrfFilter` exige nessas rotas o `Origin` exatamente igual ao do painel e
  `X-Requested-With: painel` (403 sem eles). Antes não havia rota que lesse cookie, e o comentário
  do `SecurityConfig` já avisava que a defesa CSRF seria obrigatória quando houvesse.
- **CORS:** credenciais só em `/api/v1/auth/painel/**` e só para a origem do painel, nova
  propriedade `app.cors.painel-origin` (`APP_CORS_PAINEL_ORIGIN`), conferida no startup (uma
  origem exata, sem `*`).
- **Painel:** access token só em memória (signal), só o usuário no `sessionStorage`, as chaves de
  token antigas apagadas ao abrir; o guard recupera a sessão pelo cookie ao abrir ou recarregar a
  aba; o interceptor deixa de ler refresh do storage e renova uma vez em 401; o logout revoga no
  servidor.

### O que ficou de fora

- **Funcionamento em produção depende do domínio próprio da API** e do painel publicado no mesmo
  site. `run.app` é sufixo público: com `SameSite=Strict`, o navegador não guarda o cookie entre
  dois serviços do Cloud Run, nem entre `localhost:4200` e a API de dev. Até lá o painel faz login,
  mas volta ao login ao recarregar a aba e quando o access token de 15 min vence.
- CSP estrita no painel (citada no SEG-05) não entrou: o painel ainda não tem hospedagem onde
  definir os cabeçalhos.

---

## M-074 — Projeto passa a se chamar Pulseira Verde

**Data:** 11/11/2026 · **PR:** (este PR) · **Origem:** pedido do PO em 11/11/2026

### Como era

- O app, o painel, o site e a documentação usavam o nome "Radar Saúde". A marca RADAR SAÚDE é
  registro em vigor de terceiro no INPI (nº 928495230, classe 42, software), e o domínio
  radarsaude.com.br é da mesma empresa. Lançar com esse nome expunha o app a notificação e a pedido
  de remoção na loja.

### O que mudou

- **Nome de exibição** trocado para "Pulseira Verde" (a cor da triagem de UPA e pronto-socorro
  para casos leves, o público do app) no app (nome do aparelho por flavor DEV/HML/prod, telas de
  login, recuperação de senha, confirmação de e-mail, atualização obrigatória, privacidade, perfil,
  título da notificação e aviso de localização em segundo plano), no painel admin, na mensagem de
  manutenção do backend, nas páginas do site `saudemonitor.dev`, nos títulos das GitHub Releases,
  nos nomes de projeto do Sonar, no `perf/` e na documentação ativa. O nome é tratado no feminino
  ("a Pulseira Verde").
- **Sem mudança técnica:** pacote Android `com.gabrielvogado.saudemonitor`, pacote Java
  `br.com.saude_monitor`, coleções do Mongo, serviços do Cloud Run, domínio `saudemonitor.dev`,
  Worker `radar-saude-site`, nome do arquivo `logo-radar-saude.png` e o domínio fictício
  `radarsaude.invalid` da massa de dados. Trocá-los não muda nada para o usuário e quebraria
  deploys e vínculos.
- Registros históricos (homologações já publicadas, entradas antigas deste histórico, relatório de
  desempenho de 23/09 e revisões antigas do índice) ficam com o nome da época.

### O que ficou de fora

- Ícone e logo continuam os atuais (pin com cruz); trocar para uma pulseira é decisão de design.
- Registro do domínio pulseiraverde.com.br e depósito da marca no INPI (classes 9, 42 e 44) são
  passos do PO. Pesquisa de disponibilidade em 11/11/2026: nenhum processo no INPI, .com.br e
  .dev livres, nenhum app com o nome na Play.
- O site precisa ser republicado (wrangler) para o novo nome aparecer em `saudemonitor.dev`.

---

## M-075 — Fila offline enviada com o app fechado, a cada ~15 min

**Data:** 11/11/2026 · **PR:** (este PR) · **Origem:** decisão do PO em 04/11/2026 (PR separado do
M-070, depois do teste de campo), liberada em 11/11/2026 com o teste de campo do M-070 positivo

### Como era

- A fila offline (check-in e checkout guardados sem internet) só saía com o app aberto, na volta da
  conexão com o app em uso, ou quando o SO acordava o app para o geofencing (entrada, saída ou
  leitura do acompanhamento, M-068).
- Depois que a visita termina, o acompanhamento desliga. Quem saía do hospital sem internet e não
  passava perto de outro ponto monitorado ficava com a saída guardada no aparelho até abrir o app; a
  visita aparecia como GPS interrompido até lá.

### O que mudou (só app)

- Nova tarefa de segundo plano `saude-monitor-envio-fila` (`services/EnvioFilaSegundoPlano.js`,
  dependência `expo-background-task`, que usa o WorkManager no Android e o BGTaskScheduler no iOS).
  O SO a executa a cada ~15 min (o mínimo do Android), podendo atrasar para poupar bateria.
- Com a fila vazia, a rodada só lê o armazenamento local e termina, sem rede. Com itens, chama a
  mesma sincronização do app aberto (`SincronizacaoOffline`), então a renovação do token (M-070), a
  ordem entrada antes da saída e o aviso ao geofencing valem igual.
- A tarefa é definida no carregamento do bundle (`index.js`, depois do geofencing) e registrada uma
  vez; as aberturas seguintes não a registram de novo, para não reiniciar o intervalo. No navegador
  não existe. Falhas vão para o Sentry com `fila.segundoPlano` e `fila.registroSegundoPlano`.
- **Nativo sem prebuild:** o APK é gerado do `frontend/android/` versionado. O módulo entra pelo
  autolinking do Expo no build do Gradle, e o manifesto do WorkManager é fundido pela própria
  biblioteca; nada foi editado à mão no `AndroidManifest.xml`. O plugin no `app.json` só vale para o
  iOS (modo `processing` no `Info.plist`) quando houver build iOS.

### O que ficou de fora

- Sinal da visita sem internet continua sem fila (ver M-070).
- Precisa de teste no aparelho com o APK de desenvolvimento: sair do hospital sem internet, fechar o
  app, recuperar a internet longe de outro hospital e, sem abrir o app, conferir no painel ou no
  banco que a visita fechou com o horário real em até ~15 a 30 min.

---

## M-076 — Chave do JWT com rotação por `kid` (SEG-04)

**Data:** 11/11/2026 · **PR:** (este PR) · **Origem:** SEG-04 da Análise de Escalabilidade, Segurança e Custo (item 8 das pendências do guia técnico de 25/10/2026)

### Como era

- Todos os tokens (access de 15 min e refresh de 30 dias) eram assinados com uma chave só
  (`JWT_SECRET`), sem identificador no cabeçalho (`JwtService`: `Keys.hmacShaKeyFor(secret)`).
- Se a chave vazasse, dava para fabricar token de qualquer conta, inclusive admin. Trocar a chave
  invalidava todas as sessões de uma vez, então na prática ela nunca seria trocada.

### O que mudou (só backend)

- **Chaves com `kid`:** `JwtProperties` ganha `chaves` (`JWT_CHAVES`, JSON `{"kid": "segredo"}`) e
  `chaveAtiva` (`JWT_CHAVE_ATIVA`). O token novo leva no cabeçalho o `kid` da chave ativa; a
  validação escolhe a chave pelo `kid` (`ChavesJwt`, um `keyLocator` do jjwt) e aceita as chaves
  antigas ainda publicadas. `kid` desconhecido é token inválido, mesmo com assinatura de outra chave
  conhecida.
- **Transição:** `JWT_SECRET` vira a chave legada, sem `kid`. Ela assina enquanto não houver chave
  ativa (o comportamento de antes, que continua valendo nos ambientes até a primeira rotação) e
  valida os tokens sem `kid`. Sem ela configurada, token sem `kid` é recusado.
- **Boot:** chave com menos de 32 bytes, JSON inválido, `kid` fora de `[A-Za-z0-9._-]{1,64}`, chave
  ativa fora do mapa ou nenhuma chave para assinar derrubam a aplicação, como no SEG-07. As
  mensagens citam o `kid`, nunca o segredo. As chaves chegam como texto JSON, e não como mapa no
  bind do Spring, porque a falha de conversão do bind imprime o valor (com os segredos) no log.
- **Procedimento** em `deploy/google/README.md`: publicar a chave nova sem ativar, ativar no deploy
  seguinte, retirar a antiga depois de 30 dias (a validade do refresh).
- HMAC continua: assimétrico (RS256/ES256) só faz falta quando alguém além do próprio backend
  validar os tokens (opção B da análise).

### O que ficou de fora

- A primeira rotação nos ambientes: criar `JWT_CHAVES` e `JWT_CHAVE_ATIVA` (com os sufixos `_HOM` e
  `_PROD`) no Secret Manager e incluir as linhas no `cd-backend-google.yml`. Incluir antes de os
  secrets existirem derrubaria o deploy.
- Retirar a chave legada: depois de 30 dias com chave ativa em todos os ambientes, um PR que tira
  `JWT_SECRET` do workflow e o valor padrão de desenvolvimento de `app.jwt.secret`.

---

## M-077 — Um repositório por área na conta devpointinnovations

**Data:** 29/10/2026 (cópia inicial) e 16/11/2026 (sincronização) · **PRs:** painel-admin-frontend #1, radar-saude-backend #1, radar-saude-mobile #1 e o PR deste registro no radar-saude-docs · **Origem:** pedido do PO ("cada setor terá seu repositório próprio")

### Como era

- Um monorepo (`GabrielVogado/saude-monitor`) com app, painel, backend, documentação e site.
  Cada PR rodava o CI das três áreas de código, e um merge na `master` gerava uma rc única com
  o APK e o backend de homologação juntos.

### O que mudou

- Quatro repositórios públicos em devpointinnovations, com o histórico de cada pasta preservado
  (`develop`, `master` e as tags `v1.0.0-rc.1` a `rc.16`) e os commits antigos do Claude
  reescritos no nome do PO, sem as linhas de sessão.
- A sincronização de 16/11 repetiu o mesmo filtro da cópia de 29/10 sobre o monorepo atual: a
  rc.10 gerada de novo tem o mesmo hash da que já estava em cada repositório, então a `develop`,
  a `master` e as tags rc.11 a rc.16 entraram por fast-forward, sem reescrever nada publicado.
- CI por área, trava de contagem com uma área só e rulesets exigindo o check da área.
- Homologação por repositório: rc do backend a partir do `build.gradle` (`version = '1.0.0'`),
  rc do app a partir do `app.json`; backend promovido antes do app quando há dependência.
- SonarQube Cloud na organização devpointinnovations; WIF do Google Cloud com o repositório
  novo do backend.
- Registro completo em `10-git-flow/Migracao-Repositorios-devpointinnovations-2026-10-29.md`.

### O que ficou de fora

- Passos de conta do PO: segredos do Actions, projetos no SonarQube Cloud, comandos `gcloud`
  do WIF, rulesets, Code Scanning.
- Enquanto o monorepo continuar sendo o repositório ativo, cada merge nele precisa de uma nova
  sincronização para chegar aos repositórios da org.
- Releases com os APKs das rc 1 a 16, issues e PRs ficam no repositório antigo.
- Os documentos antigos continuam citando `frontend/`, `backend/` e PRs `#N` do monorepo; a
  nota do índice explica a correspondência em vez de reescrever cada caminho.

---

## M-078 — Depois da migração: nomes Pulseira Verde, recorte do Sonar e Sentry fora do APK

**Data:** 16/11/2026 (PRs) e 18/11/2026 (registro) · **PRs:** pulseira-verde-backend #4 e #5,
pulseira-verde-mobile #4 e #5, pulseira-verde-admin #3 e #4, pulseira-verde-docs #3 e o PR deste
registro · **Origem:** ajustes que vieram depois do M-077, com os repositórios já em uso

### Como era

- O M-077 registrou os repositórios com os nomes `radar-saude-mobile`, `radar-saude-backend`,
  `radar-saude-docs` e `painel-admin-frontend`.
- No monorepo o Sonar analisava só a pasta da área. Na raiz de cada repositório novo entraram
  também `.github/`, `deploy/` e `perf/` (backend), e a organização devpointinnovations usa o
  escopo novo do Sonar, que ignora `sonar.sources` e analisa o projeto inteiro.

### O que mudou

- **Nomes (16/11, backend #5, mobile #5, admin #4, docs #3):** os quatro repositórios passam a
  `pulseira-verde-mobile`, `pulseira-verde-backend`, `pulseira-verde-admin` e
  `pulseira-verde-docs`. README, workflows, `deploy/google/` e os documentos do git-flow foram
  atualizados; o GitHub redireciona os endereços antigos. As chaves dos projetos no SonarQube
  Cloud continuam as antigas (só o nome exibido mudou) e o APK passa a se chamar
  `pulseira-verde-hom-X.Y.Z-rc.N.apk` a partir da rc.18. Registros de rcs anteriores ficam com os
  nomes da época.
- **Recorte do Sonar (16/11, backend #4, mobile #4, admin #3):** no backend, `sonar.exclusions`
  tira `.github/**`, `deploy/**` e `perf/**` da análise (`build.gradle`); no mobile e no admin o
  recorte passa de `sonar.sources` para `sonar.inclusions` (`sonar-project.properties`).
- **Sentry fora do APK (achado em 17/11):** o log do "Build do APK" da `develop` do
  pulseira-verde-mobile de 16/11 mostrou vazios os quatro segredos do Sentry
  (`EXPO_PUBLIC_SENTRY_DSN`, `SENTRY_AUTH_TOKEN`, `SENTRY_ORG`, `SENTRY_PROJECT`). Eles são
  opcionais no `cd-mobile-apk.yml`, então o build passa verde e o APK sai sem crash reporting e
  sem o mapa de código. O recadastro dos segredos no repositório novo está com o time.

### Verificação

- `develop` dos três repositórios de código no merge dos PRs acima (lido no GitHub Actions em
  18/11): CI verde no backend (#4 e #5), no mobile (#5) e no admin (#3 e #4); CD do backend no
  Cloud Run verde no #4 e no #5; CD do APK dev verde no #5 do mobile.
- Sentry: até 18/11, 12:20 UTC, o último "Build do APK" do mobile é o de 16/11, anterior ao
  recadastro. **Ainda não medido** que os segredos foram preenchidos.

### O que ficou de fora

- Confirmar o Sentry no próximo build do APK: no log do passo "Build do APK" os quatro segredos
  devem aparecer como `***`. Enquanto isso, o E8-07 continua 🟡 Parcial no De-Para, sem mudança,
  e o critério dele (erro forçado no APK de homologação aparecer no Sentry) depende disso.
- As chaves dos projetos no SonarQube Cloud continuam com os nomes antigos; trocar é decisão do
  PO.

---

## Plano — Liberação dos mapas por região (sem código, sem número M)

**Data:** 21 e 22/11/2026 (merge em 22/11/2026, 21:00 BRT) · **Origem:** pedido direto do PO ·
**PR:** pulseira-verde-docs #5

- Entrou só o plano [`Plano-Liberacao-Mapas-por-Regiao-v1.0.md`](../02-arquitetura-tecnica/Plano-Liberacao-Mapas-por-Regiao-v1.0.md)
  e o ADR-018 (proposto) em `08-analise tecnica/adrs.md`: o app passa a ser liberado por região,
  UF, município ou área em círculo, vale a regra mais específica e o padrão é fechado.
- Decisões do PO de 22/11/2026: começar pelo Pedregal (Novo Gama), depois o DF, com o DF
  desligável no painel e o liga/desliga de cada estabelecimento por região.
- Fica sem número M porque não houve entrega: a melhoria nasce quando os PRs de backend, painel
  e app forem feitos. Por isso também não entrou no De-Para.

---

## M-079 — Layout novo do app e funcionamento offline total

**Data:** 21 a 23/11/2026 · **Origem:** pedido direto do PO (migrar o app para o layout novo, um
fluxo de tela por branch, e o app funcionar sem internet enviando os dados quando a rede voltar)
· **PRs (pulseira-verde-mobile):** #6, #9, #10, #11, #7 e #8

### Contexto

- O layout novo é a proposta Open Design aprovada pelo PO, com o logo B escolhido em 16/11.
- Antes dele, o app usava a paleta azul e a navegação Início/Hospitais/Mapa/Perfil.
- A fila offline (OPS-05) cobria só check-in e checkout automáticos. Sem rede, o check-in
  manual e o "Não estou aqui" ficavam pausados em memória e nunca chegavam à fila. A avaliação
  e o consentimento se perdiam.

### O que mudou

- **#6, fundação:** paleta verde nos tokens (primária `#0B6B4F`) e tab bar Início, Ranking,
  Visitas e Perfil, com uma pilha por aba. A tela de apresentação antiga saiu.
- **#9, Início e visita:** busca, filtros e cards novos em "Perto de você", aviso da visita no
  topo e a tela "Visita em andamento". O checkout manual foi centralizado em
  `useEncerrarVisitaManual`.
- **#10, hospital e avaliação:** detalhe com nota, espera, Como chegar, Ligar, E-mail e
  "Estou aqui agora". O check-in manual tem as regras num hook só, `useCheckinNoHospital`. A
  avaliação ganhou barra de etapas, "Pular" e um rodapé sobre o anonimato.
- **#11, Visitas, Ranking e Perfil:** Ranking por melhor nota ou menor espera, Suas visitas com
  a nota de cada visita, Perfil em grupos e selo de avaliações pendentes na aba Visitas.
- **#7, offline total:**
  - O cache do TanStack Query fica gravado no aparelho.
  - As consultas rodam em `offlineFirst` e as mutações em `always`.
  - Avaliação, edição de avaliação, sugestão de hospital e consentimento vão para a fila offline
    (`envioComFila`), com chave por item para a versão nova substituir a antiga.
  - Um aviso de conexão aparece acima das abas.
  - Não houve mudança no backend, que já era idempotente.
- **#8, onboarding:**
  - Apresentação de 3 telas na primeira abertura, com o motivo antes de cada pedido de
    permissão.
  - Antes do fim da apresentação, o geofencing só confere a permissão, sem abrir o pedido do
    sistema.
- **Como funciona:** o Perfil reabre a apresentação, que volta ao Perfil ao terminar (PR #12,
  depois do #8).

### Verificação

- `develop` em 1489a11, depois do merge dos seis PRs: 71 suítes e 932 testes passando.
- SonarQube Cloud aprovado nos seis PRs, com 94,8% a 100% de cobertura no código novo.
- No #8, o Sonar apontou a regra S9383 (promessa sem tratamento em `App.js`), corrigida antes do
  merge.
- Todos os commits saíram assinados pelo desktop do PO.

### O que ficou de fora

- Diferenças em relação ao desenho, decididas na migração:
  - O mapa fica a um toque, não atrás de uma lista arrastável.
  - O anel dos minutos é um círculo inteiro.
  - "Não estou neste hospital" aparece só no check-in manual.
  - "Como as pessoas avaliaram" não entrou: a API não tem nota por dimensão.
  - A avaliação mantém as etapas agrupadas, em vez de uma pergunta por tela.
- Sem rede continuam fora: login, cadastro, recuperação de senha, exportação e exclusão de
  conta. O mapa mostra só os blocos já vistos.
- Ícone e splash com a arte final do logo B.
- Homologação rc.18, que fica com o PO.

---

## M-080 — Início, ícone e fonte alinhados ao design aprovado

**Data:** 23/11/2026 · **Origem:** pedido direto do PO, com capturas da rc.18 ("o design está fora
do escopo do Open Design") e a imagem do Início esperado · **PRs (pulseira-verde-mobile):**
#14 (feature/layout-alinhamento-design) e #15 (bugfix/cobertura-sonar-layout)

### Contexto

- Na rc.18 o ícone do app ainda era o pin azul antigo, e o Início mostrava só busca, chips e
  cards com botão Check-in, sem o mapa do topo do desenho.
- Decisão do PO (23/11/2026), "seguir o design à risca": o card do Início perde o botão Check-in
  (o check-in manual fica no detalhe, em "Estou aqui agora") e o chip "Até 5 km" entra no lugar
  de Filantrópico.

### O que mudou

- **Ícone e abertura:** logo B (pin branco com cruz sobre o verde `#0B6B4F`) no ícone, no ícone
  adaptativo, no monocromático e na abertura. A arte é gerada por `assets/icon-src/gerar_icone.js`.
- **Fonte:** Inter em todo o app, com os pesos 400 a 800.
- **Início:**
  - Mapa no topo com a nota de cada hospital num pin (o de melhor nota em verde) e a posição da
    pessoa. Tocar no mapa abre o mapa completo; o mapa do Início não recebe gestos (BUG-04).
  - Busca flutuante com o avatar, que abre o Perfil.
  - Folha "Perto de você" com "Ver ranking" e os chips Todos, Público, Privado e Até 5 km.
  - Com GPS, a lista vai do mais perto ao mais longe e o card mostra a distância. Sem GPS, segue
    a ordem do catálogo, e "Até 5 km" pede a localização.
  - Card: tipo, distância ou "você está aqui", estrelas, nota, avaliações e espera.
- **Detalhe:** botão Compartilhar no topo.
- **Tempos:** "45 min" e "1 h 30" no lugar dos formatos anteriores.
- **Sonar (PR #15):** depois do merge do #14, a cobertura do código novo ficou em 80,2%, abaixo
  dos 90%, por causa das linhas de `assets/icon-src/gerar_icone.js`, um script de uso único que
  gera a arte do ícone e não roda no app. O #15 pôs `assets/icon-src/**` em
  `sonar.coverage.exclusions` e somou 2 testes: hospital sem coordenada vai para o fim da lista,
  e Compartilhar funciona sem nota.

### Verificação

- 73 suítes e 942 testes passando; cobertura do código alterado em 100%. O PR #15 tirou o gerador
  do ícone da conta do Sonar e somou 2 testes.
- Testes novos: mapa do Início, filtro de 5 km com e sem GPS, avatar, Compartilhar e o hook de
  check-in do detalhe (`useCheckinNoHospital`), que antes só era coberto pela lista do Início.

### O que ficou de fora

- "Como as pessoas avaliaram", com uma barra por dimensão: a API de indicadores não devolve
  nota por dimensão. Fica para um PR de backend.
- No Ranking, a pílula do estado e o chip UPA: o filtro de tipo da API é só a natureza.

## M-081 — Uma só visita ativa por pessoa, garantida pelo banco

**Data:** 23/11/2026 · **Origem:** risco P1 (R2) da auditoria de arquitetura de 23/11/2026
([Auditoria-Arquitetura-Padroes-v1.0.md](../08-analise%20tecnica/Auditoria-Arquitetura-Padroes-v1.0.md)
§4.4 e §8), por pedido direto do PO · **PR (pulseira-verde-backend):** #6
(bugfix/checkin-visita-ativa-unica)

### Contexto

- O check-in lia a visita ativa da pessoa e só depois gravava a nova. Dois pedidos ao mesmo
  tempo (geofence, fila offline e toque manual) podiam passar os dois pela leitura vazia e
  gravar duas visitas ativas para a mesma pessoa.
- O banco não tinha nada que impedisse isso: nenhum índice único sobre a visita ativa.

### O que mudou

- **Dois índices únicos parciais** na coleção `visitas`, só para status `EM_ATENDIMENTO` e
  `SUSPEITA`:
  - `uk_visita_ativa_usuario`: um por `usuarioId` (visita logada);
  - `uk_visita_ativa_dispositivo`: um por `dispositivoId`, só na visita anônima. A visita
    logada também guarda o aparelho, e o mesmo aparelho pode trocar de conta; a visita
    anonimizada na exclusão de conta perde o aparelho e fica fora do índice.
- **Check-in que perde a corrida:** o banco recusa a gravação (`DuplicateKeyException`) e o
  check-in devolve a visita que venceu, como a idempotência que já existia (HTTP 200 no mesmo
  hospital, 409 em outro).
- **Migração segura no startup** (`VisitaAtivaUnicaRunner`): os índices não ficam em
  `@CompoundIndex`, porque o auto-index do Spring Data roda antes de qualquer migração e
  derrubaria o deploy se o banco já tivesse duplicadas. O runner primeiro encerra as
  duplicadas antigas como `EXPIRADA` (fica a de entrada mais recente; `EXPIRADA` não entra no
  indicador), depois cria os índices. Se a criação falhar, registra erro e tenta de novo no
  próximo boot, sem derrubar o serviço.
- O runner tenta até 3 vezes (limpeza e criação), caso um check-in duplicado caia no meio.
- Filtro parcial com `$in` e `usuarioId: null` conferido no MongoDB 7.0 (o mesmo dos testes e
  do Percona local).

### Verificação

- Teste de integração contra MongoDB real (Testcontainers): 12 check-ins simultâneos do mesmo
  usuário e do mesmo aparelho anônimo geram uma só visita ativa, e todos recebem a mesma; o
  banco recusa a segunda visita ativa e aceita uma nova depois da anterior encerrada; o mesmo
  aparelho pode ter uma visita anônima e uma logada; o runner expira a duplicada antiga,
  mantém a recente e cria os dois índices.
- Testes unitários do check-in que perde a corrida: devolve a vencedora, dá 409 se a vencedora
  for de outro hospital e 409 se ela já tiver sido encerrada.

### O que ficou de fora

- Check-in anônimo num aparelho que tem visita logada ativa continua lendo a visita pelo
  aparelho (comportamento anterior, não tocado aqui).

## M-082 — Teste de arquitetura impede novos ciclos e acessos diretos entre módulos

**Data:** 23/11/2026 · **Origem:** risco P2 (R3) da auditoria de arquitetura de 23/11/2026
([Auditoria-Arquitetura-Padroes-v1.0.md](../08-analise%20tecnica/Auditoria-Arquitetura-Padroes-v1.0.md)
§4.2 e §8), por pedido direto do PO · **PR (pulseira-verde-backend):** #7
(feature/teste-arquitetura-modulos)

### Contexto

- Os módulos de `br.com.saude_monitor.api` formavam ciclos (`auth ⇄ user`, `feedback ⇄ visita`,
  `feedback ⇄ indicador`, `hospital ⇄ indicador`, `config ⇄ user/visita`) e os serviços liam
  `repository` e `document` de outro módulo. Nada no CI impedia mais um.

### O que mudou

- **`ArquiteturaModulosTest`** (ArchUnit 1.4.1, só `testImplementation`) com três regras sobre os
  módulos de primeiro nível: sem ciclos entre módulos; classes de `repository` só usadas pelo
  próprio módulo; o mesmo para `document`.
- **Exceções congeladas** com `FreezingArchRule` em `src/test/resources/archunit_store/`, no
  estado de 23/11/2026: 28 arestas de ciclo, 42 usos de `repository` alheio e 221 usos de
  `document` alheio. O arquivo só deve encolher. `archunit.properties` trava
  `allowStoreCreation=false` e `refreeze=false`: o CI nunca cria nem atualiza exceção em
  silêncio, e violação nova deixa o teste vermelho.
- **ArchUnit e não Spring Modulith:** `ApplicationModules.verify()` pede declarar módulos e,
  na prática, reorganizar pacotes. Com ArchUnit nada muda na estrutura e a lista de exceções
  vira um arquivo versionado e explícito.
- **Regra de ciclos própria, no lugar de `slices().beFreeOfCycles()`:** a descrição dos ciclos
  que o ArchUnit gera muda a cada execução (o store de 6.125 linhas já falhou na segunda
  rodada). A regra própria dá uma violação por aresta de módulo que fecha ciclo, estável entre
  execuções.

### Verificação

- Suíte local: 616 testes, 0 falhas, `jacocoTestCoverageVerification` aprovada. Uma violação
  nova introduzida de propósito derrubou o teste, e foi desfeita. Checks do PR: Backend
  (Spring Boot), SonarCloud, CodeQL e a trava de contagem de testes passaram.

### O que ficou de fora

- Nenhuma mudança em código de produção; as exceções antigas continuam (ver M-083).

---

## M-083 — Fachadas de consulta no lugar de repository de outro módulo

**Data:** 23/11/2026 · **Origem:** risco P2 (R3) da auditoria de arquitetura, segunda etapa, por
pedido direto do PO · **PR (pulseira-verde-backend):** #8
(feature/fachadas-consulta-modulos)

### Contexto

- Depois do M-082, 42 usos de `repository` de outro módulo estavam congelados como exceção:
  `AuthServiceImpl`, `CustomUserDetailsService` e `AutenticacaoHelper` liam o `UserRepository`;
  `FeedbackServiceImpl` e `IndicadorServiceImpl` liam `VisitaRepository`, `HospitalRepository` e
  `FeedbackRepository`; `VisitaServiceImpl` lia o `HospitalRepository`.

### O que mudou

- **Quatro fachadas finas** no pacote `service` do módulo dono, que só delegam ao repository do
  próprio módulo, com os métodos que os chamadores já usavam: `HospitalConsulta`,
  `VisitaConsulta`, `FeedbackConsulta` e `UsuarioConsulta`. `UsuarioConsulta` também expõe
  `save`, porque o auth grava senha e confirmação de e-mail; é só delegação.
- Os seis serviços só trocaram o tipo e o nome do campo. Nenhum endpoint, DTO, evento ou
  comportamento mudou, e o cache do usuário autenticado ficou como estava.
- **Exceções antes → depois:** `repository` de outro módulo 42 → **0** (o arquivo do store ficou
  vazio, só com remoções); `document` de outro módulo 221 → 221; ciclos 28 arestas → 28.

### Verificação

- Testes unitários passaram a mockar as fachadas, sem remover nem desabilitar nenhum. A trava de
  contagem de testes exigiu mais testes (base 616, PR 616), e entraram 12 testes de delegação,
  um por método das fachadas. Suíte local: 616 testes e 0 falhas antes dos novos 12; checks do
  PR todos verdes depois: Backend (Spring Boot), SonarCloud, CodeQL e trava de contagem.

### O que ficou de fora

- Os 221 usos de `document` de outro módulo e os 28 ciclos seguem como exceção conhecida. Os
  ciclos dependem também dos `document`; o próximo passo está na seção de estado da R3 da
  auditoria.

---

## M-084 — Regras de alerta e painel de latência por rota, portáteis (E8-06, parte 2)

**Data:** 23/11/2026 · **Origem:** pedido direto do PO, item E8-06 da análise de pendências de
13/11/2026 · **PR (pulseira-verde-backend):** #9 (feature/e8-06-regras-painel-prometheus)

### Contexto

- Desde 06/09/2026 o backend mede latência e erro por rota (histograma de
  `http.server.requests` em `/actuator/prometheus`, papel ADMIN). Faltavam a coleta, o painel e
  o alerta.
- Em 23/11/2026 o PO decidiu que a infraestrutura vai sair do Cloud Run para a Oracle e que o
  OPS-02 (logs estruturados) não será feito agora. O plano de alertas no Cloud Monitoring foi
  descartado, porque seria jogado fora na migração.

### O que mudou

- `monitoramento/prometheus/regras-latencia.yml`: regras de gravação (`pv:*`, p50, p95, p99,
  requisições/s e 5xx por rota) e quatro alertas, todos com limiares provisórios:
  - p95 acima de 300 ms por 10 min (RNF-02), com o login fora;
  - login acima de 500 ms (mediu 310 ms em 23/09/2026);
  - 5xx acima de 1% por 10 min;
  - coleta parada por 5 min.

  Os alertas de latência e de 5xx exigem pelo menos 3 requisições/min, para uma requisição
  isolada lenta não disparar alarme.
- `monitoramento/prometheus/regras-latencia.test.yml`: testes do `promtool` com disparo e não
  disparo de cada alerta, rodados no CI num job novo ("Regras e painel de monitoramento").
- `monitoramento/grafana/painel-operacao.json`: painel "Operação", com resumo por rota.
- `perf/`: o Prometheus e o Grafana locais do teste de desempenho carregam as regras e o painel.
- Tudo é PromQL, sem nada da nuvem: serve a qualquer coletor compatível com Prometheus.

### Verificação

- `promtool test rules` passando. As 8 mutações de limiar, piso de tráfego, janela e filtros
  testadas fazem o teste falhar.
- Backend local coletado por Prometheus 3.0.1 com as regras, e Grafana 11.3.0 com o painel. O
  painel mostrou p50, p95, p99, req/s e 5xx por rota, e uma cópia da regra de p95 com o limiar
  baixado chegou a "firing". Essa validação achou e corrigiu 2 defeitos:
  - sem nenhum 5xx, a série nem existia e o painel mostrava "sem dados";
  - a tabela não juntava as consultas.
- Achado: respostas recusadas antes do controller (429 do limitador, 401 sem token, rota
  inexistente) chegam com `uri="UNKNOWN"`.

### Pendente da migração de infraestrutura (NÃO PERDER)

O E8-06 continua 🟡. Estes três pontos dependem do destino na Oracle e precisam entrar no
trabalho da migração. Sem eles não há painel nem alerta em operação contínua:

1. **Onde o coletor roda e guarda os dados.** O Prometheus pode ficar na mesma máquina do
   backend, numa separada ou num serviço gerenciado compatível com Prometheus. Hoje só roda na
   máquina de quem faz o teste de desempenho (`perf/`), e não é contínuo.
2. **Coleta sem o token ADMIN.** `/actuator/prometheus` exige papel ADMIN, e o `perf/` contorna
   isso renovando um token a cada 10 min. A proposta é uma porta de gerenciamento só na rede
   interna (`management.server.port`), com revisão de segurança, porque mexe em endpoint e em
   autenticação.
3. **Notificação no celular.** É preciso um Alertmanager, ou o equivalente do destino, com um
   canal que chegue ao celular do PO. Junto vem o critério de pronto do E8-06: **um alerta de
   teste recebido no celular**, com print e horário.

Também ficam para depois:

- recalibrar os limiares com a prova de carga no ambiente novo (P13/PERF-01);
- o alerta de gasto, com o valor da P5.

---

## M-085 — `document` de outro módulo: de 221 usos para zero

**Data:** 23 a 24/11/2026 · **Origem:** risco P2 (R3) da auditoria de arquitetura
([Auditoria-Arquitetura-Padroes-v1.0.md](../08-analise%20tecnica/Auditoria-Arquitetura-Padroes-v1.0.md)
§4.2 e §8), por pedido direto do PO · **PRs (pulseira-verde-backend):** #10, #13, #15, #16 e #17

### Contexto

- Depois do M-083, os serviços já não liam `repository` de outro módulo, mas ainda recebiam e
  devolviam o `Document` do módulo dono (`VisitaDocument`, `FeedbackDocument`,
  `HospitalDocument`, `UserDocument`): 221 usos congelados no `archunit_store`. Mudar um campo
  de um `Document` obrigava a conferir os outros módulos.

### O que mudou

As fachadas passaram a devolver **projeções**: records pequenos, com só o que o chamador usa,
em arquivos próprios no pacote `dto` do módulo dono, com `@Builder` do Lombok. Um PR por área,
um de cada vez, sem mudar endpoint, JSON nem comportamento:

| PR | Merge | Área | `document` de outro módulo |
|---|---|---|---:|
| #10 | `dba6b7c` | `user` deixa de usar `VisitaDocument` e `FeedbackDocument`: busca por usuário, hospitais afetados e anonimização (LGPD) vivem em `VisitaConsulta` e `FeedbackConsulta`; o PDF da exportação lê os campos pelo JSON | 221 → 200 |
| #13 | `9991be8` | `indicador` e `visita`: `VisitaParaIndicador`, `FeedbackParaIndicador`, `HospitalResumo` e `HospitalNoPonto`; a consulta de geofence passa para o módulo `hospital` | 200 → 158 |
| #15 | `3ed2c23` | `feedback`: `VisitaParaAvaliacao` (dono e encerrada) e `VisitaParaFeedback`; o `Update` que marca `SEM_FEEDBACK` vai para a visita | 158 → 130 |
| #16 | `55b53be` | `auth` e `config.security`: `UsuarioAutenticavel` (o hash da senha nunca sai por API e o `toString` não o mostra) e os comandos `definirSenha` e `confirmarEmail` | 130 → 88 |
| #17 | `24bafee` | carga de massa de avaliações (dev): `UsuarioMassa`, `VisitaMassa` e `HospitalConsulta.ativosParaMassa`, só no perfil `dev`, sem isenção | 88 → **0** |

- A ordem da exclusão de conta (LGPD) foi preservada e ganhou teste: anonimiza visitas e
  feedbacks e só então apaga o usuário.

### Verificação

- Em cada PR: suíte completa, JaCoCo, `diff-cover` do código novo (mínimo 90%), SonarCloud,
  CodeQL e a trava de contagem de testes verdes; o store do ArchUnit só perdeu linhas. A revisão
  de segurança do PR de `auth` (#16) não apontou vulnerabilidade (o endurecimento foi o `toString`
  sem o hash da senha); no PR de `user` (#10) a ordem da exclusão de conta foi revisada e coberta
  por teste.
- Esteiras do merge de cada PR (CI, CD no Cloud Run e "Push on develop") lidas e verdes.

### O que ficou de fora

- Records de resposta da API anteriores à R3 seguem sem `@Builder` (ver M-086).

---

## M-086 — Padrão do PO: sem tipo aninhado e `@Builder` nos records

**Data:** 24/11/2026 · **Origem:** pedido do PO durante a R3 · **PR (pulseira-verde-backend):** #14

### Contexto

- Ordem do PO: nenhum record, classe, enum ou interface declarado dentro de outra classe; cada
  tipo vai para arquivo próprio e a classe que o usa só o importa; e objetos com vários campos
  usam `@Builder` do Lombok.

### O que mudou

- Medidos 17 tipos aninhados em `src/main/java`; 15 foram para arquivo próprio no pacote do módulo
  dono (`dto` quando cruzam a fronteira, o pacote do serviço quando são detalhe interno), com os
  sete records extraídos já em `@Builder`. Os dois que sobraram (`Perfil` e `Massa`, da carga de
  massa) saíram no #17. Hoje não há tipo aninhado em `src/main`.
- Os schemas do OpenAPI de `Periodo` e `Finalidade` mantêm o nome por `@Schema(name = ...)`, então o
  contrato publicado não mudou.
- Novos testes reais: validade do `Guardado`, contagem do seed, finalidade de consentimento e o
  JSON dos dois DTOs.

### O que ficou de fora

- **Padronização `@Builder` do código anterior à R3:** 25 records de resposta da API, criados por
  `new` com três ou mais argumentos em 38 pontos de `src/main` (os maiores: `ApiError`,
  `ConfiguracaoRemotaResponse`, os DTOs de `visita` e de `hospital`). Não foi feita em massa: são
  DTOs de API, e `@Builder` em record pede conferir serialização e desserialização. A conversão
  do pacote `visita/dto` está pronta e testada, com um teste de contrato do JSON, mas **não foi
  enviada**; o recorte (por módulo) é decisão do PO.

---

## M-087 — Ciclos entre módulos do backend: de 28 arestas para zero

**Data:** 24/11/2026 · **Origem:** risco P2 (R3) da auditoria, parte dos ciclos · **PRs
(pulseira-verde-backend):** #18, #19, #20, #21 e #22

### Contexto

- As 28 arestas formavam um emaranhado só. As causas, medidas com `jdeps` por classe: o `config`
  (usado por todos) dependia de `configuracao`, `visita` e `user`; o evento do feedback morava no
  `indicador`; o job de retenção ficava na `visita` e chamava o `feedback`; a carga de massa
  conhecia cinco módulos; o `hospital` lia o `indicador`; o `user` chamava o `auth`.

### O que mudou

Um corte por PR, cada um por inversão de dependência ou por mover o tipo para o módulo certo, sem
mudar endpoint, JSON nem comportamento:

| PR | Merge | Corte | Arestas |
|---|---|---|---:|
| #18 | `70e13cf` | `config` deixa de depender de módulos de negócio: `FonteDoModoSomenteLeitura` (implementada por `configuracao`), tratador do empate de geofence no módulo `visita`, `FonteDeContas` e `UsuarioAutenticavel` em `config.security`, `EmailNormalizer` em `config.util` | 28 → 16 |
| #19 | `f1a06d0` | `FeedbackSalvoEvent` vai para o `feedback` (quem publica) e `RetencaoDadosPessoaisJob` para o módulo `jobs` | 16 → 15 |
| #20 | `33a3dd0` | carga de massa vira o módulo `seed`, que depende dos demais e de que ninguém depende; o `feedback` ganha `FeedbackMassa` (dev) | 15 → 9 |
| #21 | `b5e3d3a` | `hospital` lê os indicadores pela porta `IndicadoresDosHospitais`; o endpoint `GET /api/v1/hospitais/{id}/indicadores` vai para o módulo `indicador`, com o mesmo caminho e o mesmo grupo do OpenAPI | 9 → 2 |
| #22 | `382080e` | `user` envia o código de confirmação do e-mail pela interface `EnvioDeConfirmacaoDeEmail`, que o `auth` implementa | 2 → **0** |

### Verificação

- Em cada PR: suíte completa, JaCoCo, `diff-cover`, SonarCloud, CodeQL e a trava de contagem de
  testes, com testes novos; os testes de contrato do OpenAPI passaram no #21. O #19 teve uma falha
  transitória de container do Mongo na suíte local (passou isolado e a suíte do CI passou), registrada
  no próprio PR.
- Esteiras do merge dos PRs #18 a #22 lidas e verdes.

### Resultado da R3 no backend

`ArquiteturaModulosTest` (ArchUnit) com as três regras (ciclos entre módulos, `repository` e
`document` privados do módulo) e **nenhuma exceção congelada**: `repository` 42 → 0, `document`
221 → 0 e ciclos 28 → 0.

## M-088 — Records de resposta com `@Builder`, em todos os módulos do backend

**Data:** 24/11/2026 · **Origem:** padrão do PO (M-086), aplicado aos records antigos · **PR
(pulseira-verde-backend):** #23, merge `c27c8c6`

### Contexto

- O M-086 definiu que record novo nasce com `@Builder` do Lombok. Os records antigos de resposta e de
  dados seguiam criados por `new` com três ou mais argumentos, em ordem posicional, fácil de trocar
  dois campos do mesmo tipo sem o compilador avisar.

### O que mudou

- 26 records ganharam `@Builder` e os 37 pontos de criação em `main` (mais os dos testes) passaram a usar
  `X.builder()...build()`: `visita/dto` (7), `config/exception` (`ApiError`), `configuracao/dto`,
  `hospital/dto` (8), `hospital/migration`, `auth/dto` (3), `feedback/dto` (2), `user/dto` (2) e
  `indicador/dto`. O construtor secundário de `ConfiguracaoRemotaResponse`, sem uso depois da troca,
  saiu.
- Sem mudança de endpoint, JSON, validação nem OpenAPI.

### Verificação

- `DtoBuilderContratoTest` cobre os 26 records: o `builder()` gera o mesmo objeto e o mesmo JSON (campos e
  ordem) que o construtor, e o JSON volta ao mesmo objeto na leitura; `VisitaDtoJsonTest` fixa o JSON
  exato dos DTOs de visita.
- Suíte local, JaCoCo e os 8 checks do PR verdes; as quatro esteiras da `develop` no merge lidas e
  verdes.

## M-089 — Controlador dos dados passa a ser a Dev Point Innovations LTDA

**Data:** 24/11/2026 · **Origem:** pedido do PO: o detentor do código e controlador dos dados é a empresa, não
mais a pessoa física · **PRs:** pulseira-verde-mobile (tela Privacidade e Termos e teste) e
pulseira-verde-docs (Política, Termos e página de exclusão de conta do site)

### O que mudou

- Seção "1. Quem cuida dos seus dados" do app, a Política de Privacidade, os Termos de Uso e a página de
  exclusão de conta deixam de citar Gabriel Vogado como controlador/mantenedor e passam a citar a Dev Point
  Innovations LTDA. O e-mail de contato (`privacidade@saudemonitor.dev`) não mudou.
- A Política e os Termos, e a tela do app, passam a trazer o CNPJ da empresa (50.018.375/0001-57); a Política
  traz também o endereço da sede.
- Não alterado: autoria dos commits e créditos de autoria/PO em documentos internos.

## M-093 — Check-in automático com unidades sobrepostas: avisar e deixar escolher ou trocar

**Data:** 25/11/2026 · **Origem:** pergunta do PO ao testar a rc.21 no aparelho (Hospital Regional de Taguatinga e Cepav - Azaleia com geofences sobrepostos): "como será esse comportamento no modo automático? como eu vou escolher em qual unidade eu estou?" · **PRs:** pulseira-verde-backend e pulseira-verde-mobile (`feature/check-in-escolha-unidade`)

### Contexto

- O seletor "Várias unidades neste local" do Mapa só escolhe qual unidade abrir; não registra visita.
- No automático o servidor já escolhia a unidade de centro mais próximo (RN-05) e, no empate (diferença de até 10 m), devolvia 409 sem criar a visita. Em segundo plano o app não fazia nada com esse 409, e a pessoa só descobria abrindo o app. Sem empate, a visita nascia na unidade mais próxima sem aviso e sem como corrigir.

### O que mudou

- **Opção A (desempate):** no 409 com candidatos, o app avisa por notificação local ("Em qual unidade você está?"). O toque abre o seletor e o app repete o check-in automático com `escolhidoNoDesempate`, a posição e o horário reais da chegada (`ocorridoEm`). O servidor aceita a escolha só se o hospital escolhido contiver a posição.
- **Opção B (troca):** o check-in por geofence passa a devolver `alternativas` (as outras unidades cujo geofence também continha o local) e a visita guarda os ids delas. Com visita nova e alternativas, o app avisa "Registramos sua visita. Não é aqui? Toque para trocar." e o seletor chama o novo `PATCH /api/v1/visitas/{id}/hospital`, que só aceita uma das alternativas e mantém a entrada. A unidade anterior vira alternativa, para voltar atrás.
- **Backend:** `CheckinRequest.escolhidoNoDesempate`, `CheckinResponse.alternativas`, `VisitaDocument.hospitaisAlternativos`, `TrocaHospitalRequest`, `ResolucaoGeofence`, `VisitaService.trocarHospital`. O endpoint de troca é anônimo como o checkout (dono pelo usuário ou pelo `dispositivoId`).
- **App:** `EscolhaUnidadeService` (avisos e aplicação da escolha), `EscolhaUnidadeSheet` (seletor montado na raiz, para abrir também com o app fechado), `VisitaService.trocarHospital`. Depois da troca o geofencing descarta a região guardada do hospital antigo e a busca de novo para o novo.

### Decisões

- Um aviso por vez: o Enter de cada unidade sobreposta dispara a mesma situação, e a notificação tem identificador fixo.
- A escolha do desempate é registrada com origem `GEOFENCE`, para o checkout automático seguir valendo.
- O hospital sugerido pelo app continua ignorado no check-in automático sem escolha: só a escolha explícita da pessoa vale.

### Verificação

Medido em 25/11/2026, com os dois PRs aplicados sobre a `develop`:

- **Backend:** suíte completa (`gradlew test`, JDK 25, Testcontainers com Docker): 777 testes, 0 falhas, 0 ignorados. A primeira rodada do `OpenApiContratoTest` falhou porque o total de operações passou de 45 para 46 com o `PATCH /api/v1/visitas/{id}/hospital`; a contagem e o comentário do teste foram atualizados no PR.
- **App:** `jest` completo: 1019 testes em 77 suítes, 0 falhas com `--maxWorkers=2`. Com os workers padrão, duas rodadas tiveram 1 e 2 falhas intermitentes de `waitFor` em `HospitaisScreen` e `EsqueciSenhaScreen`, arquivos que este PR não altera; os dois passam isolados (60 testes). `npm run lint`: 0 erros, 12 avisos.
- **Não verificado:** o fluxo em aparelho real (duas unidades sobrepostas, aviso e troca de unidade na tela); só os testes automatizados rodaram.

### Limites

- Sem permissão de notificação não há aviso; a pessoa ainda escolhe pelo detalhe do hospital (desempate) mas não tem atalho para trocar a visita já registrada. Um botão "Trocar unidade" na visita em andamento fica como evolução.
- Não validado ainda em aparelho físico com duas unidades sobrepostas.

## M-092 — Início: folha limitada a 60% da tela e botão de localizar na faixa visível

**Data:** 24/11/2026 · **Origem:** relato do PO ao testar a rc.20 no aparelho (lista escondida atrás da busca; botão de localizar "não centralizava") · **PR (pulseira-verde-mobile):** #21 · **Proposta:** [Proposta-UX-Busca-Hospital-Mapa-Inicio-v1.0](../03-ui-ux/Proposta-UX-Busca-Hospital-Mapa-Inicio-v1.0.md)

### Contexto

- A parada expandida da folha (M-091) ocupava 92% da tela e cobria a barra de busca.
- O botão de localizar movia a câmera para o GPS, mas o centro do mapa fica atrás da folha: o ponto da pessoa ia parar escondido, e o botão parecia não fazer nada. Não era falha de GPS (a lista já mostrava as distâncias).

### O que mudou

- Paradas da folha: 20% (recolhida), 40% (meio) e 60% (expandida, teto). A busca nunca é coberta.
- `setCamera` do adaptador do mapa (nativo e web) aceita `padding`; o botão de localizar o usa com as margens da busca e da folha na altura de agora, e a pessoa fica no meio da faixa visível. A margem inferior da câmera passou a seguir a altura atual da folha.

### Verificação

- Testes escritos antes da correção (vermelhos) e depois verdes: paradas e teto de 60%, `padding` nos dois adaptadores, `MapaPertoDeVoce` e o botão com a folha em cada altura. Suíte completa do app (75 suítes, 999 testes) e ESLint sem erros.

### Limites

- Sem posição (permissão negada), o botão continua levando a Brasília.
- A primeira leitura do GPS ao abrir o app ainda centraliza sem o padding.
- Não validado ainda em aparelho físico.

## M-091 — Início: busca e seleção de hospital no mapa, com folha de 3 alturas

**Data:** 24/11/2026 · **Origem:** relato do PO (hospital buscado ou escolhido não aparecia no mapa, toque no pin abria o mapa completo e a alça da lista não fazia nada) · **PR (pulseira-verde-mobile):** #18 · **Proposta:** [Proposta-UX-Busca-Hospital-Mapa-Inicio-v1.0](../03-ui-ux/Proposta-UX-Busca-Hospital-Mapa-Inicio-v1.0.md), Opção B

### Contexto

- O Início não guardava "hospital selecionado": tocar num card ia direto ao detalhe, a câmera ficava presa na pessoa (zoom 12,5) e só os 12 hospitais mais perto tinham pin.
- O mapa do Início era só vista (`pointerEvents="none"`, por causa do BUG-04), então o pin não recebia toque e qualquer toque abria o mapa completo.
- A alça de "Perto de você" era uma `View` estática de 40×4.

### O que mudou

- A folha tem três alturas (recolhida, meio, expandida), com arraste de verdade, toque na alça para alternar e ações de acessibilidade de aumentar e diminuir. A lista só rola com a folha expandida.
- Lista, busca e pin fazem a mesma coisa: selecionam o hospital, recolhem a folha, enquadram a pessoa e o hospital no mapa (sem GPS, centralizam no hospital em zoom 14), destacam o pin e mostram um cartão com "Ver detalhes". Só esse botão (ou o próprio card) abre o detalhe, e o mapa sai da tela antes de navegar (BUG-04).
- A busca ganhou até 5 sugestões sob o campo, com a distância quando há GPS, "buscar" no teclado escolhe a primeira e um X limpa o campo.
- O botão de localização recentraliza na pessoa e limpa a seleção; o mapa completo ganhou botão próprio. Hospital sem coordenada seleciona e avisa "sem localização no mapa".
- O pin do hospital selecionado aparece mesmo fora dos 12 mais perto. O cálculo do enquadramento (`calcularLimitesDoEnquadramento`) saiu da tela do mapa completo para `utils/geojson` e o `fitBounds` aceita margem por lado.

### Verificação

- Suíte completa do app (75 suítes, 984 testes) e ESLint sem erros; cobertura dos arquivos novos e alterados acima de 98% das linhas.
- Testes novos: regras de parada da folha, arraste e acessibilidade, seleção por lista, busca e pin, enquadramento da câmera com e sem GPS, hospital sem coordenada e o mapa saindo da árvore antes de abrir o detalhe.

### Limites

- Tocar numa área vazia do mapa não limpa a seleção (o adaptador do mapa não expõe esse toque). Limpa-se pelo X do cartão ou pelo botão de localizar.
- Não validado ainda em aparelho físico: arraste da folha e toque nos pins sobre o mapa nativo.

## M-090 — Tendência simples da nota no detalhe do hospital (E4-06)

**Data:** 24/11/2026 · **Origem:** E4-06, última estória funcional do app ainda pendente (ficha das pendências de 13/11/2026); janela e limiar escolhidos pelo PO em 24/11/2026 · **PRs:** pulseira-verde-backend #24 e pulseira-verde-mobile #19 (`feature/E4-06-tendencia-simples`), mais pulseira-verde-docs #21 (registro)

### O que mudou

- **Backend:** no mesmo recálculo do indicador (evento de feedback e job de 15 min), a nota dos últimos 30 dias é comparada com a dos 30 anteriores. Usa os feedbacks já lidos para a nota de 90 dias e já filtrados pela prova de presença (SEG-01), sem consulta nova ao banco. O cálculo fica em `TendenciaService` (funções puras).
- Regras: variação = nota atual − nota anterior, em duas casas; abaixo de 0,3 em módulo é estável; com menos de 5 avaliações em algum período não há tendência; com menos de 10 em algum período a tendência é preliminar.
- O documento `agregados_hospitais` ganha `tendenciaNota`, `variacaoNota` e `tendenciaPreliminar`, e o `GET /api/v1/hospitais/{id}/indicadores` os expõe como campos opcionais. A tendência é omitida quando o último recálculo tem mais de 30 dias, porque aí nenhum feedback entrou no período atual.
- **App:** o detalhe do hospital mostra seta (sobe, estável, cai) e a frase "Nota subiu 0,4 em relação aos 30 dias anteriores", com o selo "Preliminar" quando for o caso. O leitor de tela lê a frase e o aviso de preliminar como um item só.

### Decisões

- Tendência só no endpoint dedicado, que é o que a tela de detalhe usa. O `GET /api/v1/catalogo/indicadores` (todos os hospitais numa resposta, a mesma para qualquer pessoa) não mudou, para não crescer sem que nenhuma tela da lista mostre a tendência.

### Verificação

- Backend: suíte completa com MongoDB em Testcontainers, 766 testes e 0 falhas (eram 736). `TendenciaService` com 100% de linhas e ramos.
- App: suíte completa, 955 testes e 0 falhas (eram 945); `utils/indicadores.js` com 100% e `HospitalDetalheScreen.js` com 98% das linhas.

### Limites

- Entre um recálculo e outro (até 30 dias sem feedback novo no hospital), a tendência mostrada é a do último recálculo; o mesmo já acontece com a nota de 90 dias, porque o job só recalcula hospitais com atividade recente.
- Hospitais sem atividade desde a entrega só ganham tendência no próximo feedback ou visita processada.


## M-094 — Pré-release `dev` na aba Releases (app e backend)

**Data:** 25/11/2026 · **Origem:** pedido do PO: a versão de desenvolvimento também deve aparecer na aba Releases, ao lado das rcs de homologação · **PRs:** [pulseira-verde-mobile #27](https://github.com/devpointinnovations/pulseira-verde-mobile/pull/27) e [pulseira-verde-backend #27](https://github.com/devpointinnovations/pulseira-verde-backend/pull/27)

### O que mudou

- Novo `.github/workflows/release-dev.yml` nos dois repositórios, disparado por `workflow_run` quando o CD da `develop` (`CD - Mobile (APK via Gradle)` e `CD - Backend (Google Cloud Run)`) termina com sucesso num push.
- Existe **uma** Release só, a pré-release com a tag `dev`, apagada e recriada no commit novo a cada build/deploy verde. Uma tag por build encheria a lista de tags. No app, leva o APK dev anexado; no backend, não leva anexo (a entrega é a imagem no Artifact Registry, citada nas notas pela SHA).
- Nunca é a Release "latest", e a tag `dev` não casa com `v*-rc.*`, então o cálculo das rcs de homologação não a vê. `cd-homologacao.yml`, `cd-mobile-apk.yml` e `cd-backend-google.yml` não foram alterados.
- Se a `develop` já andou, o build antigo não publica: só o do commit mais novo.

### Limites

- `workflow_run` só executa o workflow que está na branch padrão, então a validação real é o primeiro push na `develop` depois do merge dos dois PRs.

---

## M-095 — Migrações versionadas de índices (ARQ-07)

**Data:** 02/12/2026 · **Origem:** gap ARQ-07 da [Análise de Escalabilidade, Segurança e Custo para o DF](../02-arquitetura-tecnica/Analise-Escalabilidade-Seguranca-DF-v1.0.md): índices nascendo das anotações no startup de cada instância, sem histórico, e um índice único novo diante de duplicatas derrubando o boot da produção · **PRs:** pulseira-verde-backend e pulseira-verde-docs (`feature/arq-07-migracoes-versionadas` e `doc/arq-07-migracoes-versionadas`)

### O que mudou

- **`Migracao`** (`config/migracao`): `versao()`, `descricao()` e `aplicar(MongoTemplate)`. Cada migração é um bean; a ordem é a da versão, e versão repetida ou menor que 1 impede a subida.
- **`ExecutorMigracoes`**: roda quando todos os beans estão criados, antes de o servidor web abrir a porta e antes de qualquer `ApplicationRunner` (seed, reconciliações, `VisitaAtivaUnicaRunner`). Aplica as versões que não estão em `migracoes_aplicadas` e grava uma linha por versão (`_id` = versão, descrição, data e duração).
- **Uma instância por vez:** a aplicação acontece sob a `TravaDistribuida` (SOL-02). Diferente do seed, quem não pega a trava **espera** (de 2 em 2 s, até 6 min) e só segue quando não há nada pendente. Se a dona morrer no meio, a trava vence em 5 min e quem espera assume. Sem nada pendente, a trava nem é tocada.
- **Falha derruba a subida:** exceção numa migração, espera esgotada ou versões inválidas interrompem o boot; a versão que falhou não é registrada e roda de novo na próxima subida.
- **v1 (`V001IndicesIniciais`):** os 27 índices que vinham de `@Indexed`, `@CompoundIndex` e `@GeoSpatialIndexed`, com os mesmos nomes e opções (`email_1_proposito_1`, `idx_ativo_tipo`, `geofence_2dsphere`, TTL `expiraEm` etc.). Usa o nome da coleção por extenso, não a classe do documento, para descrever o banco daquela versão. Os dois índices parciais de visita ativa seguem com o `VisitaAtivaUnicaRunner`, que precisa encerrar duplicadas antes.
- **`spring.data.mongodb.auto-index-creation=false`** em `application-hom.properties` (novo) e `application-prod.properties`. O desenvolvimento segue com o auto-index ligado, e as anotações continuam nos documentos.

### Decisões

- **Sem Mongock.** A análise de 18/10 recomendava Mongock; a especificação de 13/11 trocou por uma interface própria: a trava distribuída já existia, e são duas classes em vez de uma dependência nova. Nada depende do Google Cloud (a infraestrutura vai para a Oracle).
- **Esperar, não pular.** Com o seed, a instância que pula segue sem prejuízo. Com índices, seguir sem eles deixaria passar duplicata em índice único.
- **Anotações e migração precisam bater.** O teste `MigracoesIndicesIntegracaoTest` tira o esperado das próprias anotações, pelo mesmo resolvedor do auto-index do Spring Data. Um `@Indexed` novo sem a migração correspondente quebra o teste.

### Verificação

Medido em 02/12/2026, sobre a `develop` (`a7273c7`), JDK 25 e Testcontainers (`mongo:7.0`):

- **Antes de escrever a v1:** a aplicação subiu com o auto-index ligado num banco vazio e os índices de todas as coleções foram listados. A v1 reproduz essa lista: 27 índices de anotação, mais os dois parciais de visita ativa, que ficam com o runner.
- **`ExecutorMigracoesIntegracaoTest` (10 testes):** banco vazio recebe todas, em ordem de versão; segunda partida não reaplica e só roda a versão nova; duas instâncias subindo juntas aplicam uma vez só, a segunda espera e as duas sobem; falha interrompe, não registra e é reaplicada depois; espera esgotada interrompe; trava vencida é assumida; sem pendência a trava não é tocada; espera interrompida interrompe; versões repetidas ou não positivas são recusadas.
- **`MigracoesIndicesIntegracaoTest` (2 testes):** subida real da aplicação com `auto-index-creation=false`: o banco fica com exatamente os índices que as anotações declaram (nome, chave na ordem, `unique`, `sparse`, TTL) e a v1 registrada; num banco que já tem os índices criados pelas anotações, a v1 não muda nada.
- **Suíte completa (`gradlew test`):** 789 testes (eram 777 na M-093; +12). Na primeira rodada, 2 falhas no `SeedRunnerGemeosTest`, arquivo que este PR não toca, por causa do locale do contêiner (nome de arquivo com acento sem UTF-8); com `LC_ALL=C.UTF-8` os 3 testes dele passam.
- **Cobertura (JaCoCo) do código novo:** `ExecutorMigracoes` 67/67 linhas e 20/20 ramos; `V001IndicesIniciais` 47/47 linhas.
- **Não verificado:** Sonar e CD; rodam no PR.

### Limites

- **Não medido num banco real com dados:** a v1 foi testada em banco vazio e num banco com os índices criados pelas anotações, ambos em Testcontainers. Se o banco de dev ou de homologação tiver algum índice antigo com o mesmo campo e outro nome ou opção, o `createIndex` falha e a subida para. O primeiro deploy na `develop` e a rc seguinte são a medição; antes da rc, vale listar os índices do banco de homologação (`db.<coleção>.getIndexes()`).
- Migração aplicada não se edita: mudança de índice vira a próxima versão.
- A trava das migrações vale 5 min. Uma migração futura que construa índice em coleção grande e passe disso pode ter a trava tomada por outra instância no meio; nesse caso, aumentar a validade junto com a migração.

---

## M-096 — Visão geral do painel: cards de sugestões e feedbacks com dado real (F-11)

**Data:** 04/12/2026 · **Origem:** pedido do PO: tirar os cards "em breve" da página inicial do painel · **PRs:** [pulseira-verde-backend #32](https://github.com/devpointinnovations/pulseira-verde-backend/pull/32) e [pulseira-verde-admin #5](https://github.com/devpointinnovations/pulseira-verde-admin/pull/5)

### O que mudou

- **Sugestões pendentes:** o painel usa o total da fila `PENDENTE` do `GET /api/v1/hospitais/sugestoes`, que já existia (E1-06/E7-09), pedindo uma página de 1 item. O card leva à fila de moderação.
- **Feedbacks (90 dias):** novo `GET /api/v1/admin/feedbacks/contagem`, só ADMIN, que devolve o total de feedbacks criados nos últimos 90 dias (mesma janela da RN-14) e a janela usada. Nenhum feedback individual sai do endpoint (RN-19). A contagem é feita no Mongo pelo índice de `criadoEm`.
- Cada card tem seu próprio estado: falha numa contagem mostra "—" só naquele card.

### Decisões

- **Endpoint novo em vez de somar os indicadores pelo painel** (decisão do PO em 03/12/2026): somar o `nAvaliacoes` de cada hospital custaria centenas de chamadas e esconderia os hospitais com menos de 5 avaliações (RN-15).

### Verificação

Medido em 03/12/2026, sobre a `develop` dos dois repositórios:

- **Backend:** `ContagemFeedbacksServiceTest` (relógio fixo) e `AdminFeedbackContagemIntegracaoTest` (Mongo real e filtro de segurança real: 401 sem token, 403 para USER, ADMIN conta 2 de 3 feedbacks, o de 91 dias fica de fora). Sem a regra nova do `SecurityConfig`, o teste do 403 falha. Suíte completa: 794 testes (eram 789). Cobertura do código novo: 100% das linhas. Contrato OpenAPI: 46 → 47 operações.
- **Painel:** 135 testes (eram 126), `dashboard.ts` e `feedback.ts` com 100% das linhas; `ng build` limpo.
- **Não verificado:** E2E com login ADMIN real contra o backend de dev; Sonar e CD rodam nos PRs.

---

## M-097 — Check-in automático com o app fechado conta a partir da entrada, e Sentry no backend

**Data:** 08/12/2026 · **Origem:** teste de campo de 07/12/2026: com o app fechado, o tempo no hospital só começava quando o app era aberto · **PRs:** [pulseira-verde-mobile #31](https://github.com/devpointinnovations/pulseira-verde-mobile/pull/31) e [pulseira-verde-backend #34](https://github.com/devpointinnovations/pulseira-verde-backend/pull/34)

### Causa

- No banco, 198 de 198 visitas `GEOFENCE` em dev e 3 de 3 em homologação tinham `entrada` igual a `criadoEm` (diferença de até 5 s). O check-in automático não enviava `ocorridoEm`, então a visita começava na hora em que o check-in era confirmado.
- No Android 12+, o serviço em primeiro plano é recusado quando o app está fechado (`ERR_FOREGROUND_SERVICE_START_NOT_ALLOWED`), e com isso ninguém contava os 2 min da RN-01 até a próxima abertura. O Sentry não registrava nada porque `monitoramento.js` descartava esse erro.

### O que mudou

- **App:**
  - O check-in automático envia `ocorridoEm` com a hora em que a entrada foi vista.
  - Quando o acompanhamento não liga, a tarefa do evento de região espera a RN-01 (2 min) ou a RN-03 (5 min) e confirma ali mesmo, por no máximo 8 min (o job do Android é encerrado por volta dos 10 min).
  - A recusa do sistema vai ao Sentry como aviso, uma vez por processo.
  - Uma confirmação mais de 3 min além da regra vira aviso, com o gatilho que a confirmou (timer, evento, tarefa, acompanhamento ou abertura).
- **Diagnóstico no celular:**
  - `src/config/diagnostico.js` registra cada passo no logcat (`[PulseiraVerde]`), no rastro do Sentry e num registro local dos últimos 300 passos.
  - Não registra coordenada, hospital, e-mail nem token.
  - O registro é enviado pelo Perfil, em "Diagnóstico do check-in automático", e essa opção fica escondida em produção.
- **Backend:**
  - Entram `sentry-spring-boot-4-starter` e `sentry-logback` 8.67.0, ligados só quando existe `SENTRY_DSN`.
  - `send-default-pii=false`, e o `FiltroSentryLgpd` tira e-mail, JWT, coordenada, query string e cookies antes do envio.
  - Novos logs `[Visita]` de check-in e checkout, com o atraso em segundos e sem ids, e `[GpsInterrompido]`.
  - WARN quando o `ocorridoEm` é recusado.
- **Deploy:** o `cd-backend-google.yml` entrega o secret ao Cloud Run. Dev e homologação usam o mesmo `SENTRY_DSN` (decisão do PO), e produção lê `SENTRY_DSN_PROD`.

### Decisões do PO

- O check-in dispara com o app totalmente fechado.
- RN-01 (2 min) e RN-03 (5 min) permanecem.
- Sem o plugin Gradle do Sentry (envio do código-fonte): o ganho não compensa.

### Verificação

- **App:** 10 cenários novos com o app fechado em `GeofencingTaskService.test.js`, mais `diagnostico.test.js`. A suíte tinha 1065 testes. No Sonar do PR, 94,6% de cobertura do código novo.
- **Backend:**
  - Testes novos: `VisitaAppFechadoTest` (6), `FiltroSentryLgpdTest` (8) e `SentryConfiguracaoTest` (2). A suíte tem 808 testes; os 2 do `SeedRunnerGemeosTest` só falham com locale não UTF-8.
  - No Sonar do PR, 100% de cobertura do código novo.
  - O CD de dev ficou verde depois do merge.
- **Sonar:** os dois PRs reprovaram na primeira análise e foram corrigidos antes do merge:
  - backend: regex de e-mail com grupo repetido (S5998);
  - app: promessa solta devolvida por `registrarDiagnostico`.
- **Não verificado:** teste em aparelho com o APK dev novo, entrando num hospital com o app fechado.

### Limites

- Sem o serviço em primeiro plano não há heartbeat. A visita pode cair em `GPS_INTERROMPIDO`, e o checkout com `ocorridoEm` corrige isso dentro de 24h.
- O deploy de produção falha até existir `SENTRY_DSN_PROD`.


## M-098 — Swagger e contrato OpenAPI só no perfil dev (SEG-07)

**Data:** 08/12/2026 · **Origem:** aviso do Sentry "SpringDoc: /swagger-ui.html habilitado por padrão" (`SpringDocAppInitializer`, 8 eventos em dev) · **PR:** [pulseira-verde-backend #35](https://github.com/devpointinnovations/pulseira-verde-backend/pull/35)

### O que mudou

- `application.properties`: `springdoc.api-docs.enabled=false` e `springdoc.swagger-ui.enabled=false` por padrão. Sem perfil (inclusive execução local), `/v3/api-docs` e `/swagger-ui.html` dão 404.
- `application-dev.properties` (novo): liga os dois. Dev é o único perfil que serve o contrato e o Swagger UI.
- `application-hom.properties`: desliga os dois. Até aqui homologação servia o contrato.
- `application-prod.properties`: sem mudança de valor (já desligava desde a M-056); comentário atualizado.
- README do backend: como ver o Swagger localmente sem carregar o perfil `dev` (que traz os beans da massa de teste).

### Decisão do PO

- O Swagger fica ligado só em dev; homologação também fica desligada (08/12/2026).

### Verificação

- Testes com contexto Spring real e Mongo real, um por perfil: `OpenApiSemPerfilTest` (404), `OpenApiDevTest` (200 no contrato), `OpenApiHomologacaoTest` (404) e `OpenApiProducaoTest` (404). O `OpenApiContratoTest` liga o contrato explicitamente, porque roda sem perfil. Os cinco passaram no desktop.
- **Não verificado:** se o aviso do Sentry some em dev depois do deploy.
