---
projeto: pulseira-verde-mobile
branch: feature/melhorias-layout-e-configs
branch_base: develop
data: 2026-12-02
tags:
  - pulseira-verde
  - react-native
  - expo
  - ui-ux
  - arquitetura
  - navegacao
  - dx
  - gitflow
  - onboarding
  - auth
---

# Relatório Completo de Alterações — `pulseira-verde-mobile`

> **Contexto:** consolidação didática de todas as melhorias técnicas, visuais, arquiteturais e de experiência de desenvolvimento (DX) aplicadas no aplicativo **Pulseira Verde** entre **28/11/2026 e 02/12/2026**.
> **Branch de trabalho / PR:** `feature/melhorias-layout-e-configs` → `develop`

---

## Visão Geral dos Blocos Alterados

1. **Build Android e Dependências**
2. **Novo Layout Fluido V2 nas Telas de Autenticação e Cadastro (sem card)**
3. **Extração da Camada de Navegação (`src/navigation/`) e Correção da Pilha do Botão Voltar**
4. **Onboarding Responsivo (Swipe Horizontal, Pular Flutuante e Ergonomia Visual)**
5. **Padronização de Código e GitFlow (Prettier, ESLint, EditorConfig, Husky, lint-staged, Commitlint e Commitizen)**
6. **Cobertura de Testes e Pontos de Atenção Antes do PR**

---

## 1. Build Android e Dependências

### Por que foi feito?
Ao rodar o build Android localmente no Linux, o processo falhava em três pontos: permissão de execução ausente no Gradle Wrapper (`EACCES`), incompatibilidade do `react-native-reanimated` (puxado na `4.8.0` pelo `^` quando o Expo SDK 55 / RN `0.83.10` exige `4.2.1`) e conflitos de versões no Jest (`react-test-renderer` e `lucide-react-native`). Além disso, no Android o teclado cobria campos em telas de formulário.

### O que mudou e onde
- **`android/gradlew`**
  - **Mudança:** modo de arquivo no Git alterado de `100644` para `100755` (`chmod +x` + `git update-index --chmod=+x`).
  - **O que faz:** permite que o `expo run:android` e pipelines Linux/macOS executem o Gradle Wrapper sem erro `EACCES`, sem alterar nenhuma linha de código e sem impacto no Windows.
- **`package.json` e `package-lock.json`**
  - **Mudança:** versões exatas travadas para `react-native-reanimated: "4.2.1"`, `lucide-react-native: "1.7.0"` e `react-test-renderer: "19.2.0"`, alinhando instalação local ao `package-lock.json` oficial do CI.
  - **O que faz:** evita que instalações futuras quebrem o build nativo (Reanimated/Worklets) ou a suíte de testes Jest (ESM `.mjs` no Lucide / mismatch no `react-test-renderer`).
- **`app.json`**
  - **Mudança:** adicionado `"softwareKeyboardLayoutMode": "resize"` em `expo.android`.
  - **O que faz:** faz o Android redimensionar a área visível da tela quando o teclado abre, evitando que botões de submit fiquem encobertos.
- **`tsconfig.json`**
  - **Mudança:** removidas referências automáticas obsoletas (`.expo/types/**/*.ts` e `expo-env.d.ts`) geradas pelo Expo.

---

## 2. Layout Fluido V2 — Autenticação e Cadastro (Sem Card)

### Por que foi feito?
As telas de **Login**, **Cadastro**, **Esqueci minha senha** e **Confirmar e-mail** usavam um container `card` com margens + padding internos que tiravam ~88px da largura útil da tela, espremendo inputs, textos legais e avisos da LGPD. Além disso:
- A barra de abas inferior (`BottomTabBar`) continuava aparecendo durante o fluxo de autenticação.
- A barra de status ficava com ícones brancos sobre fundo claro.
- No Cadastro, a seta de voltar estava rotacionada em `180deg` (apontando para a direita `→` em vez de `←`).
- Os checkboxes (Termos de Uso e Lembrar dispositivo) exibiam apenas um quadrado preenchido sem ícone de confirmação.

### O que mudou e onde
- **`App.js`**
  - **Mudança:** `BarraDeAbas` passou a inspecionar a rota ativa via `getFocusedRouteNameFromRoute` e ocultar a `BottomTabBar` nas rotas de autenticação/legais (`Login`, `Cadastro`, `EsqueciSenha`, `ConfirmarEmail`, `RedefinirSenha`, `Termos`, `Privacidade`).
  - **O que faz:** entrega foco total ao formulário e mais área vertical útil, seguindo o padrão de apps profissionais.
- **`src/screens/auth/view/TelaAuth.js`**
  - **Mudança:** `SafeAreaView` atualizado com `edges={["top", "bottom"]}`, adicionado `<StatusBar style="dark" />`, e `ScrollView` configurado com `keyboardShouldPersistTaps="handled"`, `keyboardDismissMode` e `automaticallyAdjustKeyboardInsets`.
  - **O que faz:** garante legibilidade da barra de status, respeita barras de navegação do sistema e permite clicar em botões mesmo com o teclado aberto.
- **`src/screens/auth/view/LoginScreen.js` e `src/screens/auth/view/css/LoginStyle.js`**
  - **Mudança:** migrado para o padrão visual V2 sem card (`loginContentV2`, `maxWidth: 440`, `alignSelf: "center"`), adicionado ícone `<Check />` no checkbox *"Lembrar deste dispositivo"* e criado `complianceWrapperV2` fora do formulário.
  - **O que faz:** experiência mais ampla, limpa e responsiva em celulares e telas maiores.
- **`src/screens/user/view/UserScreen.js` e `src/screens/user/view/css/UserStyle.js`**
  - **Mudança:** removido o `card`, alinhado ao padrão V2 (`maxWidth: 440`, ícone `60×60`, inputs em `54px`, header com marca **Pulseira Verde**), removida a rotação `180deg` do botão Voltar, adicionado `<Check />` no checkbox de Termos de Uso, fluxo de teclado `Next → Done` entre os campos e `CSAvisoLgpd` movido para fora do formulário.
  - **O que faz:** elimina o visual espremido, corrige o bug visual da seta e melhora drasticamente a ergonomia de preenchimento.
- **`src/screens/auth/view/EsqueciSenhaScreen.js` e `src/screens/auth/view/ConfirmarEmailScreen.js`**
  - **Mudança:** ambas migradas para os estilos V2 sem card (`loginContentV2`, `headerV2`, `inputContainerV2`, `loginButtonV2`, `complianceWrapperV2`) e fluxo de foco pelo teclado (`Next → Done`).
  - **O que faz:** fecha 100% da consistência visual de todo o fluxo de autenticação.

---

## 3. Arquitetura de Navegação (`src/navigation/`) e Bug do Botão Voltar

### Por que foi feito?
No React Navigation v7, `navigation.navigate("Login")` dentro do `PerfilStack` empilhava uma nova instância de `Login` acima de `EsqueciSenha`:
```text
Perfil → Login → EsqueciSenha → Login  ❌
```
Ao apertar o botão **Voltar** do Android no `Login`, o app retornava para `EsqueciSenha` em vez de ir para `Perfil`. Além disso, essa regra de manipulação de pilha não deveria ficar misturada dentro de um componente de view (`TelaAuth.js`).

### O que mudou e onde
- **`src/navigation/routes.js`** *(novo)*
  - **O que faz:** centraliza os nomes das rotas do fluxo (`ROUTES = Object.freeze({ PERFIL, LOGIN, ESQUECI_SENHA, CONFIRMAR_EMAIL, CADASTRO })`), eliminando *magic strings* e preparando o terreno para a migração para TypeScript (ADR-010).
- **`src/navigation/authNavigation.js`** *(novo)*
  - **O que faz:** implementa `goBackToLogin(navigation)`:
    - Se `Login` já está na pilha (`Perfil → Login → EsqueciSenha`), usa **`popTo("Login")`** para desempilhar com animação de retorno.
    - Se `Login` não está na pilha (`Perfil → Cadastro → ConfirmarEmail`), usa **`reset`** para deixar a pilha limpa em `Perfil → Login`.
    - Mantém fallbacks seguros (`replace` → `navigate`) caso o objeto `navigation` seja simplificado.
- **`src/screens/auth/view/TelaAuth.js`, `EsqueciSenhaScreen.js`, `ConfirmarEmailScreen.js`**
  - **O que faz:** passam a delegar o retorno ao Login para `goBackToLogin(navigation)` vindo de `src/navigation/authNavigation`, mantendo `TelaAuth.js` puramente como camada de UI.

---

## 4. Onboarding Responsivo e Gestos

### Por que foi feito?
1. Em telas menores ou com barra de navegação de 3 botões, o botão principal ficava cortado/inacessível e a caixinha de privacidade (`reasonBox`) era cortada.
2. Só era possível trocar de slide clicando nos botões (não havia suporte a deslizar com o dedo).
3. A barra de header exclusiva do botão **"Pular"** criava um corte horizontal feio no topo da ilustração verde.

### O que mudou e onde
- **`src/screens/onboarding/constants/onboardingSteps.js`** *(novo)* e **`src/screens/onboarding/service/OnboardingService.js`**
  - **O que faz:** separa os dados das etapas (`ONBOARDING_STEPS`) e a lógica de solicitação de permissões (`requestLocationPermission`, `requestNotificationPermission`) fora do componente visual.
- **`src/screens/onboarding/view/OnboardingScreen.js`**
  - **Swipe horizontal:** `ScrollView` horizontal com `pagingEnabled` + `onMomentumScrollEnd` sincronizando os pontinhos indicadores e permitindo avançar/voltar deslizando.
  - **Sem header (Pular flutuante):** removido `<View style={styles.header}>` e posicionado o botão **Pular** em `position: "absolute"` no canto superior direito respeitando `useSafeAreaInsets().top`, liberando 100% do topo para a ilustração.
  - **Responsividade e altura dos botões:** modo compacto ativado para `height < 780`, scroll vertical interno por slide, e botões com alturas mais enxutas (`minHeight: 48` no principal e `minHeight: 38` no secundário, mantendo largura cheia e bolinhas alinhadas à esquerda).

---

## 5. Padronização de Código, Formatação e GitFlow (DX)

### Por que foi feito?
Garantir indentação automática ao pressionar **`Ctrl + S`**, evitar conflitos entre ESLint e Prettier, impedir commits fora do padrão Conventional Commits e proteger as branches principais (`develop`/`master`) conforme o GitFlow do projeto.

### O que mudou e onde
- **`.editorconfig`** *(novo)*
  - **O que faz:** padroniza 2 espaços, quebra de linha `LF`, `UTF-8`, remoção de espaços à direita e linha final em qualquer editor.
- **`.prettierrc` e `.prettierignore`** *(novos)*
  - **O que faz:** define a formatação oficial (2 espaços, aspas duplas para respeitar o padrão do repo, ponto e vírgula, `printWidth: 100`, `trailingComma: "es5"`) e ignora pastas de build/dependências (`android/`, `ios/`, `coverage/`, `node_modules/`, `package-lock.json`).
- **`eslint.config.js`**
  - **O que faz:** adiciona `eslint-config-prettier` no final do array de *flat config* para desligar regras de estilo conflitantes sem perder nenhuma regra de qualidade do projeto e sem estourar o `--max-warnings 16` do CI.
- **`commitlint.config.js`** *(novo)*
  - **O que faz:** valida mensagens no padrão `@commitlint/config-conventional` (com `subject-case` liberado para siglas/nomes próprios em português e limite de `120` caracteres) e configura o menu interativo em português do **`cz-git`** com **emojis** (`useEmoji: true`, `emojiAlign: "center"` — ex.: `feat: ✨`, `fix: 🐛`, `style: 🎨`, `refactor: ♻️`, `test: ✅`, `chore: 🔨`).
- **`.husky/pre-commit`, `.husky/commit-msg` e `.husky/pre-push`** *(novos)*
  - **O que fazem:**
    - `pre-commit`: bloqueia commits diretos em `develop`, `master` e `main` (permitindo merge commits) e executa `npx lint-staged` (`eslint --fix` + `prettier --write` só nos arquivos em *stage*, nunca formatando o repositório inteiro).
    - `commit-msg`: executa `commitlint` em toda mensagem de commit.
    - `pre-push`: trava de GitFlow no `git push`:
      - Bloqueia push direto na `master`/`main` exibindo o **Yoda/Grogu de óculos escuros** colorido (TrueColor ANSI) lembrando o fluxo por PR.
      - Bloqueia push de branches fora do padrão (exigindo `develop`, `feature/*`, `bugfix/*`, `hotfix/*`, `chore/*`, `docs/*`, `refactor/*`, `test/*`, `style/*` ou `release/X.Y.Z`), mantendo liberados pushes de tags e deleções remotas (`--delete`).
- **`package.json`**
  - **Scripts adicionados:** `"format"`, `"format:check"`, `"commit": "cz"` (terminal interativo com emojis via `cz-git`) e `"prepare": "husky"`.
  - **Blocos adicionados:** `config.commitizen` (`node_modules/cz-git`) e `lint-staged`.

---

## 6. Testes Automatizados e Cobertura (`jest --coverage`)

### Resultado Global da Suíte
- **Suítes:** **74/74 passaram** · **Testes:** **970/970 passaram**
- **Lines:** **95,90%** (2976/3103) · **Statements:** **95,14%** (3117/3276) · **Functions:** **93,24%** (883/947) · **Branches:** **89,06%** (2143/2406)
- **`npm run lint`:** **0 erros** (12 warnings pré-existentes, dentro do teto `--max-warnings 16`).

### Cobertura dos Arquivos Alterados/Criados Nesta Branch

| Arquivo | Lines | Functions |
|---|---|---|
| `src/navigation/routes.js` *(novo)* | **100%** | **100%** |
| `src/navigation/authNavigation.js` *(novo)* | **100%** | **100%** |
| `src/screens/auth/view/LoginScreen.js` | **100%** | **100%** |
| `src/screens/auth/view/TelaAuth.js` | **100%** | **100%** |
| `src/screens/auth/view/EsqueciSenhaScreen.js` | **100%** | **100%** |
| `src/screens/auth/view/ConfirmarEmailScreen.js` | **89,28%** | **100%** |
| `src/screens/user/view/UserScreen.js` | **90,24%** | **100%** |
| `src/screens/onboarding/view/OnboardingScreen.js` | **100%** | **100%** |
| `src/screens/onboarding/service/OnboardingService.js` | **100%** | **100%** |
| `src/screens/onboarding/constants/onboardingSteps.js` *(novo)* | **100%** | **100%** |
| `App.js` | **89,87%** | **81,81%** |

### Suítes Criadas / Atualizadas

| Suíte de Teste | O que foi adicionado / validado | Resultado |
|---|---|---|
| `src/__tests__/navigation/authNavigation.test.js` *(novo)* | `popTo`, `reset` (`Perfil → Login`), fallbacks `replace`/`navigate` e `navigation` indefinido | **5/5 passaram** |
| `src/__tests__/screens/auth/EsqueciSenhaScreen.test.js` | Foco pelo teclado (`Next`), `popTo` e fallback do "Voltar para o login" | **10/10 passaram** |
| `src/__tests__/screens/auth/ConfirmarEmailScreen.test.js` | `reset` vindo do Cadastro, `popTo` vindo do Login e foco pelo teclado (`Next`) | **8/8 passaram** |
| `src/__tests__/screens/user/UserScreen.test.js` | Toggle de visibilidade de senha, checkbox de termos e navegação de foco (`Next`) | **11/11 passaram** |
| `src/__tests__/screens/onboarding/OnboardingScreen.test.js` e `OnboardingService.test.js` | Swipe horizontal ida/volta, layout compacto (`360×640`) e permissões no serviço | **11/11 passaram** |
