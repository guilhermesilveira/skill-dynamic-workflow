# Dynamic Workflow

Uma skill para pedir ao Codex que construa e execute um pequeno workflow adaptativo em código: as descobertas orientam as próximas tarefas, e o controlador cuida de dependências, verificação, checkpoints e retomada.

## Instalar em um projeto

Na pasta do projeto, execute:

```bash
npx skills@latest add guilhermesilveira/skill-dynamic-workflow --skill dynamic-workflow --agent codex
```

O comando instala a skill no projeto atual. Se o repositório estiver privado, é necessário ter acesso autenticado a ele no GitHub.

Para conferir as skills disponíveis antes de instalar:

```bash
npx skills@latest add guilhermesilveira/skill-dynamic-workflow --list
```

## Usar

```text
Use $dynamic-workflow para investigar as falhas intermitentes dos testes.
Construa e execute o controlador, verifique as hipóteses com agentes
independentes e salve o progresso para retomar depois de uma interrupção.
```

A skill fica em [skills/dynamic-workflow/SKILL.md](skills/dynamic-workflow/SKILL.md). Ela orienta a criação de um controlador específico para cada tarefa usando o Codex SDK; este repositório distribui as instruções, sem exigir um serviço de workflow próprio.

Referências: [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk) e [instalador de skills](https://github.com/vercel-labs/skills).
