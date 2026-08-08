# Skill: ventura.learn — LOOP Skill Engine / Constrained Replay

![License](https://img.shields.io/github/license/venturalabs-ai/ventura.learn)
![Stars](https://img.shields.io/github/stars/venturalabs-ai/ventura.learn)

Skill de aprendizado de programação com **replay restrito por plano versionado**: explore quando necessário, compile a trilha, reutilize o próximo passo e regenere quando objetivo, mercado ou lacunas mudarem.

## Trigger

Use quando o usuário quiser estudar programação, seguir uma trilha, montar plano de estudo ou revisar progresso técnico.

## Arquitetura de eficiência

| Fase | Descrição | Meta de contexto |
|---|---|---|
| **Explore** | Analisa objetivo, nível e restrições | Maior |
| **Compile** | Gera `plano.md` com sequência, tarefas e critérios | Reduzida |
| **Constrained Replay** | Executa o passo atual usando apenas o contexto necessário | Mínima necessária |
| **Regenerate** | Reavalia quando objetivo, mercado ou lacuna mudar | Sob demanda |

O consumo real de tokens depende do modelo, runtime e contexto. Este projeto não afirma execução com zero tokens nem determinismo de saídas LLM.

## Receita de replay

```text
1. PEDIDO     — plano de hoje / próximo tópico / revisão
2. RECEITA    — consulta plano.md: dia, tópico, tarefa e critério
3. EXECUTA    — recurso + tarefa prática + desafio
4. REGISTRA   — progresso, data e dificuldade
5. STOP-YIELD — ausência de avanço → ajusta ritmo ou plano
```

## Regras de engenharia

- definir token/context budget mensurável por runtime;
- limitar replay ao plano necessário;
- usar prefixos estáveis apenas quando houver cache suportado;
- versionar a trilha e critérios;
- voltar ao Explore quando o objetivo mudar materialmente.

## Compilar o plano

```text
1. Defina nível atual, objetivo e tempo disponível.
2. Escolha fases e recursos curados.
3. Registre plano.md com sequência, tarefas e critérios.
4. Revise e inicie Constrained Replay.
```
