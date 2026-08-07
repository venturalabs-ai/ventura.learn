# Skill: ventura.learn — LOOP Skill Engine / Deterministic Replay

![MIT](https://img.shields.io/github/license/chamseddinehiddoud/ventura.learn)
![stars](https://img.shields.io/github/stars/chamseddinehiddoud/ventura.learn)
![forks](https://img.shields.io/github/forks/chamseddinehiddoud/ventura.learn)

Skill de aprendizado de programação com execução **determinística**:
explore uma vez, compile a receita, replique com ~zero tokens, regenere
quando o domínio mudar.

## Trigger

Use quando o usuário quiser: estudar programação, seguir uma trilha,
"o que estudar hoje", montar plano de estudo, revisar carreira técnica.

## Arquitetura Token-Efficient & Regenerative

| Fase | Descrição | Consumo |
|---|---|---|
| **Explore** | Modelo forte analisa trilha + perfil do aluno (uma vez) | Alto (único) |
| **Compile** | Gera a receita semanal em `plano.md` (determinística) | Baixo |
| **Replay** | Executa a receita: tópico do dia, sem raciocínio completo | Mínimo/Zero |
| **Regenerate** | Domínio mudou (mercado, vaga, lacuna) → regenere | Sob demanda |

## Receita determinística (Replay)

```text
1. PEDIDO     — "plano de hoje" | "próximo tópico" | "revisar semana"
2. RECEITA    — consulta plano.md: dia N, tópico, tarefa, meta de tempo
3. EXECUTA    — lista o recurso curado + 1 tarefa prática + 1 desafio
4. REGISTRA   — atualiza progresso (data, tópico concluído, dificuldade)
5. STOP-YIELD — se rendimento < valor: propõe pausa ou troca de ritmo
```

## Regras de engenharia

- **Token Budget** — Explore: até 8k tokens. Replay: < 200 tokens.
- **Context Firewall** — o replay só vê o plano do dia (nunca a trilha inteira).
- **Prefix Caching** — o sistema deste arquivo fica byte-stable.
- **Skill Distillation** — caminho bem-sucedido vira receita permanente.
- **Regeneração** — novo objetivo/mercado → volta ao Explore com memória.

## Como compilar a receita (Explore → Compile)

```text
1. Entrevista rápida: nível atual, objetivo (vaga/skill), tempo disponível
2. Escolhe fase (Fundamentos/Prática/Carreira) e recursos curados
3. Compila plano.md com 4 semanas: dia a dia, tópico, tarefa, meta
4. Valida com o usuário e ativa o Replay
```

## Exemplo de uso

```text
Atue como ventura.learn (modo REPLAY). Meu plano.md diz: "Semana 2, Dia 3:
consumir API REST + autenticação". Liste o tópico, o recurso curado e 1
tarefa prática para hoje. Use menos de 200 tokens e registre o progresso.
```
