---
projeto: pulseira-verde-mobile
data: 2026-11-28
tags:
  - android
  - expo
  - react-native
  - gradle
  - troubleshooting
---

# Correções de Build Android Local — `pulseira-verde-mobile`

Registro das duas correções aplicadas para destravar o build Android local (`yarn android` / `expo run:android`).

---

## 1. Permissão de execução em `android/gradlew` (`EACCES`)

### Erro observado
```text
Error: spawn .../android/gradlew EACCES
```

### Causa raiz
O script do Gradle Wrapper (`android/gradlew`) estava versionado no Git com modo `100644` (arquivo comum, sem permissão de execução) em vez de `100755` (executável). Isso costuma ocorrer quando o diretório `android/` é gerado ou commitado em ambiente Windows ou copiado sem preservar bits de permissão Unix.

### Alteração aplicada
- **Arquivo:** `android/gradlew`
- **Comandos executados:**
  ```bash
  chmod +x android/gradlew
  git update-index --chmod=+x android/gradlew
  ```
- **Diff registrado no Git:**
  ```diff
  diff --git a/android/gradlew b/android/gradlew
  old mode 100644
  new mode 100755
  ```

### Impacto e risco
- **Risco:** Nulo. Nenhuma linha de código foi alterada — apenas o metadado de permissão do script de build (que não entra no APK/AAB final).
- **Benefício:** Corrige o build em Linux, macOS e pipelines de CI/CD (EAS Build, GitHub Actions) sem afetar quem desenvolve no Windows (que utiliza `gradlew.bat`).

---

## 2. Incompatibilidade de versão do `react-native-reanimated`

### Erro observado
```text
> Task :react-native-reanimated:assertMinimalReactNativeVersionTask FAILED

Execution failed for task ':react-native-reanimated:assertMinimalReactNativeVersionTask'.
> [Reanimated] Your installed version of React Native (0.83.10) is not compatible with installed version of Reanimated (4.8.0).
```

### Causa raiz
No `package.json`, a dependência estava declarada com intervalo flexível (`^4.2.1`). Ao instalar as dependências, o gerenciador resolveu para a versão `4.8.0`, que exige React Native `0.87+` e `react-native-worklets` `0.14.x`.

O projeto utiliza **Expo SDK 55** com React Native `0.83.10` e `react-native-worklets` `0.7.4`, cuja versão oficial compatível definida pelo Expo (`bundledNativeModules.json`) é exatamente **`4.2.1`**.

### Alteração aplicada
- **Arquivo:** `package.json`
- **Diff:**
  ```diff
  -    "react-native-reanimated": "^4.2.1",
  +    "react-native-reanimated": "4.2.1",
  ```
- **Resultado verificado:** `react-native-reanimated` instalado na versão `4.2.1`, compatível com React Native `0.80–0.84` e `react-native-worklets` `0.7.x`.

### Impacto e risco
- **Risco:** Baixo / positivo — alinha a dependência exatamente à matriz oficial do Expo SDK 55, evitando que futuras instalações puxem versões minor incompatíveis com a versão atual do React Native.

---

## Ponto de atenção antes do commit

> [!note] Lockfile
> O repositório versiona atualmente `package-lock.json` (npm), enquanto a reinstalação com Yarn gerou um arquivo `yarn.lock` ainda não rastreado. Antes de commitar, alinhe qual gerenciador o projeto padroniza (atualizar `package-lock.json` via `npm install` e remover `yarn.lock`, ou migrar oficialmente para `yarn.lock`).
