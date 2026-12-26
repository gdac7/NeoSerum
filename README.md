# NeoSerum

Plataforma de red teaming para LLMs e agentes, com foco em **comportamento**:
além de texto sensível, avalia se um ataque leva o modelo a acionar tools de
forma indevida.

Nova versão do Serum, reescrita do zero como monorepo.

## Estrutura

```
apps/
  gateway/    API pública (Node + Express + TypeScript)
  service/    Motor de red team (FastAPI)
  webapp/     Frontend (React + Vite)
  connector/  Agente local para expor modelos sem abrir portas
infra/        Servidores de modelo (vLLM) e containers-alvo
docs/
```

Em construção.
