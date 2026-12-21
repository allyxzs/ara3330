# Triângulos · Explorador · ARA 3330

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Explora triângulos termo a termo: termo n, soma acumulada, média e o próximo termo.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Explora triângulos termo a termo: termo n, soma acumulada, média e o próximo termo. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Escreva os três primeiros termos à mão antes de confiar na fórmula.
- A média de uma sequência aritmética é o termo do meio — confira.
- Passo negativo transforma crescimento em contagem regressiva; teste.
- Escalar cada termo escala a soma pelo mesmo fator.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:33300> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Primeiro termo** = `3.0`
- **Passo entre termos** = `1.732`
- **Quantos termos** = `10.0`
- **Fator de escala** = `1.0`

Saídas:

- **Último termo**: `18.59`
- **Soma dos termos**: `107.94`
- **Termo médio**: `10.79`
- **Próximo termo**: `20.32`

```console
$ ./bin/ara3330 demo
Triangles Explorer
{"agent": "ara3330", "name": "Triangles Explorer", "inputs": [3.0, 1.732, 10.0, 1.0], "result": [18.59, 107.94, 10.79, 20.32]}
$ ./bin/ara3330 calculate 3.0 1.732 10.0 1.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3330","port":33300}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

É um auxílio lúdico de aprendizagem: as fórmulas são exatas para o modelo mostrado (passos aritméticos, ajuste quadrático de padrão, geometria de quadrado/círculo), mas padrões reais podem quebrar o modelo. Probabilidade aqui é para dados, moedas e brincadeira em sala — nunca dica de aposta. Confira resultados surpreendentes à mão; é aí que mora o aprendizado.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
