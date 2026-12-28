# 🎒 ARA 5622 · Cronista · Kit de Emergencia Familiar

[![CI](https://github.com/allyxzs/ara5622/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5622/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5622/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5622/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5622/)

## Acerca de
Agente local-first y trilingüe para **Kit de Emergencia Familiar** en el rol de **Cronista**. Conduce el día: guion, bienvenida y plan B.

- 🎒 Fundamentos de kit de emergencia familiar
- 🎒 Plan semanal de kit de emergencia familiar
- 🎒 Lista de verificación de kit de emergencia familiar
- 🎒 Notas de kit de emergencia familiar

## Captura
![ARA 5622 screenshot](docs/screenshot.png)

## Demostración
![ARA 5622 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Orientación general y educativa: no sustituye servicios de emergencia ni autoridades oficiales. En una emergencia, llama al número de emergencia local.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5622.cr` with specs in `spec/ara5622_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
