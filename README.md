# Exercício 4.1 — API REST de uma aplicação de TODO list (POST/GET/PUT)

**Aluno:** Alexander Andrade Leite
**Disciplina:** IDP-TD 2026
**Framework usado:** FastAPI + Uvicorn

---

## O que esta API faz

API REST que serve de **backend de uma aplicação de TODO list**. Ela gerencia **tarefas** (`{id, titulo, concluida}`) com armazenamento em memória e roda em `http://localhost:8000`. Implementa POST (criar), GET (ler) e PUT (atualizar), seguindo o contrato do tutorial do exercício 4.1.

## Estrutura

- [app/main.py](app/main.py): implementação da API
- [requirements.txt](requirements.txt): dependências (`fastapi`, `uvicorn`)
- [`.autograde-exercise`](.autograde-exercise): marcador do autograder (conteúdo: `4.1`)

## Como rodar

```bash
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

## Como validar

Com a API rodando (recém-reiniciada, store vazio), em outro terminal dentro do repo:

```bash
autograde validar 4.1
```

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/health` | Liveness: `{"status":"ok"}` |
| POST | `/tarefas` | Cria uma tarefa a partir de `{"titulo": "..."}` e responde `201` |
| GET | `/tarefas/{id}` | Lê uma tarefa (`404` se não existe) |
| GET | `/tarefas` | Lista todas |
| PUT | `/tarefas/{id}` | Atualiza `titulo` e `concluida` (`404` se não existe) |

## Decisões de implementação

- **FastAPI:** valida o corpo da requisição com modelos Pydantic (`TarefaIn`, `TarefaUpdate`). Um `titulo` ausente ou um `concluida` que não seja booleano é recusado com `422`, sem código extra.
- **Store em memória:** um `dict[int, dict]` indexado pelo `id`, com um contador `_proximo_id` que começa em 1. O dado zera ao reiniciar, como o contrato exige, para que o primeiro POST da avaliação crie o `id=1`.
- **404 num lugar só:** a função `_buscar` devolve a tarefa ou lança `HTTPException(404)`. O GET por id e o PUT a reutilizam.
- **PUT como substituição:** troca `titulo` e `concluida` e devolve a tarefa atualizada. O `id` nunca muda.
