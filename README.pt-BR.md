# Organizador de Comércio Local · ARA 6032

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6032/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6032/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Comércio Local logo">

**Registro de preços do comércio local.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Registro de preços do comércio local. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Tudo no seu lugar: ruas, registros e responsabilidades nomeados uma vez, e a semana para de começar com busca em cadernos.
- Comércio local é uma rede de nomes: a padaria, a oficina e o artesão a que você realmente chega a pé.
- Progresso é informação, não pressão: uma semana de cidade mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo. Para decisões de saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus vizinhos, sua casa ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60320> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a organizar (comércios e serviços do bairro)** = `68.0`
- **Já organizados** = `17.0`
- **Organizados por semana** = `2.0`
- **Semanas disponíveis** = `7.0`

Saídas:

- **Falta organizar**: `51.0`
- **Necessário por semana**: `7.29`
- **Projeção de organizados**: `31.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara6032 demo
Local Commerce Organizer
{"agent": "ara6032", "name": "Local Commerce Organizer", "inputs": [68.0, 17.0, 2.0, 7.0], "result": [51.0, 7.29, 31.0, 25.0]}
$ ./bin/ara6032 calculate 68.0 17.0 2.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara6032","port":60320}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus vizinhos, sua casa e suas notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e nenhum dado de vizinhos ou da sua casa é enviado a lugar nenhum. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Saúde e emergência são só educativos: em emergência, ligue para os serviços de emergência. Comércio local é uma rede de nomes: a padaria, a oficina e o artesão a que você realmente chega a pé.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
