**Título:** Desligar/reativar o GPS exige fechar e reabrir o app para atualizar
**Label:** bug

## Descrição

Ao desligar o GPS ou reativar a localização, o app não percebe a mudança: é preciso
fechar e reabrir para obter a localização novamente. Também não consegue triangular a
posição diretamente pelo mapa da tela de início.

## Comportamento esperado

O app deve escutar mudanças no estado do GPS/serviço de localização e atualizar a
posição automaticamente, sem necessidade de restart.

## Observação

Este problema foi reportado duas vezes no levantamento; aqui está consolidado em uma
única issue.
