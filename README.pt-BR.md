# Curador de Moda Inclusiva · ARA 4889

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4889/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4889/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Moda Inclusiva logo">

**Curador de moda inclusiva com seleção comentada, critérios, rankings pessoais e recomendações locais.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Curador de moda inclusiva com seleção comentada, critérios, rankings pessoais e recomendações locais. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Classifique pelo guarda-roupa que você realmente tem: tecido à mão, minutos e medidas corporais neste aparelho vencem qualquer top dez global.
- Desenhe com quem veste, não para um corpo imaginado: caimento sentado, fechos fáceis e costuras amigáveis ao tato são recursos, e medidas corporais ficam só neste aparelho.
- Progresso é informação, não pressão: uma semana de costura mais lenta é dado para o plano, e o descanso de mãos e olhos vem antes da pressa para a prova.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seu guarda-roupa, suas medidas corporais ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:48890> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a classificar (projetos de moda inclusiva)** = `44.0`
- **Já classificados** = `11.0`
- **Classificados por semana** = `2.0`
- **Semanas de curadoria** = `8.0`

Saídas:

- **Falta classificar**: `33.0`
- **Necessário por semana**: `4.12`
- **Projeção de classificados**: `27.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4889 demo
Inclusive Fashion Curator
{"agent": "ara4889", "name": "Inclusive Fashion Curator", "inputs": [44.0, 11.0, 2.0, 8.0], "result": [33.0, 4.12, 27.0, 25.0]}
$ ./bin/ara4889 calculate 44.0 11.0 2.0 8.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4889","port":48890}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seu guarda-roupa e suas medidas corporais nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho, e medidas corporais ficam só neste aparelho. Respeite direitos autorais de moldes e desenhos; use moldes comerciais sob a licença deles. Desenhe com quem veste, não para um corpo imaginado: caimento sentado, fechos fáceis e costuras amigáveis ao tato são recursos, e medidas corporais ficam só neste aparelho.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (48xx · Moda, Têxtil & Vestuário).
