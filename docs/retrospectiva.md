# Retrospectiva da equipe

Equipe: Arthur Pinheiro (`@pinheiro-code`) e Rafael David (`@rafaeldavidsantana`).
Fechada em 29/11/2026, no fim da Sprint 4. Os fatos das seções 1 e 2 foram conferidos no histórico do Git e no GitHub; as seções 3 a 5 são a avaliação da equipe.

## 1. O que foi entregue

| Fase | Pasta em `fases/` | PR |
|---|---|---|
| 0 | `fase-00-console` (original e diagnóstico) | #16 |
| 1 | `fase-01-refatoracao` | #17 |
| 2 | `fase-02-gradle` | #18 |
| 3 | `fase-03-libgdx` | #19 |
| 4 | `fase-04-interface-grafica` | #20 |
| 5 | `fase-05-servidor-ranking` (servidor e cliente) | #21, #22 |
| 6 | `fase-06-android` | #23 |
| 7 | `fase-07-evolucao-livre` (cor da nave) | #24 |
| Documentação e correções | README da raiz; alerta do último turno na fase 7 | #25, #26 |

- Testes na última fase: 289 no cliente e 52 no servidor, sem falha.
- Nenhuma fase altera a anterior: cada uma é uma pasta nova, e as cópias foram conferidas por hash (`docs/evidencias/hash-*.txt` das fases 3, 4 e 5).
- Limitações declaradas: o servidor grava a pontuação que recebe sem conferir a partida; não há APK nem teste em aparelho Android (sem Android SDK na máquina e sem aparelho na equipe). A fase 6 foi validada pelo modo toque no desktop.

## 2. Como o trabalho aconteceu

- A equipe começou tarde, depois que o professor liberou quem ainda não tinha começado. Os 11 PRs foram abertos em 21/11/2026, e o histórico ficou concentrado nesse dia; os dois últimos foram mesclados em 28/11/2026.
- Divisão:
  - **Arthur:** planejamento das fatias, issues MM-01 a MM-15, quadro do GitHub Project e implementação das fases 1 a 7, com o Claude Code como assistente de programação.
  - **Rafael:** revisão e integração. Aprovou pelo GitHub os PRs #18 a #26, com comentário em cada aprovação de código, e mesclou os 11 PRs na `main`.
- Os PRs foram abertos empilhados, cada um sobre a branch do anterior, e mesclados em ordem.
- Na apresentação, Arthur mostra o console, o Gradle com os testes e a janela libGDX (fases 0 a 4) e fecha com as limitações; Rafael mostra o servidor com a integração, o modo toque e a cor da nave (fases 5 a 7).

## 3. O que funcionou

- **Uma pasta por fase.** Dá para rodar a fase 0 e a fase 1 lado a lado e ver exatamente o que cada etapa mudou.
- **Regra separada da tela desde a fase 1.** A `GameSession` foi reaproveitada no console, na janela, no toque e com o servidor sem mudar as regras; cada fase nova trocou só a parte de fora.
- **Teste antes da mudança.** O `PartidaSemente4Test` foi escrito antes da melhoria e passa igual depois, o que prova que a cor da nave não mexeu na partida.
- **Portas sem libGDX.** `ServidorDoJogo` e `ArmazemDeTexto` deixaram rede e preferências testáveis sem janela, e a melhoria da fase 7 reaproveitou a porta criada na fase 6.
- **Revisão antes do merge.** A revisão do Rafael segurou a ordem dos merges da pilha e deixou o motivo de cada aprovação registrado no PR.

## 4. O que não funcionou

- **Começamos tarde.** O histórico ficou concentrado em um dia, e o enunciado pede que ele acompanhe o desenvolvimento.
- **A implementação ficou com uma pessoa só.** Todos os commits de código são do Arthur; a contribuição do Rafael aparece nas revisões e nos merges, não em código.
- **Revisão toda no fim.** As aprovações aconteceram em sequência, no fim do dia, em vez de ao longo das sprints.
- **PRs empilhados.** Exigiram merge em ordem, e o PR seguinte não mudava de base sozinho quando a branch do anterior não era apagada.
- **Android só no desktop.** Sem SDK e sem aparelho, o APK ficou sem verificar.

## 5. O que faríamos diferente

1. **Começar na Sprint 1** e distribuir commits, PRs e revisões ao longo das semanas, em vez de concentrar tudo num dia.
2. **Dividir a implementação**, não só o planejamento e a revisão: cada um responsável por fases inteiras, com o outro revisando, para os dois terem código no histórico.
3. **Fazer o servidor conferir a partida:** o cliente mandaria a semente e as jogadas, e o servidor rodaria a mesma `GameSession` para conferir a pontuação.
4. **Arrumar cedo um emulador ou aparelho Android**, já na Sprint 4, para gerar e testar o APK.
