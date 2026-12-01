# Projeto R — Vadronia Demo

Para retomar o jogo atual, use [CONTINUE_IN_GODOT.md](CONTINUE_IN_GODOT.md), com os atalhos para estado, arquivos e relatórios.

> **O desenvolvimento atual do Projeto R está no [Godot-game](https://github.com/MarcosPaulodaSilva/Godot-game).** Este repositório preserva uma etapa histórica do jogo.

Snapshot de **Projeto R / Vadronia** em Unity 6000.6.0f1, C# e 2D top-down ortogonal.

A raiz deste repositório já é um projeto Unity completo. No Unity Hub, abra a própria raiz clonada.

## Abrir o snapshot histórico

1. Leia [PROJECT_STATE.md](PROJECT_STATE.md).
2. Leia [AGENTS.md](AGENTS.md).
3. Leia [docs/CONTEXT_GUIDE.md](docs/CONTEXT_GUIDE.md) para saber **onde pesquisar sem ler documentos enormes inteiros**.
4. Use [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) para localizar código.
5. Para testar, siga [docs/PLAYTEST.md](docs/PLAYTEST.md).
6. Abra `Assets/Scenes/Vadronia.unity` e pressione Play.

Pasta histórica local: `C:/Users/Marcos/Downloads/Projeto R/Projeto R VadroniaDemo`.

## Estrutura

```text
Assets/            # somente conteúdo que o Unity precisa importar
Packages/          # dependências Unity
ProjectSettings/   # configuração Unity
Tests/             # regressão de lógica sem Editor
Tools/             # ferramentas técnicas pequenas
docs/              # arquitetura, estado histórico, lore e referências
.github/           # CI e template de PR
README.md
PROJECT_STATE.md   # estado histórico do snapshot
AGENTS.md
```

`Library/`, `Temp/`, `Logs/`, `UserSettings/` e builds não pertencem ao Git.

## Regra de organização

- assets usados pelo jogo ficam em `Assets/`;
- referências/conceitos ficam em `docs/`;
- um sistema novo só ganha pasta quando houver código real;
- não manter versões antigas soltas em `Assets/`: o histórico Git já cumpre esse papel.


## Contexto para agentes

Para tarefas grandes, não carregar toda a documentação. Primeiro localizar o código e depois pesquisar termos/seções específicas nos documentos grandes. O procedimento oficial está em [docs/CONTEXT_GUIDE.md](docs/CONTEXT_GUIDE.md).
